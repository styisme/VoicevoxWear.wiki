[简体中文](Install) · [繁體中文](Install.zh-TW) · [English](Install.en) · [日本語](Install.ja) · **한국어**

# 설치

## 요구 사항

| 항목 | 요건 |
| --- | --- |
| OS | Wear OS 3 이상(`minSdk 26`, Android 8) |
| ABI | **arm64-v8a** 만. 32 비트 빌드는 없습니다([FAQ](FAQ.ko)) |
| 저장 공간 | APK 86 MiB, 첫 해제 후 약 165 MB 추가 |
| 네트워크 | 추가 음원 다운로드 때만 |

## 설치하기

[Releases](https://github.com/styisme/VoicevoxWear/releases/latest) 에서 `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk` 를 받습니다.

**방법 1: ADB(권장)**

```bash
adb devices
adb install -r VOICEVOX-WEAR-0.4.0-arm64-v8a.apk
```

먼저 ABI 를 확인하면 `INSTALL_FAILED_NO_MATCHING_ABIS` 를 피할 수 있습니다.

```bash
adb shell getprop ro.product.cpu.abilist   # arm64-v8a 포함 필요
```

**방법 2: 시계 브라우저**로 받아 열기(「알 수 없는 앱 설치」 허용 필요).

**방법 3: 휴대폰의 Wear 컴패니언 앱**에는 항목이 없습니다. 스토어 앱이 아니라 사이드로드만 가능합니다.

## 첫 실행

해제 진행률이 표시됩니다. 내장 사전(103 MB)과 음원 `0.vvm`(59 MB)을 APK 에서 앱 전용 영역으로 풀어 약 165 MB 가 됩니다.

- 진행 중 **프로세스를 죽이지 마세요**. 화면 잠금 직후 최근 목록에서 지우는 것도 피합니다.
- 두 번째 실행부터는 마커 파일과 파일 길이를 확인해 건너뜁니다.
- 공간이 부족하면 진행률에서 멈추고 안내가 나옵니다. 공간을 확보한 뒤 다시 열면 됩니다.

## 시스템 TTS 켜기

설치 후에는 일반 앱이면서 동시에 **시스템 텍스트 음성 변환 엔진**입니다.

- 시계: 설정 → 접근성 → 텍스트 음성 변환 → 기본 엔진 → `VOICEVOX WEAR`.
- 그 항목이 없는 기종은 휴대폰 Wear 앱의 설정 동기화를 쓰거나 다음을 실행합니다.
  `adb shell settings put secure tts_default_synth com.styisme.voicevoxwear`
- 설정하면 다른 앱 읽기와 알림 읽기에 사용됩니다. ja / zh / en 을 보고하며 속도·음높이는 시스템 설정을 따릅니다.

## 업데이트와 삭제

- 덮어쓰기 설치하면 설정·사전·내려받은 음원이 유지됩니다.
- **삭제하면 로컬 데이터가 모두 사라집니다**: 설정, 사용자 사전, 문구, 내려받은 음원, 시스템 TTS 기본 엔진.
- 현재는 debug 서명입니다. 정식 서명으로 옮기려면 **먼저 삭제**해야 하며 비용은 같습니다([빌드](Build.ko)).
