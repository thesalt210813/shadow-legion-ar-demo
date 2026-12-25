# 그림자 군단 AR — 근위 기사 시네마틱 웹 AR 데모

앱 설치 없이 **스마트폰 브라우저에서 바로 여는** 시네마틱 웹 AR 데모입니다.

- **라이브 데모 (HTTPS)**: <https://thesalt210813.github.io/shadow-legion-ar-demo/>
- 스마트폰 후면 카메라 위에 근위 기사 3컷 시네마틱(`등장 도발` · `베기 공격` · `굴복 충성`)을 `mix-blend-mode: screen`(홀로그램) 합성으로 띄웁니다. 카메라가 없거나 권한이 거부되면 데모 룸(다크 룸 / 내 방) 배경으로 자동 전환됩니다.
- 보이스 MP3 3개와 SFX WAV 3개가 컷 전환 시각에 맞춰 재생됩니다.
- 외부 CDN·네트워크 요청은 **0** — `index.html` 하나와 아래 자산만 있으면 그대로 동작합니다.

## 조작법

| 조작 | 동작 |
|---|---|
| **⚡ 등장(도발)** | `knight_intro.mp4` + 천둥·어둠 바람 + 보이스 (+0.35초) |
| **⚔ 베기 공격** | `knight_attack.mp4` + 화면 셰이크 + 보이스 + 자막 |
| **💙 굴복 「일어나라」 (0.6초 홀드)** | `knight_kneel.mp4` + 차임 + 보이스 (+0.45초) |
| **📷 카메라 ON/OFF** | 후면 카메라 배경 연결 / 끄면 데모 룸 복귀 |
| **🌙 다크 룸 / 🏠 내 방 데모** | 데모 배경 전환 |
| **🎭 합성 모드** | 홀로그램(screen) → 라이튼(lighten) → 원본(normal) |
| **🔊 사운드 ON/OFF** | 모든 보이스·효과음 음소거 |
| **🎚 조절** | 캐릭터 크기 · 수직 위치 · 밝기 · 투명도 · 베기 보이스 토글 · 초기화 |
| 키보드(PC) | `1` 등장 · `2` 베기 · `3` 굴복 · `C` 카메라 · `R` 데모 배경 · `B` 합성 모드 · `M` 사운드 |

- 아이폰 사파리 팁: 무음 스위치를 끄고 화면을 한 번 터치한 뒤 연출 버튼을 누르세요(자동재생 정책).
- 카메라(`getUserMedia`)는 HTTPS(또는 localhost)에서만 열립니다. GitHub Pages는 HTTPS라 휴대폰에서 바로 카메라가 동작합니다.

## 파일 구조

```
index.html               진입점 — HTML/CSS + 인라인 JS (외부 요청 0, 빌드 도구 불필요)
videos/
  knight_intro.mp4       ⚡ 등장 도발
  knight_attack.mp4      ⚔ 베기 공격
  knight_kneel.mp4       💙 굴복 충성
audio/
  voices/knight_intro.mp3 · knight_resist.mp3 · knight_bow.mp3
  sfx/sfx_thunder_appear.wav · sfx_dark_wind.wav · sfx_kneel_chime.wav
assets/
  demo_room_dark.jpg     🌙 다크 룸 데모 배경 (900×1600)
  demo_room_bright.jpg   🏠 내 방 데모 배경 (900×1600)
.nojekyll                GitHub Pages Jekyll 처리 비활성화
```

## 로컬 실행

```bash
python3 -m http.server 8000
# PC 브라우저: http://localhost:8000/
# 같은 Wi-Fi 휴대폰(카메라는 HTTPS 필요 → 데모 룸 배경으로 폴백)
```

## 배포 (GitHub Pages)

이 저장소는 **Settings → Pages → Deploy from a branch — `main` / `(root)`** 로 게시됩니다.
`main` 브랜치에 푸시하면 1~2분 안에 <https://thesalt210813.github.io/shadow-legion-ar-demo/> 에 반영됩니다.

## 합성(배경 제거) 요약

어두운 스튜디오 배경으로 렌더링된 영상에서 밝은 픽셀만 남기는 블렌드 모드를 씁니다.

| 모드 | CSS | 특징 |
|---|---|---|
| 홀로그램 (기본) | `mix-blend-mode: screen` | 어두운 배경은 투명해지고 번개·검기·눈빛·캐릭터 하이라이트가 현실 배경 위에 떠오름 |
| 라이튼 | `mix-blend-mode: lighten` | 어두운 부분을 더 깔끔하게 제거, 대비·채도 상승 |
| 원본 | `mix-blend-mode: normal` | 비교 확인용 — 영상 프레임 그대로 표시 |

페더 마스크(3겹 `mask-image` 교집합)로 영상 사각형 테두리를 지우고, 발밑 발광(`#groundGlow`)과 뒤 그림자(`#holoShade`)로 접지감을 더합니다.
