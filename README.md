# BangAudio (방오됴)

쉬운 오디오 편집기입니다. 강력한 노이즈 제거, 음원 분리, 효과 52가지, 녹음, 스펙트럼 편집을 내 컴퓨터에서 바로 씁니다.

**100% 무료 · 가정용·상업용 모두 사용 가능 · 광고 없음 · 정보 수집 없음 · 인터넷 연결 없음**

## 다운로드

오른쪽 **Releases**에서 최신 버전을 받으세요. 안내 페이지: https://banx.kr/bt/baudio/

| 운영체제 | 파일 |
|---|---|
| Windows 10 / 11 (64비트) | `BangAudio-Setup.exe` |
| macOS (Apple 실리콘) | `BangAudio.dmg` |

- 코드 서명이 없어서 Windows에서 처음 실행할 때 "Windows의 PC 보호" 창이 뜰 수 있습니다. **[추가 정보] → [실행]**을 누르세요.
- Apple 공증을 받지 않아 macOS에서 처음 실행하면 "BangAudio을(를) 열 수 없음" 창이 뜹니다. **[완료]**를 누른 뒤(휴지통으로 이동하지 마세요) **시스템 설정 → 개인정보 보호 및 보안** 아래쪽의 **[그래도 열기]**를 누르고 암호를 입력하세요. 한 번만 하면 됩니다. Intel 맥은 지원하지 않습니다.
- 녹음을 처음 하면 마이크 사용 권한을 묻습니다.

## 주요 기능

- **노이즈 제거**: 깔린 잡음을 스스로 찾는 자동, 잡음만 있는 부분을 골라 지우는 잡음 지문, 말소리만 남기는 학습 모델(RNNoise). 전기 웅 소리(험 60·50Hz) 제거, 지운 잡음만 들어 보기
- **음원 분리**: 노래를 목소리·반주, 또는 목소리·드럼·베이스·나머지 4갈래로 나눠 트랙에 놓음(학습 모델 Open-Unmix, 앱 안에서만 돎)
- **쉬운 타임라인 편집**: 트랙에 놓고 옮기기·자르기·나누기, 여러 클립 고르기, 구간 복사·잘라 내기·빈칸 없이 지우기
- **효과를 레이어처럼**: 효과 트랙의 효과 클립이 그 위 트랙들의 소리에 그 구간만 걸림, 리버브·메아리 꼬리가 자연스럽게 이어짐
- **효과 52가지**: "산 메아리 (에코/딜레이)"처럼 쉬운 이름 + 전문 용어, 갈래별 보기·찾기·바로 들어 보기
- **스펙트럼 편집**: 시간 × 주파수 그림에서 네모로 골라 기침·삑 소리만 지우거나 줄이기
- **속도 · 음높이**: 음높이 그대로 25~400% 빠르기, 길이 그대로 ±24반음, 테이프처럼
- **볼륨 선 · 크로스페이드**: 클립 위 노란 선에 점을 찍어 음량 조절, 겹친 두 소리 이어 섞기
- **라우드니스(LUFS)**: 재기, 클립·내보낼 소리를 목표 음량에 맞추기(리미터 포함)
- **녹음**: 입력 장치 고르기, 재생 헤드부터 녹음, 겹쳐 녹음하면 새 트랙
- **내보내기 6가지**: WAV·FLAC·MP3·M4A(AAC)·OGG·Opus, 고른 구간만, 효과 꼬리 뒤 무음 자르기
- **프로젝트 저장(`.baudio`) · 자동 저장과 복구**, 원본 파일은 바꾸지 않음

## 효과 52가지

- **기본**: 소리 크기 바꾸기, 목소리 높이 바꾸기(피치 시프트), 조용히(뮤트), 위상 뒤집기
- **필터 · EQ**: 수화기 통화음(밴드패스), 벽 너머 소리, 웅웅거림 없애기(로우컷), 쉬익 소리 줄이기(하이컷), 저음·고음 강조, 음색 조절 3밴드, 목소리 또렷하게, 특정 음 지우기(노치), 옛날 라디오, 무전기, 확성기, 물속에서 듣기
- **다이내믹**: 소리 고르게(컴프레서), 목소리 다듬기, 찢어짐 막기(리미터), 작은 잡음 끊기(노이즈 게이트), 스 소리 줄이기(디에서)
- **공간 · 울림**: 산 메아리(에코/딜레이), 대형 홀·소극장·작은 방·욕실·성당·동굴(리버브), 좌우 메아리(핑퐁), 짧은 메아리(슬랩백)
- **변조**: 떨리는 소리(트레몰로), 음정 출렁이기(비브라토), 로봇 목소리(링 모듈레이터), 여럿이 함께(코러스), 두 번 녹음한 듯(더블링), 제트기 소리(플랜저), 우주 소리(페이저), 좌우로 왔다 갔다(오토 팬), 출렁이는 저음(워블), 와우와우(오토 와우)
- **왜곡 · 특수**: 따뜻하게 거칠게(오버드라이브), 지글지글(퍼즈), 옛날 게임기 소리(비트크러셔), 낡은 카세트(로파이), 다람쥐·거인·외계인 목소리
- **스테레오**: 넓게 퍼지게, 가운데로 모으기(모노), 좌우 바꾸기, 한쪽으로 보내기

