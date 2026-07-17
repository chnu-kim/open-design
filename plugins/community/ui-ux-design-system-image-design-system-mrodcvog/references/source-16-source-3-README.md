# ui_kits/app — 챠이로 쿠냐 VTuber 사이트 적용 키트

`colors_and_type.css` 토큰을 실제 제품 화면으로 조립한 **적용형(applied) UI 키트**
입니다. 단일 1인 VTuber(챠이로 쿠냐)의 데뷔/프로필/팬 커뮤니티 웹을 모델링하며,
DESIGN.md의 스크랩북(Sweet Kitsch × Gothic Punk) 규칙을 코드로 보여줍니다.

## Structure (구조)

```
ui_kits/app/
├─ index.html              # 런처블 엔트리: React/ReactDOM/Babel + 토큰 로드 → <App/> 마운트
├─ README.md               # 이 문서
└─ components/
   ├─ App.jsx              # 앱 셸 — 모든 역할 컴포넌트를 한 화면으로 조합 (window.App)
   ├─ Sidebar.jsx          # 네비게이션 — 손글씨 라벨 + 모티프 아이콘 + 테이프 활성표시
   ├─ ProfileHero.jsx      # 메인 — 폴라로이드로 핀 고정한 실제 키 비주얼 + 시그니처 헤드라인
   ├─ ScheduleList.jsx     # 레일 — 방송 스케줄 카드(요일/시간/플랫폼/LIVE 칩)
   ├─ GuestbookComposer.jsx# 컴포저 — 줄노트 텍스처 텍스트영역, useState 인터랙션
   └─ FanMessage.jsx       # 메시지 — 테이프로 붙인 팬 방명록 쪽지(아바타/하트)
```

## 동작 방식 (런타임 계약)

- `index.html` 은 정적 목업이 아니라 **실제로 렌더되는 브라우저 엔트리**입니다.
- 로드 순서: ① React·ReactDOM·Babel standalone → ② `../../colors_and_type.css`
  → ③ `components/*.jsx` 각 파일 → ④ 인라인 스크립트가 `window.App` 을
  `#root` 에 `ReactDOM.createRoot(...).render(<App/>)` 로 마운트.
- 각 컴포넌트 파일은 끝에서 `window.X = X; globalThis.X = X;` 로 동일 이름의
  브라우저 글로벌을 노출합니다. 별도 번들러/모듈 시스템이 필요 없습니다.
- `App.jsx` 는 `const { Sidebar, ProfileHero, ... } = window;` 로 역할 컴포넌트를
  읽어 하나의 제품형 서피스로 **조합**합니다(스크립트 나열이 아님).

## Usage (사용 워크플로)

> To reuse: **copy** a role component from `components/`, **compose** it inside
> `App.jsx`, and **use** the `var(--token)` values from `../../colors_and_type.css`.

1. 로컬에서 보려면 이 폴더 기준으로 정적 서버를 띄우세요(예:
   `python3 -m http.server`) — `file://` 직접 열기는 일부 브라우저에서 `type="text/babel"`
   외부 스크립트 로드를 막을 수 있습니다. Open Design 프리뷰/Design System 탭에서는
   그대로 렌더됩니다.
2. 새 화면을 추가하려면 `components/`에 `*.jsx`를 만들고 끝에서 `window.이름 = 이름`
   을 노출한 뒤, `index.html`에 `<script type="text/babel" src=...>` 한 줄과
   `App.jsx`의 조합부에 추가하세요.
3. 색·타입·간격은 직접 값을 쓰지 말고 항상 `var(--token)` 으로 참조하세요. 토큰은
   `../../colors_and_type.css` 가 정본입니다.

## Design Notes (디자인 노트)

> Notes on layout, colors, typography, and tokens — all sourced from `DESIGN.md`
> and `../../colors_and_type.css`.

- **종이 은유:** 모든 표면은 종잇장. 카드는 테이프/클립으로 고정, 강조는 폴라로이드.
- **플로리시 1개 규칙:** `ProfileHero` 가 화면당 단 하나의 플로리시(폴라로이드 키
  비주얼 + 스크립트 헤드라인)를 차지합니다.
- **핑크 절제:** 핑크 액센트는 후원/방명록 CTA 등 화면당 최대 2회.
- **고딕 엣지:** Primary 버튼·입력 보더·스케줄 카드는 잉크 솔리드/하드 오프셋으로
  키치한 둥근맛과 대비를 만듭니다.
- **접근성:** 데코(테이프/클립/리본)는 전부 `aria-hidden`, 포커스 링은 핑크 2px.

## 소스 근거 (Source basis)

- 시각·색·모티프: 보존된 브랜드 키 비주얼 `../../assets/chyaro-kunya-debut.png`
  (인테이크 스냅샷의 바이트 동일 복사본). `ProfileHero` 와 프리뷰
  `preview/brand-assets.html` 에서 실제로 로드합니다.
- 규칙: 루트 `../../DESIGN.md`, 토큰: `../../colors_and_type.css`.
- 컴포넌트 역할 구성(셸/네비/레일/메인/컴포저/메시지)은 VTuber 팬 사이트라는
  제품 맥락(`context/source-context.md`)에 맞춰 정의한 적용 예시입니다. 연결된
  소스 코드 저장소가 없어 원본 구현을 복사한 `source_examples/` 는 포함하지
  않습니다(정직한 부재).
