**简体中文** · [繁體中文](Home.zh-TW) · [English](Home.en) · [日本語](Home.ja) · [한국어](Home.ko)

# VOICEVOX WEAR

[![release](https://img.shields.io/github/v/release/styisme/VoicevoxWear?label=release)](https://github.com/styisme/VoicevoxWear/releases)
[![license](https://img.shields.io/github/license/styisme/VoicevoxWear)](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE)

VOICEVOX 的 **Wear OS 手表端离线语音合成**。从手机版 [VoicevoxAndroid](https://github.com/styisme/VoicevoxAndroid) 把「文字 → 语音」这条链路重新移植到圆屏手表上，界面站在自己的手表 UI 库 [wear-uikit](https://github.com/styisme/wear-uikit) 上。

**只说话，不唱歌。完全离线。同时是系统 TTS 引擎。**

## 三分钟上手

1. 下载 `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk`，装到手表（见 [安装](Install)）。
2. 打开应用，等首次解包进度条走完（约 165 MB 落到本机，一次性）。
3. 输入文字，点「说话」。默认音色是 ずんだもん（あまあま）。
4. 想让别的 App 也用这个声音：设置 → 无障碍 → 文字转语音 → 选 `VOICEVOX WEAR`。

## 能力

| 能力 | 说明 |
| --- | --- |
| 说话 | 文字 → 语音，圆屏滚轮选择，滚轮键缩放 |
| 音色 | 内置 4 角色 10 个说话 style，其余 27 个音源按需下载 |
| 跨语种 | 中文按普通话音节转片假名再合成（不是日语汉字音读） |
| 短语 | 首屏 4 个常用句，长按可编辑，最多 6 个 |
| 语音输入 | 调系统识别，识别完直接念 |
| 分享朗读 | 其它 App 分享文本过来即读 |
| 导出 | 长按「说话」存 WAV 到 `Music/VOICEVOX/` |
| 延时朗读 | 10 / 30 / 60 分钟后念，息屏也生效 |
| 用户词典 | 专有名词读音固定为片假名 |
| 系统 TTS | ja / zh / en 上报，其它 App 与通知朗读可用 |
| 外观 | 圆屏适配、自动取色、深色模式 |
| 语言 | 简体中文 / 繁體中文 / English / 日本語 / 한국어，六项切换 |

## 页面

| 页面 | 内容 |
| --- | --- |
| [安装](Install) | 侧载、首次解包、开系统 TTS、卸载重装的代价 |
| [使用](Usage) | 说话、短语、语音输入、分享、导出、延时朗读、词典 |
| [音源](Voices) | 内建的 10 个 style、在线下载、本地 `.vvm` 导入 |
| [设置](Settings) | 每个开关的含义与默认值 |
| [构建](Build) | 从源码构建、签名、体积构成 |
| [常见问题](FAQ) | 闪退、没声音、装不上、只用 arm64 的原因 |

代码与完整文档在 [主仓库](https://github.com/styisme/VoicevoxWear)：架构见 [docs/ARCHITECTURE.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/ARCHITECTURE.md)，决策见 [docs/DECISIONS.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/DECISIONS.md)。

## 许可

代码 MIT；音源、ONNX Runtime、Open JTalk 词典各有条款，见 [许可范围](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE-SCOPE.md)。公开发布生成的音频请署名 `VOICEVOX:ずんだもん`。
