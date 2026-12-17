[简体中文](Build) · [繁體中文](Build.zh-TW) · **English** · [日本語](Build.ja) · [한국어](Build.ko)

# Build

## You need

- JDK 17
- Android SDK 34 (`platform-34`, `build-tools 34.0.0`)
- Linux / macOS / Windows; no emulator required

## Three steps

```bash
git clone https://github.com/styisme/VoicevoxWear.git
cd VoicevoxWear
tools/fetch-assets.sh          # dictionary + 0.vvm + onnxruntime + core AAR (not in git)
./gradlew :app:assembleRelease
# out: app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

`fetch-assets.sh` pulls public releases:

| Asset | Source | Size |
| --- | --- | --- |
| Open JTalk dictionary | dic shipped with `VOICEVOX/voicevox_core` | 103 MB |
| `0.vvm` | `VOICEVOX/voicevox_vvm` | 59 MB |
| `libvoicevox_onnxruntime.so` | `VOICEVOX/onnxruntime-builder` | 15 MB |
| `voicevoxcore-android-0.17.1.aar` | `VOICEVOX/voicevox_core` release | 5 MB |

## Where the size goes

| Item | Size |
| --- | --- |
| Dictionary (compressed) | 103 MB → about 24 MB |
| `0.vvm` (**stored, uncompressed**) | 59.3 MB |
| onnxruntime | 15.3 MB |
| core + libc++ | 5.4 MB |
| Code and resources | about 1 MB |
| Total | **86 MiB / 90.5 MB** |

`0.vvm` must be `noCompress`: otherwise `assets.openFd().length` is unavailable and every cold start re-copies 59 MB.

## Signing

```bash
export NAS_KEYSTORE_PATH=/path/to/release.jks
export NAS_KEYSTORE_PASSWORD=...
export NAS_KEY_ALIAS=...
export NAS_KEY_PASSWORD=...
./gradlew :app:assembleRelease
```

Missing any of the four falls back to debug signing (`CN=Android Debug`). No keystore is in the repo, and none should be committed.

**Changing the signer changes the app identity**: installed devices must uninstall first, losing settings, dictionary, phrases, downloaded banks and the system TTS choice.

## CI

`.github/workflows/android.yml`: install SDK 34 manually → fetch assets → assemble → **verify the artefact** (`aapt2 dump badging` asserting package and ABI, plus asserting `assets/models/0.vvm` is packaged as `Stored`) → upload artifact.

> Gotcha: `android-actions/setup-android@v3` runs `sdkmanager tools`, a package the new cmdline-tools removed, so it fails outright. The workflow now installs only what is missing.

## Why no 32-bit

Upstream `voicevoxcore-android` only provides `arm64-v8a` / `x86_64` JNI, `voicevox_onnxruntime` only has `android-arm64` / `android-x64`, and 0.17.1 model containers rely on VOICEVOX's private ORT branch. armeabi-v7a is not "build one less ABI", it is a new inference backend. Details in [docs/32bit.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/32bit.md).
