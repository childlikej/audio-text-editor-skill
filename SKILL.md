---
name: audio-text-editor
description: 本機 GPU 文字剪音工作流：使用 RTX 2060 + faster-whisper large-v3-turbo 取得毫秒級字級時間軸，產出正體中文逐字稿與支援「刪句、拖曳調順序、一鍵複製」的互動 HTML 剪輯器，並依使用者修改後的文字（含句中刪字、段落重排、插入新錄音、音量匹配）自動用 FFmpeg 精準剪接、壓縮 ≥0.5 秒停頓並完成驗證。只要使用者輸入「cut」（不分大小寫，如「cut」抓最新錄音檔，或「cut 16」指定 `Recording (16)`），或提到「文字剪音」「剪輯錄音」「刪字剪音」「重排錄音」「插入錄音」「去停頓」「去口頭禪」「剪咳嗽」或指定 `Recording (N)` 進行剪輯時，就立即啟用此 skill。
---

# 本機 GPU 文字剪音指南（`audio-text-editor`）

## 1. 本機環境與已知資源（已安裝／已快取，免重裝）
- **預設錄音資料夾**：`C:\Users\USER\Documents\Sound Recordings`
- **Python**：`C:\Users\USER\AppData\Local\Programs\Python\Python312\python.exe`
- **FFmpeg 執行檔**：透過 `imageio_ffmpeg.get_ffmpeg_exe()` 取得（不要假設系統 `PATH` 有 `ffmpeg`）。
- **GPU 加速**：**NVIDIA GeForce RTX 2060 (6 GB VRAM)**，`CUDA` 可用；`nvidia-cublas-cu12` / `nvidia-cudnn-cu12` 已安裝於 `site-packages/nvidia/*/bin`。
- **語音模型**：`faster-whisper` (`1.2.1`)，**`large-v3-turbo`** 模型已快取於本機（CUDA `float16` 載入約 3 秒，6–8 分鐘錄音轉錄約 17–23 秒）。

## 2. 關鍵避坑守則（實戰經驗累積）
1. **絕對不要用 LLM 估算的句級時間軸來剪音檔**：長錄音（5–8 分鐘）容易偏移 5–10 秒，導致咳嗽聲或對調段落切錯。**一律先跑 `faster-whisper large-v3-turbo` (GPU)** 取得毫秒級字級時間軸。
2. **避開 PyAV 相容錯誤**：新版 PyAV 會讓 `faster_whisper` 內部 `av.open(..., metadata_errors="ignore")` 報錯。一律先用 `imageio_ffmpeg` 將音檔解碼成 16kHz mono `float32` raw PCM，轉成 `numpy.frombuffer(..., dtype=np.float32)` 直接傳給 `model.transcribe(audio_np, ...)`。
3. **Windows CUDA DLL 註冊**：`import faster_whisper` 前，用 `site.getsitepackages()` 掃描 `nvidia/*/bin`，透過 `os.add_dll_directory()` 與 prepend `PATH` 註冊（注意 `nvidia.cublas` 是 namespace package，`__file__` 為 `None`，不要用 `dirname(mod.__file__)`）。
4. **PowerShell 5.1 指令安全**：較長的 Python 邏輯一律寫入 `scratch/*.py` 再執行，避免 `python -c "..."` 引號／大括號跳脫錯誤。
5. **不覆蓋原檔＋經文命名**：成品一律另存於 `C:\Users\USER\Documents\Sound Recordings\`，保留所有原始錄音。若內容有提及讀經經文範圍，**剪輯後的檔名優先以經文簡稱命名**（例如 `詩61.mp3`、`羅3.mp3`、`創12-13.mp3`）；若無特定經文範圍，才用 `<原檔名>_edited.mp3`。
6. **結尾幻覺過濾**：Whisper 在尾段靜音偶爾會產生幻覺文字（如「感謝觀看」或亂碼短句），輸出前與實際語音結束點交叉核對並切除。
7. **台灣口語語氣詞（齁、呃、嗯）誠實告知**：`large-v3-turbo` 有時會把極短、較輕的句尾語氣詞自動省略不轉寫。若使用者要求徹底清除「齁、呃」，先以字級結果切除所有可偵測到的部分；若仍有漏網之魚，誠實說明並提供「報時間點秒切」的微調方式。

## 3. 標準作業流程（兩階段）

### 階段一：轉錄並產出文字剪輯工具
1. 若使用者說「最新錄音檔」，依 `LastWriteTime` 排序找出 `C:\Users\USER\Documents\Sound Recordings` 中最新的原始錄音（排除 `_edited`、`_final`）。
2. 同時執行：
   - FFmpeg `silencedetect=noise=-36dB:d=0.50` 取得總長與所有停頓區間。
   - GPU `faster-whisper large-v3-turbo`（`language="zh"`, `word_timestamps=True`, `vad_filter=False`, 繁體中文 `initial_prompt`）。
3. 依標點（`。！？；.!?;` 及長於 10 字的 `，,`）將字級時間流切成短句（約 2–8 秒一句），並將偶發的簡體字轉為正體中文（台灣常用字）。
4. 同時產出兩個檔案到對話的 Artifact 目錄：
   - **`Recording_XX_逐字稿.md`**：含 `#編號`、精準時間軸、停頓摘要。
   - **`Recording_XX_文字剪輯器.html`**：
     - 拖曳左側 `⋮⋮`（或 `▲ / ▼`）調整句子順序
     - 點右側「剪掉 / 保留」劃掉句子
     - **`▶ 預覽新順序播放`**（照新順序自動跳過已剪掉句子播放）
     - **`📋 複製逐字稿（含編號）`** 與 **`📄 複製純文字`** 兩個一鍵複製按鈕
     - 預設勾選「**壓縮所有 ≥ 0.5 秒停頓至 0.28 秒**」
     - 下方提供「複製剪輯與排序指令」按鈕