## 지원 형식

- 소리: WAV, MP3, M4A, AAC, FLAC, OGG, OPUS, WMA, AIFF, AC3, AMR, MKA, CAF
- 영상 속 소리: MP4, MOV, MKV, WEBM, AVI, WMV, FLV, TS, MTS, MPG, 3GP (소리만 가져옴)
- 내보내기: WAV(16·24·32비트), FLAC, MP3, M4A(AAC), OGG(Vorbis), Opus
- 프로젝트: BAUDIO

## 단축키 (맥은 Ctrl 대신 ⌘)

| 키 | 동작 | 키 | 동작 |
|---|---|---|---|
| `Space` | 재생 / 일시정지 | `←` `→` | 1초 앞뒤로 (`Shift` 5초) |
| `S` | 재생 헤드에서 나누기 | `Delete` | 지우기 (`Shift` 빈칸 없이) |
| `R` | 녹음 시작 / 멈춤 | `Esc` | 고르기 풀기 |
| `Ctrl`+`Z` | 실행 취소 | `Ctrl`+`Shift`+`Z` | 다시 실행 |
| `Ctrl`+`X` `C` `V` | 잘라내기·복사·붙여넣기 | `Ctrl`+`A` | 모두 고르기 |
| `Ctrl`+`Shift`+`N` | 노이즈 제거 | `Ctrl`+`Shift`+`F` | 스펙트럼 편집 |
| `Ctrl`+`Shift`+`U` | 음원 분리 | `Ctrl`+`Shift`+`L` | 라우드니스 재기 |
| `Ctrl`+`I` | 소리 파일 가져오기 | `Ctrl`+`E` | 내보내기 |
| `Ctrl`+`S` | 저장 | `Ctrl`+`O` | 열기 |
| `=` `-` | 타임라인 확대 / 축소 (휠도) | `0` `Home` | 전체 보기 · 처음으로 |

## 라이선스

BangAudio는 개인·가정·기업·학교 등 어디서든 무료로 사용할 수 있고, BangAudio로 만든 소리의 권리는 만든 사람에게 있습니다.
원본 그대로 무료 재배포는 가능하지만 판매나 변조 배포는 할 수 없습니다. 전문은 [LICENSE.txt](LICENSE.txt)를 보세요.

### 포함된 오픈소스

- **Electron** — MIT License (https://github.com/electron/electron)
- **Chromium** — BSD 계열 라이선스, **FFmpeg** — Electron에 포함된 LGPL 빌드 (설치 폴더의 LICENSES.chromium.html)
- **FFmpeg 9.0.2** 실행 파일 `ffmpeg`·`ffprobe` — GNU LGPL (https://ffmpeg.org)
  - BangAudio와 링크하지 않고 별도 프로세스로 실행합니다. 설치 폴더의 `resources/ffmpeg/`를 직접 빌드한 FFmpeg로 바꿔 쓸 수 있습니다. GPL·nonfree 구성요소는 넣지 않았습니다.
  - macOS: FFmpeg 9.0.2 소스(https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz)를 LGPL 2.1 이상으로 빌드 ([LGPL-2.1.txt](LGPL-2.1.txt))
  - Windows: BtbN/FFmpeg-Builds의 win64-lgpl-shared n9.0.2 빌드 (https://github.com/BtbN/FFmpeg-Builds), LGPL 3 ([LGPL-3.0.txt](LGPL-3.0.txt))
  - 빌드 옵션과 출처는 `resources/ffmpeg/SOURCE.txt`에 있습니다.
- FFmpeg에 함께 넣은 인코더: **LAME 3.100**(MP3) — GNU LGPL ([LGPL-2.0.txt](LGPL-2.0.txt)), **libogg 1.3.6 · libvorbis 1.3.7**(OGG) — BSD, **Opus 1.5.2** — BSD
- **RNNoise**(노이즈 제거 학습 모델) — BSD 3-Clause (https://github.com/xiph/rnnoise), WebAssembly 빌드 **@shiguredo/rnnoise-wasm** — Apache License 2.0
- **Open-Unmix UMX-HQ**(음원 분리 학습 모델, Inria) — MIT License (https://github.com/sigsep/open-unmix-pytorch, 가중치 https://zenodo.org/records/3370489)
- **ONNX Runtime Web**(Microsoft, 학습 모델 실행) — MIT License (https://github.com/microsoft/onnxruntime)
- **Material Symbols** 아이콘(Google) — Apache License 2.0

효과, 속도·음높이 바꾸기, 고전 방식 노이즈 제거, 스펙트럼 편집, 라우드니스 측정은 BangAudio가 직접 만든 코드입니다.
