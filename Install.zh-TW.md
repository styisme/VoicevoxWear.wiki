**繁體中文** · [簡體中文](Install) · [English](Install.en) · [日本語](Install.ja) · [한국어](Install.ko)

# 安裝

## 前提

| 項 | 要求 |
| --- | --- |
| 系統 | Wear OS 3 及以上（`minSdk 26`，Android 8） |
| 架構 | **arm64-v8a**，沒有 32 位版本（原因見 [常見問題](FAQ)） |
| 儲存 | 安裝包 86 MiB，首次解包再佔約 165 MB |
| 網路 | 只有下載額外音源時需要 |

## 裝上去

從 [Releases](https://github.com/styisme/VoicevoxWear/releases/latest) 下 `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk`。

**方式一：ADB（推薦）**

```bash
adb devices
adb install -r VOICEVOX-WEAR-0.4.0-arm64-v8a.apk
```

先確認 ABI，避免裝完才報 `INSTALL_FAILED_NO_MATCHING_ABIS`：

```bash
adb shell getprop ro.product.cpu.abilist   # 需要包含 arm64-v8a
```

**方式二：手錶瀏覽器**下載後點開安裝，需允許「安裝未知應用」。

**方式三：手機端 Wear 配套 App** 的「在手錶上安裝應用」裡沒有它——這不是商店應用，只能側載。

## 首次啟動

開啟後是解包進度：把內建詞典（103 MB）與音源 `0.vvm`（59 MB）從 APK 釋放到應用私有目錄，約 165 MB。

- **不要中途殺掉程序**，也不要鎖屏後立刻從最近任務劃掉。
- 第二次啟動會校驗標記檔案與檔案長度，直接跳過。
- 空間不足會停在進度條並給出提示，清出空間後重進即可。

## 開啟系統 TTS

裝好後它既是普通應用，也是一個**系統文字轉語音引擎**：

- 手錶端：設定 → 無障礙 → 文字轉語音 → 首選引擎 → `VOICEVOX WEAR`。
- 若手錶裡沒有這一項，用手機端 Wear 配套 App 的同步設定，或在手錶上執行
  `adb shell settings put secure tts_default_synth com.styisme.voicevoxwear`。
- 選完後其它 App 的朗讀、通知朗讀都會用它。語種上報 ja / zh / en，速度與音高跟系統設定走。

## 升級與解除安裝

- 覆蓋安裝保留設定、詞典、已下載音源。
- **解除安裝會丟掉全部本地資料**：設定、使用者詞典、短語、已下載音源、系統 TTS 的預設引擎選擇。
- 目前是 debug 簽名。換成正式簽名的版本必須**先解除安裝**再裝，代價同上；這在換籤名那一刻無法避免，見 [構建](Build)。
