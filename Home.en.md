[简体中文](Home) · [繁體中文](Home.zh-TW) · **English** · [日本語](Home.ja) · [한국어](Home.ko)

# VOICEVOX WEAR

[![release](https://img.shields.io/github/v/release/styisme/VoicevoxWear?label=release)](https://github.com/styisme/VoicevoxWear/releases)
[![license](https://img.shields.io/github/license/styisme/VoicevoxWear)](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE)

Offline **text-to-speech for Wear OS**, built on VOICEVOX. The "text → speech" path of the phone app [VoicevoxAndroid](https://github.com/styisme/VoicevoxAndroid) re-ported onto a round watch screen, with the UI sitting on the author's own watch UI library [wear-uikit](https://github.com/styisme/wear-uikit).

**Speech only, no singing. Fully offline. Doubles as a system TTS engine.**

## Three minutes to first sound

1. Download `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk` and sideload it (see [Install](Install.en)).
2. Open it and let the first-run extraction finish (about 165 MB unpacked once).
3. Type something, tap **Speak**. Default voice is ずんだもん (あまあま).
4. To let other apps use it: Settings → Accessibility → Text-to-speech → `VOICEVOX WEAR`.

## What it does

| Capability | Detail |
| --- | --- |
| Speak | Text → speech; wheel list, crown scrolling, scroll-to-scale |
| Voices | 10 talking styles of 4 characters built in; the other voice banks download on demand |
| Cross-lingual | Chinese is converted to katakana by Mandarin syllables, not Japanese kanji readings |
| Phrases | 4 chips on the first screen, long-press to edit, up to 6 |
| Voice input | Calls the system recognizer, speaks the result directly |
| Share to speak | Text shared from another app is spoken immediately |
| Export | Long-press **Speak** to write a WAV into `Music/VOICEVOX/` |
| Delayed speak | Read in 10 / 30 / 60 minutes, works with the screen off |
| User dictionary | Pin katakana readings for proper nouns |
| System TTS | Reports ja / zh / en; usable by other apps and notification reading |
| Look | Round-screen padding, dynamic colour, dark mode |
| Languages | 简体中文 / 繁體中文 / English / 日本語 / 한국어, six options |

## Pages

| Page | Content |
| --- | --- |
| [Install](Install.en) | Sideloading, first-run extraction, enabling system TTS, cost of reinstalling |
| [Usage](Usage.en) | Speak, phrases, voice input, share, export, delayed speak, dictionary |
| [Voices](Voices.en) | The 10 built-in styles, online downloads, local `.vvm` import |
| [Settings](Settings.en) | Every switch, its meaning and default |
| [Build](Build.en) | Building from source, signing, where the size goes |
| [FAQ](FAQ.en) | Crashes, silence, install failures, why arm64 only |

Code and the full documentation live in the [main repository](https://github.com/styisme/VoicevoxWear): see [docs/ARCHITECTURE.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/ARCHITECTURE.md) and [docs/DECISIONS.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/DECISIONS.md).

## Licence

Code is MIT; voice banks, ONNX Runtime and the Open JTalk dictionary have their own terms — see [LICENSE-SCOPE.md](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE-SCOPE.md). Credit generated audio as `VOICEVOX:ずんだもん` when publishing.
