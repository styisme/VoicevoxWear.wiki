[简体中文](Home) · [繁體中文](Home.zh-TW) · [English](Home.en) · [日本語](Home.ja) · **한국어**

# VOICEVOX WEAR

[![release](https://img.shields.io/github/v/release/styisme/VoicevoxWear?label=release)](https://github.com/styisme/VoicevoxWear/releases)
[![license](https://img.shields.io/github/license/styisme/VoicevoxWear)](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE)

VOICEVOX 기반 **Wear OS 오프라인 음성 합성**. 휴대폰판 [VoicevoxAndroid](https://github.com/styisme/VoicevoxAndroid) 의 「텍스트 → 음성」 경로를 둥근 시계 화면으로 옮겼고, UI 는 직접 만든 시계 UI 라이브러리 [wear-uikit](https://github.com/styisme/wear-uikit) 위에 있습니다.

**말하기만, 노래 없음. 완전 오프라인. 시스템 TTS 엔진 겸용.**

## 3 분 만에 첫 소리

1. `VOICEVOX-WEAR-0.4.0-arm64-v8a.apk` 를 받아 시계에 설치([설치](Install.ko)).
2. 실행하고 첫 해제(약 165 MB, 1 회)가 끝날 때까지 기다립니다.
3. 글자를 입력하고 「말하기」를 누릅니다. 기본 음색은 ずんだもん(あまあま).
4. 다른 앱도 쓰게 하려면: 설정 → 접근성 → 텍스트 음성 변환 → `VOICEVOX WEAR`.

## 기능

| 기능 | 내용 |
| --- | --- |
| 말하기 | 텍스트 → 음성. 휠 목록, 크라운 회전, 스크롤 확대 |
| 음색 | 4 캐릭터 10 스타일 내장, 나머지 음원은 필요할 때 다운로드 |
| 교차 언어 | 중국어를 보통화 음절로 가타카나화(일본어 한자음 아님) |
| 문구 | 첫 화면 칩 4 개, 길게 눌러 편집, 최대 6 개 |
| 음성 입력 | 시스템 인식을 호출해 결과를 바로 읽음 |
| 공유 읽기 | 다른 앱에서 공유된 텍스트를 즉시 읽음 |
| 내보내기 | 「말하기」 길게 눌러 `Music/VOICEVOX/` 에 WAV |
| 지연 읽기 | 10 / 30 / 60 분 뒤, 화면 꺼져도 동작 |
| 사용자 사전 | 고유명사 읽기를 가타카나로 고정 |
| 시스템 TTS | ja / zh / en 보고, 다른 앱과 알림 읽기에 사용 |
| 외형 | 둥근 화면 여백, 동적 색상, 다크 모드 |
| 언어 | 简体中文 / 繁體中文 / English / 日本語 / 한국어, 여섯 항목 |

## 페이지

| 페이지 | 내용 |
| --- | --- |
| [설치](Install.ko) | 사이드로드, 첫 해제, 시스템 TTS 켜기, 재설치 비용 |
| [사용](Usage.ko) | 말하기, 문구, 음성 입력, 공유, 내보내기, 지연 읽기, 사전 |
| [음원](Voices.ko) | 내장 10 스타일, 온라인 다운로드, 로컬 `.vvm` 가져오기 |
| [설정](Settings.ko) | 각 스위치의 의미와 기본값 |
| [빌드](Build.ko) | 소스 빌드, 서명, 용량 구성 |
| [FAQ](FAQ.ko) | 크래시, 무음, 설치 실패, arm64 만인 이유 |

코드와 전체 문서는 [본 저장소](https://github.com/styisme/VoicevoxWear)에 있습니다: [docs/ARCHITECTURE.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/ARCHITECTURE.md), [docs/DECISIONS.md](https://github.com/styisme/VoicevoxWear/blob/main/docs/DECISIONS.md).

## 라이선스

코드는 MIT. 음원·ONNX Runtime·Open JTalk 사전은 각자의 약관이 있습니다([LICENSE-SCOPE.md](https://github.com/styisme/VoicevoxWear/blob/main/LICENSE-SCOPE.md)). 생성 음성을 공개할 때는 `VOICEVOX:ずんだもん` 으로 크레딧하세요.
