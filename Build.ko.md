[简体中文](Build) · [繁體中文](Build.zh-TW) · [English](Build.en) · [日本語](Build.ja) · **한국어**

# 빌드

## 필요한 것

- JDK 17
- Android SDK 34(`platform-34`, `build-tools 34.0.0`)
- Linux / macOS / Windows. 에뮬레이터 불필요

## 세 단계

```bash
git clone https://github.com/styisme/VoicevoxWear.git
cd VoicevoxWear
tools/fetch-assets.sh          # 사전 + 0.vvm + onnxruntime + core AAR (git 미포함)
./gradlew :app:assembleRelease
# 산출물: app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

`fetch-assets.sh` 가 받는 공개 릴리스:

| 애셋 | 출처 | 크기 |
| --- | --- | --- |
| Open JTalk 사전 | `VOICEVOX/voicevox_core` 동봉 dic | 103 MB |
| `0.vvm` | `VOICEVOX/voicevox_vvm` | 59 MB |
| `libvoicevox_onnxruntime.so` | `VOICEVOX/onnxruntime-builder` | 15 MB |
| `voicevoxcore-android-0.17.1.aar` | `VOICEVOX/voicevox_core` 릴리스 | 5 MB |

## 용량 구성

| 항목 | 크기 |
| --- | --- |
| 사전(압축 저장) | 103 MB → 약 24 MB |
| `0.vvm`(**비압축**) | 59.3 MB |
| onnxruntime | 15.3 MB |
| core + libc++ | 5.4 MB |
| 코드와 리소스 | 약 1 MB |
| 합계 | **86 MiB / 90.5 MB** |

`0.vvm` 은 `noCompress` 여야 합니다. 아니면 `assets.openFd().length` 를 얻지 못해 콜드 스타트마다 59 MB 를 다시 복사합니다.

## 서명

```bash
export NAS_KEYSTORE_PATH=/path/to/release.jks
export NAS_KEYSTORE_PASSWORD=...
export NAS_KEY_ALIAS=...
export NAS_KEY_PASSWORD=...
./gradlew :app:assembleRelease
```

네 개 중 하나라도 없으면 debug 서명(`CN=Android Debug`)으로 돌아갑니다. keystore 는 저장소에 두지 않고 커밋하지도 않습니다.

**서명을 바꾸면 앱 신원이 바뀝니다**: 기존 기기는 먼저 삭제해야 하고 설정·사전·문구·내려받은 음원·시스템 TTS 선택이 사라집니다.

## CI

`.github/workflows/android.yml`: SDK 34 수동 설치 → 애셋 받기 → 빌드 → **산출물 검증**(`aapt2 dump badging` 으로 패키지와 ABI 확인, `assets/models/0.vvm` 이 `Stored` 로 들어갔는지 단언) → artifact 업로드.

> 함정: `android-actions/setup-android@v3` 는 `sdkmanager tools` 를 실행하는데 새 cmdline-tools 가 이 패키지를 지워서 반드시 실패합니다. 지금은 「빠진 것만 설치」 방식입니다.

## 32 비트가 없는 이유

상류 `voicevoxcore-android` 는 `arm64-v8a` / `x86_64` JNI 만, `voicevox_onnxruntime` 은 `android-arm64` / `android-x64` 만 있고, 0.17.1 모델 컨테이너는 VOICEVOX 자체 ORT 브랜치에 의존합니다. armeabi-v7a 는 「아키텍처 하나 덜 빌드」가 아니라 추론 백엔드를 새로 만드는 일입니다. 자세한 경위는 [docs/32bit.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/32bit.md).
