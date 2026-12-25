# 그림자 군단 AR — 근위 기사 시네마틱 웹 AR 데모

앱 설치 없이 **스마트폰 브라우저에서 바로 여는** 시네마틱 웹 AR 데모입니다.

- **라이브 데모 (HTTPS)**: <https://thesalt210813.github.io/shadow-legion-ar-demo/>
- **QR 테스트 페이지**: <https://thesalt210813.github.io/shadow-legion-ar-demo/qr.html>
- 스마트폰 후면 카메라로 **QR 코드를 비추면** 보라 번개 플래시·진동·천둥과 함께 근위 기사가 시네마틱으로 소환됩니다.
- 근위 기사 3컷 시네마틱(`등장 도발` · `베기 공격` · `굴복 충성`)은 **배경을 AI 누끼(알파 마스크)로 완전히 제거한 RGBA 영상**이라, 카메라·데모 룸(다크 룸 / 내 방) 배경 위에 **갑옷·검·투구가 100% 불투명한 실체**로 떠오릅니다(기본 합성 모드 `💎 불투명 AR`). 카메라가 없거나 권한이 거부되면 데모 룸 배경으로 자동 전환됩니다.
- 보이스 MP3 3개(중저음 철갑 기사 보이스)와 SFX WAV 3개가 컷 전환 시각에 맞춰 재생됩니다.
- 외부 CDN·네트워크 요청은 **0** — `index.html` 하나와 아래 자산만 있으면 그대로 동작합니다.

## 💎 불투명 AR(알파 누끼) — 크로스 브라우저 2벌

| 브라우저 | 사용 영상 | 합성 방식 |
|---|---|---|
| Android Chrome · 데스크톱 Chrome/Edge/Firefox | `videos/knight_*.webm` — **VP9 알파 WebM (`yuva420p`)** | `<video>` 네이티브 알파 재생 (mix-blend 없음) |
| iPhone/iPad · Safari | `videos/knight_*_packed.mp4` — **Packed 알파 MP4** (상단 RGB + 하단 그레이스케일 알파, 720×2560) | `<canvas>` + WebGL 셰이더로 실시간 합성 |

- 기사 본체는 `alpha=255`(100% 불투명), 배경은 `alpha=0`(완전 투명), 번개·불꽃·연기는 부분 알파로 남습니다.
- 페이지가 UA/코덱 지원을 보고 백엔드를 자동 선택합니다(`data-alpha="webm|packed"`). 강제 지정: `index.html?alpha=packed` / `index.html?alpha=webm`.

## 📷 QR 스캔 소환

