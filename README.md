# audio-text-editor（Antigravity 文字剪音 Skill）

只要輸入 **`cut`**（或 `cut 16`），自動抓取最新錄音檔，使用本機 GPU（`faster-whisper large-v3-turbo`）取得毫秒級字級時間軸，產出正體中文逐字稿與可拖曳排序互動剪輯器，並依文字差異精準剪接、插入新錄音、壓縮 `≥ 0.5s` 停頓與音量標準化。

## 在另一台電腦快速啟用

### 1. 下載此 Skill
直接把本 repo 的 `SKILL.md` 放到你的 Antigravity skills 目錄：
- Windows：`C:\Users\<你的使用者名稱>\.gemini\config\skills\audio-text-editor\SKILL.md`
- macOS / Linux：`~/.gemini/config/skills/audio-text-editor/SKILL.md`

（或直接跟另一台電腦的 Antigravity 說：「幫我把 https://github.com/childlikej/audio-text-editor-skill 的 SKILL.md 裝進我的 skills 目錄」）

### 2. 安裝 Python 相依套件（第一次使用時）
```bash
pip install imageio-ffmpeg faster-whisper numpy
```
若有 NVIDIA GPU（建議），可加裝 CUDA 執行庫：
```bash
pip install nvidia-cublas-cu12 nvidia-cudnn-cu12
```
*(若另一台電腦沒有獨立顯卡，叫 Antigravity 把 `device="cuda", compute_type="float16"` 改為 `device="cpu", compute_type="int8"` 即可正常執行。)*
