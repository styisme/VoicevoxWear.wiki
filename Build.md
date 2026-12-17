**简体中文** · [繁體中文](Build.zh-TW) · [English](Build.en) · [日本語](Build.ja) · [한국어](Build.ko)

# 构建

## 需要什么

- JDK 17
- Android SDK 34（`platform-34`、`build-tools 34.0.0`）
- Linux / macOS / Windows 均可；不需要模拟器

## 三步

```bash
git clone https://github.com/styisme/VoicevoxWear.git
cd VoicevoxWear
tools/fetch-assets.sh          # 词典 + 0.vvm + onnxruntime + core AAR（不进 git）
./gradlew :app:assembleRelease
# 产物：app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

`fetch-assets.sh` 拉的是公开 release：

| 资产 | 来源 | 大小 |
| --- | --- | --- |
| Open JTalk 词典 | `VOICEVOX/voicevox_core` 附带的 dic | 103 MB |
| `0.vvm` | `VOICEVOX/voicevox_vvm` | 59 MB |
| `libvoicevox_onnxruntime.so` | `VOICEVOX/onnxruntime-builder` | 15 MB |
| `voicevoxcore-android-0.17.1.aar` | `VOICEVOX/voicevox_core` release | 5 MB |

## 体积构成

| 项 | 大小 |
| --- | --- |
| 词典（压缩存储） | 103 MB → 约 24 MB |
| `0.vvm`（**不压缩**） | 59.3 MB |
| onnxruntime | 15.3 MB |
| core + libc++ | 5.4 MB |
| 代码与资源 | 约 1 MB |
| 合计 | **86 MiB / 90.5 MB** |

`0.vvm` 必须 `noCompress`：否则拿不到 `assets.openFd().length`，冷启动每次要重拷 59 MB。

## 签名

```bash
export NAS_KEYSTORE_PATH=/path/to/release.jks
export NAS_KEYSTORE_PASSWORD=...
export NAS_KEY_ALIAS=...
export NAS_KEY_PASSWORD=...
./gradlew :app:assembleRelease
```

四个变量缺一个就退回 debug 签名（`CN=Android Debug`）。仓库里没有 keystore，也不要提交。

**换签名等于换身份**：已装设备必须先卸载，设置/词典/短语/已下载音源/系统 TTS 选择全部丢失。

## CI

`.github/workflows/android.yml`：手动补 SDK 34 → 拉资产 → 构建 → **校验产物**（`aapt2 dump badging` 断言包名与 ABI，并断言 `assets/models/0.vvm` 以 `Stored` 打包）→ 上传 artifact。

> 坑：`android-actions/setup-android@v3` 会执行 `sdkmanager tools`，新版 cmdline-tools 已删除该包，直接失败。现改为「缺哪个补哪个」。

## 为什么没有 32 位

上游 `voicevoxcore-android` 只提供 `arm64-v8a` / `x86_64` 的 JNI，`voicevox_onnxruntime` 只有 `android-arm64` / `android-x64`，0.17.1 的模型容器还依赖 VOICEVOX 私有 ORT 分支。armeabi-v7a 不是「少编一个架构」，而是要重做一套推理后端。详见 [docs/32bit.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/32bit.md)。
