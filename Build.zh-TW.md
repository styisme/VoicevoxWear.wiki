**繁體中文** · [簡體中文](Build) · [English](Build.en) · [日本語](Build.ja) · [한국어](Build.ko)

# 構建

## 需要什麼

- JDK 17
- Android SDK 34（`platform-34`、`build-tools 34.0.0`）
- Linux / macOS / Windows 均可；不需要模擬器

## 三步

```bash
git clone https://github.com/styisme/VoicevoxWear.git
cd VoicevoxWear
tools/fetch-assets.sh          # 詞典 + 0.vvm + onnxruntime + core AAR（不進 git）
./gradlew :app:assembleRelease
# 產物：app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

`fetch-assets.sh` 拉的是公開 release：

| 資產 | 來源 | 大小 |
| --- | --- | --- |
| Open JTalk 詞典 | `VOICEVOX/voicevox_core` 附帶的 dic | 103 MB |
| `0.vvm` | `VOICEVOX/voicevox_vvm` | 59 MB |
| `libvoicevox_onnxruntime.so` | `VOICEVOX/onnxruntime-builder` | 15 MB |
| `voicevoxcore-android-0.17.1.aar` | `VOICEVOX/voicevox_core` release | 5 MB |

## 體積構成

| 項 | 大小 |
| --- | --- |
| 詞典（壓縮儲存） | 103 MB → 約 24 MB |
| `0.vvm`（**不壓縮**） | 59.3 MB |
| onnxruntime | 15.3 MB |
| core + libc++ | 5.4 MB |
| 程式碼與資源 | 約 1 MB |
| 合計 | **86 MiB / 90.5 MB** |

`0.vvm` 必須 `noCompress`：否則拿不到 `assets.openFd().length`，冷啟動每次要重拷 59 MB。

## 簽名

```bash
export NAS_KEYSTORE_PATH=/path/to/release.jks
export NAS_KEYSTORE_PASSWORD=...
export NAS_KEY_ALIAS=...
export NAS_KEY_PASSWORD=...
./gradlew :app:assembleRelease
```

四個變數缺一個就退回 debug 簽名（`CN=Android Debug`）。倉庫裡沒有 keystore，也不要提交。

**換籤名等於換身份**：已裝裝置必須先解除安裝，設定/詞典/短語/已下載音源/系統 TTS 選擇全部丟失。

## CI

`.github/workflows/android.yml`：手動補 SDK 34 → 拉資產 → 構建 → **校驗產物**（`aapt2 dump badging` 斷言包名與 ABI，並斷言 `assets/models/0.vvm` 以 `Stored` 打包）→ 上傳 artifact。

> 坑：`android-actions/setup-android@v3` 會執行 `sdkmanager tools`，新版 cmdline-tools 已刪除該包，直接失敗。現改為「缺哪個補哪個」。

## 為什麼沒有 32 位

上游 `voicevoxcore-android` 只提供 `arm64-v8a` / `x86_64` 的 JNI，`voicevox_onnxruntime` 只有 `android-arm64` / `android-x64`，0.17.1 的模型容器還依賴 VOICEVOX 私有 ORT 分支。armeabi-v7a 不是「少編一個架構」，而是要重做一套推理後端。詳見 [docs/32bit.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/32bit.md)。
