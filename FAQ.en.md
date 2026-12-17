[简体中文](FAQ) · [繁體中文](FAQ.zh-TW) · **English** · [日本語](FAQ.ja) · [한국어](FAQ.ko)

# FAQ

**It crashes on launch?**
0.2.0 fixed a real crash: `UikitProgressBar` only has a single-argument constructor, so putting it in XML made `setContentView` throw `InflateException`. It is now created in code and `buildUi()` is wrapped in `try/catch`, showing `showFallback` instead of exiting. If it still crashes, screenshot the on-screen error and report it.

**It won't install: `INSTALL_FAILED_NO_MATCHING_ABIS`?**
The device is not arm64-v8a, or the OS is too old (Android 8 / Wear OS 3+ required). If `adb shell getprop ro.product.cpu.abilist` lacks `arm64-v8a`, that is the cause.

**No sound when I tap Speak?**
Check in order: media volume, whether a voice loaded (does the Voices page list 10 items), whether first-run extraction is still running, whether battery saver makes the first synthesis very slow.

**Chinese comes out as odd Japanese?**
Cross-lingual maps Mandarin syllables to katakana; it is not Japanese kanji reading, so polyphones and neutral tones drift. Turn cross-lingual off to compare, or pin proper nouns in the user dictionary.

**Delayed speak fires late?**
Without exact-alarm permission it degrades to an inexact alarm and may be minutes late. Speech itself runs on a foreground service, so notifications must be allowed.

**Voice input does nothing?**
There is no usable recogniser on the watch. It needs a phone-side Google speech service, or use phrases instead.

**Why no singing?**
This app is text → speech only. Singing needs `s0.vvm` plus pitch/duration editing, a different interaction, and is explicitly out of scope.

**Why is it so big?**
Dictionary 103 MB + voice bank 59 MB + runtime 21 MB. That is the cost of offline synthesis; further compression was evaluated (ADR-0006) and the current size was accepted.

**Does it go online?**
Only for "download more voice banks", from GitHub releases. Synthesis, extraction, TTS and export are all local.

**Can it read notifications?**
Yes, if you set `VOICEVOX WEAR` as the default TTS engine. It reports only ja / zh / en; other languages fall back to another engine.

**What does uninstalling lose?**
Settings, user dictionary, phrases, downloaded voice banks, and the system TTS default. Installing over loses nothing.
