**繁體中文** · [簡體中文](Home) · [English](Home.en) · [日本語](Home.ja) · [한국어](Home.ko)

# VOICEVOX WEAR

[![release](https://img.shields.io/github/v/release/styisme/VoicevoxWear?label=release)](https://github.com/styisme/VoicevoxWear/releases)
[![license](https://img.shields.io/github/license/styisme/VoicevoxWear)](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE)

VOICEVOX 的 **Wear OS 手錶端離線語音合成**。從手機版 [VoicevoxAndroid](https://github.com/styisme/VoicevoxAndroid) 把「文字 → 語音」這條鏈路重新移植到圓屏手錶上，介面站在自己的手錶 UI 庫 [wear-uikit](https://github.com/styisme/wear-uikit) 上。

**只說話，不唱歌。完全離線。同時是系統 TTS 引擎。**

## 三分鐘上手

1. 下載 `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk`，裝到手錶（見 [安裝](Install)）。
2. 開啟應用，等首次解包進度條走完（約 165 MB 落到本機，一次性）。
3. 輸入文字，點「說話」。預設音色是 ずんだもん（あまあま）。
4. 想讓別的 App 也用這個聲音：設定 → 無障礙 → 文字轉語音 → 選 `VOICEVOX WEAR`。

## 能力

| 能力 | 說明 |
| --- | --- |
| 說話 | 文字 → 語音，圓屏滾輪選擇，滾輪鍵縮放 |
| 音色 | 內建 4 角色 10 個說話 style，其餘 27 個音源按需下載 |
| 跨語種 | 中文按普通話音節轉片假名再合成（不是日語漢字音讀） |
| 短語 | 首屏 4 個常用句，長按可編輯，最多 6 個 |
| 語音輸入 | 調系統識別，識別完直接念 |
| 分享朗讀 | 其它 App 分享文字過來即讀 |
| 匯出 | 長按「說話」存 WAV 到 `Music/VOICEVOX/` |
| 延時朗讀 | 10 / 30 / 60 分鐘後念，息屏也生效 |
| 使用者詞典 | 專有名詞讀音固定為片假名 |
| 系統 TTS | ja / zh / en 上報，其它 App 與通知朗讀可用 |
| 外觀 | 圓屏適配、自動取色、深色模式 |
| 語言 | 簡體中文 / 繁體中文 / English / 日本語 / 한국어，六項切換 |

## 頁面

| 頁面 | 內容 |
| --- | --- |
| [安裝](Install) | 側載、首次解包、開系統 TTS、解除安裝重灌的代價 |
| [使用](Usage) | 說話、短語、語音輸入、分享、匯出、延時朗讀、詞典 |
| [音源](Voices) | 內建的 10 個 style、線上下載、本地 `.vvm` 匯入 |
| [設定](Settings) | 每個開關的含義與預設值 |
| [構建](Build) | 從原始碼構建、簽名、體積構成 |
| [常見問題](FAQ) | 閃退、沒聲音、裝不上、只用 arm64 的原因 |

程式碼與完整文件在 [主倉庫](https://github.com/styisme/VoicevoxWear)：架構見 [docs/ARCHITECTURE.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/ARCHITECTURE.md)，決策見 [docs/DECISIONS.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/DECISIONS.md)。

## 許可

程式碼 MIT；音源、ONNX Runtime、Open JTalk 詞典各有條款，見 [許可範圍](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE-SCOPE.md)。公開發布生成的音訊請署名 `VOICEVOX:ずんだもん`。
