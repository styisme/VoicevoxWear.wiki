[简体中文](Install) · [繁體中文](Install.zh-TW) · **English** · [日本語](Install.ja) · [한국어](Install.ko)

# Install

## Requirements

| Item | Requirement |
| --- | --- |
| OS | Wear OS 3 or newer (`minSdk 26`, Android 8) |
| ABI | **arm64-v8a**; there is no 32-bit build (see [FAQ](FAQ.en)) |
| Storage | 86 MiB for the APK, plus about 165 MB unpacked on first run |
| Network | Only needed to download extra voice banks |

## Getting it on the watch

Grab `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk` from [Releases](https://github.com/styisme/VoicevoxWear/releases/latest).

**Option 1: ADB (recommended)**

```bash
adb devices
adb install -r VOICEVOX-WEAR-0.4.0-arm64-v8a.apk
```

Check the ABI first so you don't hit `INSTALL_FAILED_NO_MATCHING_ABIS` after the download:

```bash
adb shell getprop ro.product.cpu.abilist   # must contain arm64-v8a
```

**Option 2: watch browser** — download and tap to install, allowing "install unknown apps".

**Option 3: the phone's Wear companion app** has no entry for it — this is not a store app, sideloading is the only way.

## First launch

You get an extraction progress bar: the bundled dictionary (103 MB) and voice bank `0.vvm` (59 MB) are unpacked from the APK into app-private storage, about 165 MB.

- **Do not kill the process** mid-way, and do not swipe it away from recents right after locking.
- The second launch verifies a marker file and file lengths and skips the work.
- If storage is short it stops at the bar with a message; free space and reopen.

## Enabling the system TTS engine

After installing, it is both an app and a **system text-to-speech engine**:

- On the watch: Settings → Accessibility → Text-to-speech → preferred engine → `VOICEVOX WEAR`.
- If that screen is missing on your watch, use the phone's Wear companion sync settings, or run
  `adb shell settings put secure tts_default_synth com.styisme.voicevoxwear`.
- Afterwards other apps' reading and notification reading use it. It reports ja / zh / en; rate and pitch follow the system settings.

## Upgrading and uninstalling

- Installing over keeps settings, dictionary and downloaded voice banks.
- **Uninstalling loses everything local**: settings, user dictionary, phrases, downloaded voice banks, and the system TTS default choice.
- Builds are currently debug-signed. Moving to a release-signed build requires **uninstalling first**, with the same cost; see [Build](Build.en).
