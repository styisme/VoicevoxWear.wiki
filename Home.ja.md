[简体中文](Home) · [繁體中文](Home.zh-TW) · [English](Home.en) · **日本語** · [한국어](Home.ko)

# VOICEVOX WEAR

[![release](https://img.shields.io/github/v/release/styisme/VoicevoxWear?label=release)](https://github.com/styisme/VoicevoxWear/releases)
[![license](https://img.shields.io/github/license/styisme/VoicevoxWear)](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE)

VOICEVOX による **Wear OS 向けオフライン音声合成**。スマホ版 [VoicevoxAndroid](https://github.com/styisme/VoicevoxAndroid) の「テキスト → 音声」の経路を丸い時計画面へ移植し、UI は作者自身の時計 UI ライブラリ [wear-uikit](https://github.com/styisme/wear-uikit) に載せています。

**話すだけで、歌わない。完全オフライン。システム TTS エンジンも兼ねる。**

## 3 分で最初の一声

1. `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk` をダウンロードして時計に入れる（[インストール](Install.ja)）。
2. 起動し、初回の展開（約 165 MB、一度きり）が終わるまで待つ。
3. 文字を入れて「話す」。既定の声はずんだもん（あまあま）。
4. 他のアプリにも使わせるなら：設定 → ユーザー補助 → 音声合成 → `VOICEVOX WEAR`。

## できること

| 機能 | 内容 |
| --- | --- |
| 話す | テキスト → 音声。ホイール一覧、リューズ回転、スクロールで拡大 |
| 声 | 4 キャラ 10 スタイルを内蔵、残りの音源は必要時にダウンロード |
| クロスリンガル | 中国語を普通話の音節でカタカナ化（日本語の漢字読みではない） |
| フレーズ | 最初の画面に 4 つ、長押しで編集、最大 6 件 |
| 音声入力 | システムの音声認識を呼び、結果をそのまま読む |
| 共有読み上げ | 他アプリから共有されたテキストを即読み |
| 書き出し | 「話す」長押しで `Music/VOICEVOX/` に WAV |
| 遅延読み上げ | 10 / 30 / 60 分後、画面オフでも動作 |
| ユーザー辞書 | 固有名詞の読みをカタカナで固定 |
| システム TTS | ja / zh / en を報告、他アプリと通知読み上げに使える |
| 見た目 | 丸画面の余白、動的カラー、ダークモード |
| 言語 | 简体中文 / 繁體中文 / English / 日本語 / 한국어、6 項目から選択 |

## ページ

| ページ | 内容 |
| --- | --- |
| [インストール](Install.ja) | サイドロード、初回展開、システム TTS の有効化、再インストールの代償 |
| [使い方](Usage.ja) | 話す、フレーズ、音声入力、共有、書き出し、遅延読み上げ、辞書 |
| [音源](Voices.ja) | 内蔵 10 スタイル、オンラインダウンロード、ローカル `.vvm` の取り込み |
| [設定](Settings.ja) | 各スイッチの意味と既定値 |
| [ビルド](Build.ja) | ソースからのビルド、署名、容量の内訳 |
| [FAQ](FAQ.ja) | クラッシュ、無音、インストール不可、arm64 のみの理由 |

コードと詳細なドキュメントは[本リポジトリ](https://github.com/styisme/VoicevoxWear)：[docs/ARCHITECTURE.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/ARCHITECTURE.md)、[docs/DECISIONS.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/DECISIONS.md)。

## ライセンス

コードは MIT。音源・ONNX Runtime・Open JTalk 辞書にはそれぞれの規約があります（[LICENSE-SCOPE.md](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE-SCOPE.md)）。生成音声を公開するときは `VOICEVOX:ずんだもん` とクレジットしてください。