1. 페이지에 들어가면 **QR 소환 게이트**(보라/시안 네온 4코너 스캔 프레임)가 먼저 열립니다.
2. **📷 카메라 켜고 QR 스캔 시작**을 누르면 후면 카메라(`getUserMedia`)가 열리고 Web Audio가 언락된 뒤 스캔이 시작됩니다.
3. 다른 기기·PC에서 <https://thesalt210813.github.io/shadow-legion-ar-demo/qr.html> 을 열고 그 화면의 **근위 기사 QR(#01)** 을 프레임 안에 비춥니다.
   - 인식되면: **강력한 보라 번개 플래시 + 진동(`navigator.vibrate`) + 천둥/어둠 바람 SFX + `knight_intro` 시네마틱 등장 + `+0.35s` 보이스 & 자막**
   - **다른 군단 QR(#02~#05)** 을 비추면: “⚠️ 현재 데모는 근위 기사(QR #01)만 탑재돼 있어요 — 근위 기사로 대체 소환할까요?” 안내 + **[근위 기사로 소환]** 버튼
   - 그림자 군단 QR이 아닌 코드는 “그림자 군단 소환 QR이 아니에요” 안내 후 계속 스캔
4. QR 없이 체험만 하려면 **🧪 QR 없이 바로 소환**을 누릅니다. AR 화면으로 돌아가려면 상단 **▦ QR 다시 스캔**을 누릅니다.

**인식 엔진 (완전 오프라인)**
- `BarcodeDetector` API(Android Chrome 등)가 있으면 우선 사용하고, 미지원(iOS Safari 등)·실패·연속 미검출 시 로컬 번들 **`vendor/jsQR.min.js`**(jsQR 1.4.0) 캔버스 프레임 디코드로 자동 폴백합니다 → iPhone/Android 모두 QR 인식.
- QR 페이로드 규격: `shadowar://spawn?v=1&m={monster_id}&t={tier}&s={seed}&e={exp}&sig={sig}`
  - 근위 기사(#01): `shadowar://spawn?v=1&m=knight&t=boss&s=7F3A2C&e=20271231&sig=8c0770a9bec7`
  - 데모 서명 = `hex(HMAC_SHA256("shadowar-demo-key-v1", "v1|m|t|s|e"))[0:12]` (공개 데모 키)

## 조작법

| 조작 | 동작 |
|---|---|
| **📷 카메라 켜고 QR 스캔 시작 / ⏹ 중지** | QR 게이트에서 후면 카메라 + 스캔 시작/정지 |
| **🧪 QR 없이 바로 소환** | QR 없이 등장 시네마틱 바로 재생 |
| **▦ QR 다시 스캔** (상단 도구줄) | 언제든 QR 스캔 게이트로 복귀 |
| **⚡ 등장(도발)** | `knight_intro` + 천둥·어둠 바람 + 보이스 (+0.35초) |
| **⚔ 베기 공격** | `knight_attack` + 화면 셰이크 + 보이스 + 자막 |
| **💙 굴복 「일어나라」 (0.6초 홀드)** | `knight_kneel` + 차임 + 보이스 (+0.45초) |
| **📷 카메라 ON/OFF** | 후면 카메라 배경 연결 / 끄면 데모 룸 복귀 |
| **🌙 다크 룸 / 🏠 내 방 데모** | 데모 배경 전환 |
| **💎 합성 모드** (4단 순환) | `💎 불투명 AR(누끼)`(기본) → `🎭 홀로그램(screen)` → `✨ 라이튼(lighten)` → `🎞 원본(normal)` |
| **🔊 사운드 ON/OFF** | 모든 보이스·효과음 음소거 |
| **🎚 조절** | 캐릭터 크기 · 수직 위치 · 밝기 · 투명도 · 베기 보이스 토글 · 초기화 |
| 키보드(PC) | `1` 등장 · `2` 베기 · `3` 굴복 · `C` 카메라 · `R` 데모 배경 · `B` 합성 모드 · `M` 사운드 · `Q` QR 게이트 |

- 아이폰 사파리 팁: 무음 스위치를 끄고 화면을 한 번 터치한 뒤 연출 버튼을 누르세요(자동재생 정책). QR 게이트의 시작 버튼을 누를 때 Web Audio와 오디오 요소를 미리 언락해 두므로, 스캔 인식 순간의 천둥·보이스도 재생됩니다.
- 카메라(`getUserMedia`)는 HTTPS(또는 localhost)에서만 열립니다. GitHub Pages는 HTTPS라 휴대폰에서 바로 카메라가 동작합니다.

## 파일 구조

```
index.html               진입점 — HTML/CSS + 인라인 JS (알파 합성 · QR 게이트 · 스캐너 포함, 외부 요청 0)
qr.html                  QR 테스트 페이지 — 근위 기사 QR(#01) 크게 표시 (+#02~#05 테스트용)
qr/
  qr_01_knight.png       근위 기사 QR #01 (630×630, 페이로드 일치)
  qr_02_general.png · qr_03_tank.png · qr_04_mage.png · qr_05_beast.png
vendor/
  jsQR.min.js            jsQR 1.4.0 로컬 번들 (BarcodeDetector 미지원 시 캔버스 폴백 디코더)
videos/
  knight_intro.webm      ⚡ 등장 도발 — VP9 알파 WebM (yuva420p, 720×1280, 24fps, 4초, 무음)
  knight_attack.webm     ⚔ 베기 공격 — VP9 알파 WebM
  knight_kneel.webm      💙 굴복 충성 — VP9 알파 WebM
  knight_intro_packed.mp4   ⚡ Safari용 Packed 알파 (상단 RGB + 하단 알파, 720×2560, H.264)
  knight_attack_packed.mp4  ⚔ Safari용 Packed 알파
  knight_kneel_packed.mp4   💙 Safari용 Packed 알파
audio/
  voices/knight_intro.mp3 · knight_resist.mp3 · knight_bow.mp3   (중저음 철갑 기사 보이스)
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

| 모드 | CSS | 특징 |
|---|---|---|
| **💎 불투명 AR (기본)** | `mix-blend-mode: normal` + `filter: brightness()` | 알파 채널 그대로 합성 — 밝은 실내에서도 갑옷이 배경과 섞이지 않고 **100% 불투명** |
| 🎭 홀로그램 | `mix-blend-mode: screen` | 어두운 부분이 날아가고 번개·검기·눈빛만 떠오름(보조 옵션) |
| ✨ 라이튼 | `mix-blend-mode: lighten` | 어두운 부분을 더 깔끔하게 제거, 대비·채도 상승(보조 옵션) |
| 🎞 원본 | `mix-blend-mode: normal` | 비교 확인용 — 알파 컷아웃 원본 그대로 표시 |

- 알파 영상은 사각형 테두리 자체가 투명하므로 페더 마스크를 쓰지 않습니다.
- 발밑 발광(`#groundGlow`)과 뒤 그림자(`#holoShade`, 불투명 모드에서는 최소화)로 접지감을 더합니다.
