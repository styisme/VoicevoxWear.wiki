**简体中文** · [繁體中文](Install.zh-TW) · [English](Install.en) · [日本語](Install.ja) · [한국어](Install.ko)

# 安装

## 前提

| 项 | 要求 |
| --- | --- |
| 系统 | Wear OS 3 及以上（`minSdk 26`，Android 8） |
| 架构 | **arm64-v8a**，没有 32 位版本（原因见 [常见问题](FAQ)） |
| 存储 | 安装包 86 MiB，首次解包再占约 165 MB |
| 网络 | 只有下载额外音源时需要 |

## 装上去

从 [Releases](https://github.com/styisme/VoicevoxWear/releases/latest) 下 `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk`。

**方式一：ADB（推荐）**

```bash
adb devices
adb install -r VOICEVOX-WEAR-0.4.0-arm64-v8a.apk
```

先确认 ABI，避免装完才报 `INSTALL_FAILED_NO_MATCHING_ABIS`：

```bash
adb shell getprop ro.product.cpu.abilist   # 需要包含 arm64-v8a
```

**方式二：手表浏览器**下载后点开安装，需允许「安装未知应用」。

**方式三：手机端 Wear 配套 App** 的「在手表上安装应用」里没有它——这不是商店应用，只能侧载。

## 首次启动

打开后是解包进度：把内置词典（103 MB）与音源 `0.vvm`（59 MB）从 APK 释放到应用私有目录，约 165 MB。

- **不要中途杀掉进程**，也不要锁屏后立刻从最近任务划掉。
- 第二次启动会校验标记文件与文件长度，直接跳过。
- 空间不足会停在进度条并给出提示，清出空间后重进即可。

## 打开系统 TTS

装好后它既是普通应用，也是一个**系统文字转语音引擎**：

- 手表端：设置 → 无障碍 → 文字转语音 → 首选引擎 → `VOICEVOX WEAR`。
- 若手表里没有这一项，用手机端 Wear 配套 App 的同步设置，或在手表上执行
  `adb shell settings put secure tts_default_synth com.styisme.voicevoxwear`。
- 选完后其它 App 的朗读、通知朗读都会用它。语种上报 ja / zh / en，速度与音高跟系统设置走。

## 升级与卸载

- 覆盖安装保留设置、词典、已下载音源。
- **卸载会丢掉全部本地数据**：设置、用户词典、短语、已下载音源、系统 TTS 的默认引擎选择。
- 目前是 debug 签名。换成正式签名的版本必须**先卸载**再装，代价同上；这在换签名那一刻无法避免，见 [构建](Build)。
