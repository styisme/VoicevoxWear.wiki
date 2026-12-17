[简体中文](Settings) · [繁體中文](Settings.zh-TW) · **English** · [日本語](Settings.ja) · [한국어](Settings.ko)

# Settings

The Settings page is a wheel list too: one item per row, current value on the right. Changes apply immediately unless marked "next time".

## Sound

| Item | Default | Meaning |
| --- | --- | --- |
| Voice | ずんだもん・あまあま | Pick on the Voices page, across characters too |
| Speed | 1.00 | 0.50 – 2.00, step 0.05 |
| Pitch | 0.00 | −0.15 – +0.15, step 0.01 |
| Intonation | 1.00 | 0.00 – 2.00, step 0.05 |
| Cross-lingual | On | Chinese → katakana before synthesis; off hands raw Chinese to core (usually unreadable) |
| Battery saver | Off | Single-thread inference + 16 kHz output, **from the next synthesis**, roughly half the speed |

## Appearance

| Item | Default | Meaning |
| --- | --- | --- |
| Dark mode | Follow system | Follow / Light / Dark. Manual dark also fixes the window background so you don't get a white flash |
| Dynamic colour | On | Android 12+ takes the wallpaper accent; off uses VOICEVOX green |
| Screen shape | Auto | Auto / Round / Square, judged by `Configuration.isScreenRound` |
| Chin padding | Auto | Adds a bottom row on devices with a chin (some TicWatch models) so nothing is cut |

## Interface

| Item | Default | Meaning |
| --- | --- | --- |
| Language | Follow system | System / 简体中文 / 繁體中文 / English / 日本語 / 한국어, six options. Switching rebuilds the UI and stops current speech. Traditional Chinese is OpenCC-converted from Simplified; Korean is hand-translated. A device set to zh-TW or ko starts in that language |
| Delayed speak | Off | 10 / 30 / 60 minutes, see [Usage](Usage.en) |
| User dictionary | Empty | See [Usage](Usage.en) |

## About

Shows version, engine versions (VOICEVOX CORE 0.17.1 / ORT 1.17.3) and a licence entry pointing at the repository documents.

**There is no in-app full licence screen**: the terms live in `docs/licenses/` and `THIRD-PARTY-NOTICES.md` in the repo; the APK only carries the voice-model terms text.

## Where settings live

One `SharedPreferences` XML; keys and defaults are centralised in `engine/Prefs.kt`. Kept when installing over, wiped by uninstall or clearing app data.
