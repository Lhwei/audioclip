# AudioSplit

> [!NOTE]
> 這份 README 是依據 [`index.html`](./index.html) 內容由 AI 產出的試用版文件，主要用於公開展示與快速說明。實際功能、限制與行為請以程式碼與實際執行結果為準。

AudioSplit 是一個由 AI 生成單檔 HTML 的瀏覽器工具，用來把音訊或影片中的音軌取出後切成多段，並支援逐段下載、ZIP 打包，以及進一步做逐段語音轉文字與 SRT 字幕輸出。

目前介面偏向中文使用情境，特別適合：

- 將長音檔切成較容易管理的片段
- 為 NotebookLM 準備較小、較穩定的音訊檔
- 對單一片段做轉錄、複製純文字或匯出 `.srt`

## 功能重點

- 支援拖曳或選取音訊 / 影片檔
- 支援 `MP4`、`WebM`、`MOV`、`MKV`、`MP3`、`M4A`、`WAV`、`OGG` 等格式
- 可切換 `一般模式` 與 `NotebookLM 模式`
- 可設定切割時長：`15 / 29 / 45 / 59` 分或自訂分鐘數
- 輸出格式支援 `MP3` 與 `WAV`
- 可調整 MP3 bitrate 與輸出取樣率
- 內建分段大小預估與段數估算
- 每段都可直接播放、單獨下載，或一次打包成 ZIP
- 支援兩種轉錄方式
- `OpenAI API`：呼叫 `whisper-1` 做雲端轉錄，**不建議在網頁上貼 API Key使用**
- `Whisper.js`：在瀏覽器端進行本地離線辨識，**Whisper 模型建議使用 small 模型**
- 轉錄結果可切換 `SRT` / `純文字`，並支援複製與下載 `.srt`

## 使用方式

### 1. 直接開啟

這個專案目前是單檔頁面，核心入口是 [`index.html`](https://lhwei.github.io/audioclip/)。

如果你只需要做音訊切割與下載，直接用現代瀏覽器開啟 `index.html` 即可開始使用。

### 2. 基本流程

1. 上傳或拖曳音訊 / 影片檔
2. 選擇模式與切割設定
3. 執行切割
4. 預覽每個片段並下載單檔或 ZIP
5. 需要時再選取片段做逐段轉錄

### 3. NotebookLM 模式

`NotebookLM 模式` 會自動套用較保守的音訊設定，重點是把單段大小壓在較容易使用的範圍內。從 `index.html` 目前設定來看，這個模式會優先使用：

- `MP3`
- `192 kbps`
- `32 kHz`
- `45 分鐘` 分段

## 轉錄模式

### OpenAI API

- 需要自行輸入 `OpenAI API Key`
- 目前頁面會呼叫 `https://api.openai.com/v1/audio/transcriptions`
- 模型固定為 `whisper-1`
- 單段超過 `25MB` 時，頁面會提示改用本地模式

### Whisper.js

- 可選 `tiny`、`base`、`small` 模型
- 首次使用會下載模型檔，時間依網路而定
- 本地模式需要在 `HTTP` 伺服器環境下執行，不能直接用 `file://` 開啟
- 開發時可用 VS Code Live Server 或：

```bash
npx serve .
```

## 技術組成

- `Web Audio API`
- `OfflineAudioContext`
- `lamejs`
- `JSZip`
- `Transformers.js / Xenova Whisper`
- 原生 HTML / CSS / JavaScript

## 專案狀態

這個 repo 目前比較接近可直接使用的前端原型，主要邏輯集中在 [`index.html`](./index.html)。

請把這個工具視為：

- 單檔工具原型
- 以瀏覽器本地處理為主的音訊切割頁面
- 含 AI 轉錄試用流程的實驗性工具

## 注意事項

- 轉錄功能涉及外部模型或 API，實際效果取決於音質、語言、網路與瀏覽器環境
- `Whisper.js` 首次下載模型時可能較慢，且會吃較多記憶體
- `OpenAI API` 模式會把選取片段上傳到 OpenAI API，請自行評估資料與隱私需求
- 這份 README 是 AI 試用產物，不應直接視為正式規格文件
