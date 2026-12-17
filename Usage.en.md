[简体中文](Usage) · [繁體中文](Usage.zh-TW) · **English** · [日本語](Usage.ja) · [한국어](Usage.ko)

# Usage

Three pages on a wheel: **Speak / Voices / Settings**. Swipe sideways to switch; the focused item scales up; the crown scrolls too.

## Speak

1. Type text (the screen is small — voice input or phrases are usually faster).
2. Tap **Speak**. A progress indicator runs, then the button becomes **Stop**.
3. Long-press **Speak** to export a WAV (below).

The last 12 utterances are kept; tap one to replay. Parameters and voice are taken from current settings, not from history.

## Phrases

Four common sentences on the first screen; tap one to speak it. Long-press to edit: change text, reorder, delete down to one, up to six.

Good candidates for a watch: "on my way", "almost there", "ok", "one moment". Stored locally, no network.

## Voice input

Tap the microphone to call the system recognizer; the transcript goes into the field and is spoken.

- Watches rarely have a recognizer of their own; the phone's Google speech service has to be available.
- With no recognizer the app shows "no speech recogniser available" instead of crashing.

## Share to speak

Select text in any app → Share → `VOICEVOX WEAR` speaks it on open; `ACTION_PROCESS_TEXT` (the selection menu) works too.

## Exporting WAV

Long-press **Speak** to write the current clip into `Music/VOICEVOX/`, filename stamped with time and voice.

- Android 10+ goes through MediaStore, **no storage permission**; copy it off over USB.
- Output is 24 kHz / 16-bit / mono WAV (16 kHz in battery saver).

## Delayed speak

Pick 10 / 30 / 60 minutes in Settings. A foreground service speaks at the deadline, **with the screen off**.

- A persistent notification shows the pending job and can cancel it.
- Without exact-alarm permission it degrades to an inexact alarm (may be minutes late) rather than failing.
- Pending jobs are lost on reboot and must be scheduled again.

## User dictionary

Settings → User dictionary. Left: the word (names, places, acronyms). Right: its katakana reading.

- The reading is validated by core before saving; invalid input is rejected with a message.
- Attached hot through `Engine.applyUserDict` — **no engine restart**.
- It applies to the current voice session only and is lost on uninstall.

## Synthesis cache

The same text with the same parameters (voice / speed / pitch / intonation / sample rate) is reused from an 8 MB LRU, so repeated taps do not re-run inference. With cross-lingual on, the cache key uses the **converted** text, so toggling the switch cannot mix results.
