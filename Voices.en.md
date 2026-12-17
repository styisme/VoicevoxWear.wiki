[简体中文](Voices) · [繁體中文](Voices.zh-TW) · **English** · [日本語](Voices.ja) · [한국어](Voices.ko)

# Voices

## The 10 styles that ship inside

`0.vvm` is distributed with the APK and contains four characters:

| Character | Talking styles (styleId) |
| --- | --- |
| ずんだもん | ノーマル(3), あまあま(1), ツンツン(7), セクシー(5) |
| 四国めたん | ノーマル(2), あまあま(0), ツンツン(6), セクシー(4) |
| 春日部つむぎ | ノーマル(8) |
| 雨晴はう | ノーマル(10) |

Default voice is ずんだもん・あまあま.

The list groups by character and sorts by styleId, and **shows everything — there is no hide switch** (since 0.1.1).

**Singing styles never appear**: `SING`, `SINGING_TEACHER` and `FRAME_DECODE` are blacklisted. This app does not sing.

## Downloading more

"Download more voice banks" at the bottom of the Voices page fetches `.vvm` files from [VOICEVOX/voicevox_vvm](https://github.com/VOICEVOX/voicevox_vvm) releases.

- `s*.vvm` (singing banks, tens of MB, useless here) is filtered out.
- Files land in app-private `models/` and are loaded hot — no restart.
- Watch data is expensive; prefer Wi-Fi. Failed downloads can be retried and finished files are not fetched twice.

## Importing locally

If you already have a `.vvm` (say, copied off the phone): Voices → "Import local voice bank" → system file picker → it is copied into `models/` and loaded.

- Only VOICEVOX CORE 0.17.x `.vvm` is accepted; older formats are rejected by core with a message.
- A large file takes a while to copy; progress shows on the Voices page.

## Where the files live

```
filesDir/voicevox/
├── dict/            dictionary (unpacked on first run, ~103 MB)
├── models/0.vvm     bundled voice bank (unpacked, 59 MB)
└── models/*.vvm     downloaded or imported banks
```

Clearing app data starts over, including another extraction.
