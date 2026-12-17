[简体中文](Build) · [繁體中文](Build.zh-TW) · [English](Build.en) · **日本語** · [한국어](Build.ko)

# ビルド

## 必要なもの

- JDK 17
- Android SDK 34（`platform-34`、`build-tools 34.0.0`）
- Linux / macOS / Windows。エミュレータ不要

## 3 ステップ

```bash
git clone https://github.com/styisme/VoicevoxWear.git
cd VoicevoxWear
tools/fetch-assets.sh          # 辞書 + 0.vvm + onnxruntime + core AAR（git 管理外）
./gradlew :app:assembleRelease
# 出力：app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

`fetch-assets.sh` が取得する公開リリース：

| アセット | 入手元 | サイズ |
| --- | --- | --- |
| Open JTalk 辞書 | `VOICEVOX/voicevox_core` 同梱の dic | 103 MB |
| `0.vvm` | `VOICEVOX/voicevox_vvm` | 59 MB |
| `libvoicevox_onnxruntime.so` | `VOICEVOX/onnxruntime-builder` | 15 MB |
| `voicevoxcore-android-0.17.1.aar` | `VOICEVOX/voicevox_core` のリリース | 5 MB |

## 容量の内訳

| 項目 | サイズ |
| --- | --- |
| 辞書（圧縮保存） | 103 MB → 約 24 MB |
| `0.vvm`（**非圧縮**） | 59.3 MB |
| onnxruntime | 15.3 MB |
| core + libc++ | 5.4 MB |
| コードとリソース | 約 1 MB |
| 合計 | **86 MiB / 90.5 MB** |

`0.vvm` は `noCompress` 必須です。さもないと `assets.openFd().length` が取れず、冷起動のたびに 59 MB をコピーし直します。

## 署名

```bash
export NAS_KEYSTORE_PATH=/path/to/release.jks
export NAS_KEYSTORE_PASSWORD=...
export NAS_KEY_ALIAS=...
export NAS_KEY_PASSWORD=...
./gradlew :app:assembleRelease
```

4 つのうち 1 つでも欠けると debug 署名（`CN=Android Debug`）に戻ります。keystore はリポジトリに置かず、コミットもしません。

**署名を変えるとアプリの身元が変わります**：既存端末は先にアンインストールが必要で、設定・辞書・フレーズ・取得済み音源・システム TTS の選択が失われます。

## CI

`.github/workflows/android.yml`：SDK 34 を手動導入 → アセット取得 → ビルド → **成果物の検証**（`aapt2 dump badging` でパッケージ名と ABI を確認し、`assets/models/0.vvm` が `Stored` で入っていることを断言）→ artifact アップロード。

> 落とし穴：`android-actions/setup-android@v3` は `sdkmanager tools` を実行しますが、新しい cmdline-tools はこのパッケージを削除済みで必ず失敗します。現在は「足りないものだけ入れる」方式です。

## 32 ビットが無い理由

上流 `voicevoxcore-android` は `arm64-v8a` / `x86_64` の JNI のみ、`voicevox_onnxruntime` は `android-arm64` / `android-x64` のみ、0.17.1 のモデルコンテナは VOICEVOX 独自の ORT ブランチに依存します。armeabi-v7a は「1 アーキテクチャ減らす」話ではなく、推論バックエンドの作り直しです。詳細は [docs/32bit.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/32bit.md)。
