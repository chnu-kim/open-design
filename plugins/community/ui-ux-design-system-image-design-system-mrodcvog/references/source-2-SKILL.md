---
name: ui-ux-design-system-image
description: 챠이로 쿠냐(Chyaro Kunya) VTuber 사이트를 위한 스크랩북 디자인 시스템 — Sweet Kitsch × Gothic Punk. 아날로그 다이어리 데코(줄노트·테이프·종이클립·폴라로이드·레이스), 종이/잉크/브라운 중립 팔레트에 절제된 소프트 핑크 액센트. VTuber·팬 커뮤니티·데뷔/프로필·귀엽고 엣지있는 웹 UI를 만들 때 이 스킬을 사용한다.
user-invocable: true
---

# UI/UX design system image Design System — Skill

VTuber **챠이로 쿠냐**의 데뷔/팬 사이트용 재사용 디자인 시스템 패키지입니다. 새
아티팩트를 생성하기 **전에** 이 패키지의 규칙·토큰·에셋을 먼저 읽으세요.

## What's inside

- `DESIGN.md` — 정본 규칙(맥락·색·타입·간격·레이아웃·컴포넌트·모션·보이스·안티패턴).
- `colors_and_type.css` — 재사용 토큰(브랜드/시맨틱 색, 라이트·다크 테마, 타입 스택·
  스케일, 간격, 라운드, 그림자, 모션). **이 파일이 색·타입의 정본.**
- `preview/` — 리뷰용 포커스 카드 10종(색·테마·타입·간격·라운드·그림자·버튼·입력·
  브랜드 에셋). 아래 README의 `## Preview Manifest` 참고.
- `assets/` — 보존된 실제 브랜드 키 비주얼(`chyaro-kunya-debut.png`,
  `brand-key-visual.png` · 인테이크 원본의 바이트 동일 복사).
- `ui_kits/app/` — 적용형 UI 키트(런처블 `index.html` + `components/*.jsx` 6종 +
  `README.md`). 토큰을 실제 제품 화면으로 조립한 예시.
- `context/` — 소스 컨텍스트와 `provenance/`(색 샘플링·에셋 출처 기록).

> 이 소스에는 연결된 코드 저장소·폰트 파일·빌드 런타임 아이콘이 없으므로
> `fonts/`, 루트 `build/`, `source_examples/` 는 **의도적으로 없습니다**(정직한 부재).
> 향후 해당 증거가 생기면 그때 추가하세요.

## Source context

- 제품: 1인 VTuber(챠이로 쿠냐)의 데뷔/프로필/팬 커뮤니티 웹.
- 스타일: 스크랩북 — Sweet Kitsch(소프트 핑크·곰돌이 같은 부드러움)와 Gothic
  Punk(검은 잉크·레이스·플랫폼 부츠)의 충돌. 아날로그 다이어리 데코.
- 근거: 단일 브랜드 키 비주얼 1장(`assets/chyaro-kunya-debut.png`)에서 색을
  픽셀 샘플링. 자세한 출처는 `context/provenance/color-and-asset-provenance.md`.

## When to use this skill

- VTuber/버추얼 스트리머/팬 커뮤니티/데뷔 안내 웹을 만들 때.
- "다꾸/스크랩북/다이어리/폴라로이드/마스킹테이프" 무드의 귀엽고 엣지있는 UI.
- 따뜻한 브라운·종이·잉크 중립 베이스에 절제된 핑크 포인트가 필요한 작업.
- 키치와 고딕을 한 화면에서 동시에 다뤄야 할 때.

피해야 할 곳: 채도 높은 SaaS 대시보드, 핑크/그라디언트 워시 중심의 화면(이 시스템의
안티패턴 — DESIGN.md §9).

## How to use

생성 전 다음을 **순서대로** 읽고 바인딩하세요.

1. `README.md` — 제품 개요·패키지 구성·프리뷰 매니페스트·재사용 워크플로.
2. `DESIGN.md` — 시각 규칙 전체(특히 §9 안티패턴).
3. `colors_and_type.css` — `:root` 토큰을 새 아티팩트의 첫 `<style>`/스타일시트에
   바인딩. 색·타입·간격은 직접 값 대신 항상 `var(--token)` 으로 참조.
4. `preview/` — 의도한 톤에 맞는 카드를 시각 레퍼런스로 확인.
5. `assets/`(필요 시 `build/`, `fonts/`) — 실제 브랜드 마크/에셋을 재그리지 말고
   보존 파일을 `<img>`/`url()` 로 로드.
6. `ui_kits/app/` — 컴포넌트 패턴(셸·네비·레일·메인·컴포저·메시지)을 참고해 조합.
   직접 JSX를 로드하는 엔트리라면 React·ReactDOM·Babel standalone을 포함하고 각
   컴포넌트를 `window.Name` 으로 노출.
7. (소스가 생기면) `source_examples/` 의 원본 구현을 확인.

## Design system highlights

- **팔레트:** 종이 `#ffffff` · 크라프트 브라운 `#76554b` · 고딕 잉크 `#181818` ·
  딥 로즈 액센트 `#e0a8b0`. 핑크는 화면당 최대 2회의 소액센트.
- **타입:** 시그니처 스크립트(Sacramento) + 고딕 세리프(Gloock) + 한글 산세리프
  (Gothic A1) + 손글씨(Nanum Pen). 스크립트/손글씨는 장식 텍스트 한정.
- **소재 은유:** 모든 표면은 종이 — 테이프·클립·폴라로이드·레이스로 "붙여" 구성.
- **대비의 정체성:** 키치 둥근맛(부드러운 라운드·핑크) ↔ 고딕 엣지(잉크 솔리드·
  하드 오프셋 그림자·직선 보더). 한쪽만 남기면 평범해진다.
- **테마:** `[data-theme="dark"]` 로 Gothic Punk 다크(charcoal 위 chalk) 전환.
- **접근성:** 모든 데코는 `aria-hidden`, 포커스 링은 핑크 2px, reduced-motion 가드 내장.
