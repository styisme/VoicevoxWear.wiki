[简体中文](Install) · [繁體中文](Install.zh-TW) · [English](Install.en) · **日本語** · [한국어](Install.ko)

# インストール

## 前提

| 項目 | 要件 |
| --- | --- |
| OS | Wear OS 3 以降（`minSdk 26`、Android 8） |
| ABI | **arm64-v8a** のみ。32 ビット版はありません（[FAQ](FAQ.ja)） |
| 容量 | APK 86 MiB、初回展開で約 165 MB |
| ネットワーク | 追加音源のダウンロード時のみ |

## 入れる

[Releases](https://github.com/styisme/VoicevoxWear/releases/latest) から `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk` を取得します。

**方法 1：ADB（推奨）**

```bash
adb devices
adb install -r VOICEVOX-WEAR-0.4.0-arm64-v8a.apk
```

先に ABI を確認すると、`INSTALL_FAILED_NO_MATCHING_ABIS` を避けられます。

```bash
adb shell getprop ro.product.cpu.abilist   # arm64-v8a が必要
```

**方法 2：時計のブラウザ**でダウンロードして開く（「提供元不明アプリ」の許可が必要）。

**方法 3：スマホの Wear コンパニオンアプリ**には項目がありません。ストアアプリではないので、サイドロードのみです。

## 初回起動

展開の進捗が出ます。内蔵辞書（103 MB）と音源 `0.vvm`（59 MB）を APK からアプリ専用領域へ展開し、約 165 MB になります。

- 途中でプロセスを**殺さない**でください。画面ロック直後に履歴から消すのも避けます。
- 2 回目以降はマーカーファイルとファイル長を確認して省略します。
- 容量不足なら進捗バーで止まりメッセージが出ます。空けてから開き直してください。

## システム TTS を有効にする

インストール後は通常のアプリであり、同時に**システムの音声合成エンジン**です。

- 時計側：設定 → ユーザー補助 → 音声合成 → 優先エンジン → `VOICEVOX WEAR`。
- その項目が無い機種では、スマホの Wear アプリの設定同期を使うか、次を実行します。
  `adb shell settings put secure tts_default_synth com.styisme.voicevoxwear`
- 設定後は他アプリの読み上げや通知読み上げにも使われます。ja / zh / en を報告し、速度と音高はシステム設定に従います。

## 更新とアンインストール

- 上書きインストールでは設定・辞書・ダウンロード済み音源が残ります。
- **アンインストールするとローカルデータは全て消えます**：設定、ユーザー辞書、フレーズ、ダウンロード済み音源、システム TTS の既定エンジン。
- 現在は debug 署名です。正式署名に移すには**先にアンインストール**が必要で、代償は同じです（[ビルド](Build.ja)）。