### 階段二：比對修改稿並精準輸出音檔
1. **逐行＋逐字 `difflib` 比對**：把使用者貼回的修改稿（無論是否保留 `#編號`）跟原始 `recordingXX_segments.json` 與 `whisper_turbo_*.json` 做完整差異比對，**注意所有差異**——包含：
   - 整句刪除／整段重錄刪除（例如連講兩次）
   - **重複句優先採用「較後面說的那一句」**：當錄音中有重複講兩次以上、且從修改後的文字無法分辨要留哪一個版本時，**一律保留時間軸較後面（最新／最後一次）說的那句**，刪掉前面那次試講或重複。
   - **句中細微刪字**（例如刪掉「但是」「把他」「，他的老婆是誰啊，」），直接查 `words` 陣列的毫秒邊界做字級切除
   - **段落／句子順序調換**（包含相鄰兩小句對調時，嚴禁讓靜音吸附跨句造成重疊重複！）
   - **插入／替換新錄音**（例如 `（在此插入新的錄音 Recording (12)）`）
2. **插入新錄音的標準處理**：
   - 先用 FFmpeg `silencedetect` 裁掉新錄音頭尾空白（留 ~0.1–0.2 秒自然邊距）。
   - 用 `volumedetect` 量測主錄音與新錄音的 `mean_volume` 差值，自動對新錄音加上對應增益（例如 `+5.2dB`）平衡音量。
3. **Pass 1（內容剪接）**：
   - 依比對後的 `KEEP` 區間與順序，各段加上極短 `15–20ms` 淡入淡出（`afade=t=in/out`）防止爆音，先輸出為無損 `48000 Hz stereo pcm_s16le` 中繼 WAV。
4. **Pass 2（全檔壓縮 ≥ 0.5 秒停頓 — 預設必做）**：
   - 對中繼 WAV 跑 `silencedetect=noise=-36dB:d=0.50`。
   - 將每一個 ≥ `0.50s` 的靜音縮短成 **`0.28s`**（保留前尾 `0.14s` ＋ 後頭 `0.14s`，接縫 `15ms` 微淡入淡出）。
5. **Pass 3（音量標準化與輸出驗證）**：
   - 套用 `loudnorm=I=-16:TP=-1.5:LRA=11`，輸出 `libmp3lame -b:a 192k -ar 48000 -ac 2` 到 `C:\Users\USER\Documents\Sound Recordings\<經文簡稱>.mp3`（如 `詩61.mp3`；無經文則 `<原檔名>_edited.mp3`）。
   - 對成品再跑一次 `silencedetect=noise=-36dB:d=0.55`，確認 **剩餘 ≥ 0.55s 靜音數 = 0**，並在回覆中附上精簡的差異剪輯表、成品連結與驗證結果。
