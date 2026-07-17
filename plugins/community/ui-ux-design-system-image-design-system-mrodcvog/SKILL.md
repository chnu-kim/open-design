# UI/UX design system image Design System

> **챠이로 쿠냐 (Chyaro Kunya)** · VTuber 데뷔/팬 사이트
> 스크랩북 스타일 — Sweet Kitsch × Gothic Punk · 아날로그 다이어리 데코
> Category: Custom · Surface: web

재사용 가능한 Open Design 디자인 시스템 패키지입니다. 다른 프로젝트가 이 시스템을
불러와 일관된 VTuber 스크랩북 UI를 생성할 수 있도록, 규칙(`DESIGN.md`)·토큰
(`colors_and_type.css`)·리뷰 프리뷰·적용 UI 키트·보존 에셋을 함께 담았습니다.

---

## Product Overview

> **Product:** *Chyaro Kunya* is a single-streamer **VTuber** debut & fan-community
> **web product**. This design system **supports** the debut/profile, navigation,
> stream-schedule, and fan-guestbook surfaces, and **provides** scrapbook
> components, light/dark (Gothic Punk) themes, and source-backed tokens **designed**
> from one preserved brand key visual.

- **무엇인가:** 1인 VTuber(버추얼 스트리머) **챠이로 쿠냐**의 데뷔·프로필·팬
  커뮤니티 웹사이트를 위한 디자인 시스템. 무드는 손으로 꾸민 다이어리(다꾸) —
  줄이 그어진 노트 종이 위에 검은 종이클립·마스킹테이프·리본·폴라로이드로 콘텐츠를
  붙여 구성합니다. 달콤한 키치(소프트 핑크·부드러움)와 고딕 펑크(검은 잉크·레이스·
  플랫폼 부츠)를 한 화면에서 충돌시킵니다.
- **주요 UI 서피스:** 데뷔 히어로/프로필, 좌측 내비게이션, 방송 스케줄 레일,
  팬 방명록(컴포저 + 메시지), 갤러리/클립·굿즈 안내. (`ui_kits/app/` 에서 셸·네비·
  레일·메인·컴포저·메시지 역할로 구현.)
- **핵심 역량(근거):** 데뷔 카운트다운/스케줄 안내, 팔로우·후원 CTA, 팬 방명록
  남기기/반응, 라이트·다크(Gothic Punk) 테마 전환. 이 역량들은 단일 브랜드 키
  비주얼과 소스 컨텍스트 설명(아래)에서 도출했습니다.

### 소스 출처 (Source references)

| 항목 | 상태 |
|---|---|
| GitHub 저장소 | 연결 없음 → `context/github/` 증거 없음, 인테이크 명령 없음 |
| 로컬 코드 폴더 | 연결 없음 → `context/local-code/` 증거 없음 |
| Figma | 연결 없음 |
| 폰트 파일 | 제공 없음 → `fonts/` 없음(Google Fonts 대체 바인딩) |
| 빌드/런타임 아이콘 | 증거 없음 → 루트 `build/` 없음 |
| 원본 소스 컴포넌트 | 증거 없음 → `source_examples/` 없음 |
| 브랜드 에셋 | `Screenshot 2026-06-04 at 8.36.50 AM.png` 1장 → `assets/` 에 보존 |

근거 문서: `context/source-context.md`(설정 시 캡처), 색·에셋 출처
`context/provenance/color-and-asset-provenance.md`. 색은 키 비주얼에서 픽셀
샘플링한 실측값입니다(추측 아님).

---

## Package Contents (패키지 구성)

```
.
├─ DESIGN.md                 # 정본 규칙 문서(맥락·색·타입·간격·레이아웃·컴포넌트·모션·보이스·안티패턴)
├─ colors_and_type.css       # 재사용 토큰(색·타입·간격·라운드·그림자·모션) — 색/타입의 정본
├─ README.md                 # 이 문서
├─ SKILL.md                  # 에이전트용 스킬 엔트리(YAML frontmatter + 사용 가이드)
├─ assets/
│  ├─ chyaro-kunya-debut.png # 보존된 실제 키 비주얼(인테이크 원본의 바이트 동일 복사)
│  └─ brand-key-visual.png   # 동일 파일의 편의 별칭
├─ assets_Screenshot-2026-06-04-at-8.36.50-AM.png  # 인테이크 원본(루트, 미변경)
├─ preview/                  # 리뷰용 포커스 카드 10종 (아래 Preview Manifest)
├─ ui_kits/app/              # 적용형 UI 키트(런처블 index.html + components/*.jsx 6종 + README)
└─ context/
   ├─ source-context.md      # 설정 단계에서 캡처된 소스 컨텍스트
   └─ provenance/color-and-asset-provenance.md  # 색 샘플링·에셋 출처
```

> 이 패키지에 **없는** 디렉터리와 그 이유: `fonts/`(브랜드 폰트 파일 미제공),
> 루트 `build/`(빌드/런타임 아이콘 증거 없음), `source_examples/`(원본 소스 코드
> 저장소 없음). 가짜 에셋으로 채우지 않고 정직하게 비워 두었습니다. 패키지 감사
> (`design-system-package-audit`)도 이 항목들을 요구하지 않습니다.

---

## Preview Manifest

리뷰어는 우측 **Design System** 탭에서 아래 카드를 확인하세요. 각 카드는
`../colors_and_type.css` 토큰을 로드합니다.

| 카드 (정확한 경로) | 무엇을 보는가 | 시연하는 소스 근거 토큰/에셋/컴포넌트 |
|---|---|---|
| `preview/colors-primary.html` | 8개 브랜드 핵심 색 스와치 | `--brand-*` (키 비주얼에서 샘플링한 paper/brown/ink/pink/taupe/line) |
| `preview/colors-theme-light.html` | 라이트 테마 시맨틱 역할 표 + 실제 노트 룰 배경 | `--bg/--surface/--fg/--accent/--border-strong` 등 라이트 토큰 |
| `preview/colors-theme-dark.html` | Gothic Punk 다크 테마 스와치 | `[data-theme="dark"]` 의 charcoal/chalk/로즈 토큰 |
| `preview/typography-specimens.html` | 4개 패밀리 + 9단 스케일 스페시멘 | `--font-script/display/body/hand/mono`, `--text-*` |
| `preview/spacing-tokens.html` | 4px 베이스 간격 스케일 바 | `--space-1 … --space-9` |
| `preview/spacing-radius.html` | 라운드 5단 + "테이프는 직각" 규칙 | `--radius-xs … --radius-pill` |
| `preview/spacing-shadows.html` | 4단 그림자(tape/card/lift/cut) | `--shadow-tape/card/lift/cut` |
| `preview/components-buttons.html` | 버튼 위계(primary/secondary/accent/ghost) + 칩/상태 | 버튼·칩 컴포넌트 규칙, 모티프 SVG 아이콘 |
| `preview/components-inputs.html` | 폼 필드 + 줄노트 텍스처 방명록 컴포저 + 클립/테이프 데코 | 입력·폼 규칙, 포커스 핑크 링 |
| `preview/brand-assets.html` | 폴라로이드로 핀 고정한 **실제 보존 키 비주얼** + `url()` 사용 + 모티프 | `assets/chyaro-kunya-debut.png`, `assets/brand-key-visual.png` |

`preview/brand-assets.html` 은 보존 파일을 `<img>` 와 CSS `url(...)` 로 실제
로드합니다(인라인 재드로잉 아님).

---

## Reuse Workflow (재사용 워크플로)

1. **읽기:** 새 아티팩트 생성 전 `DESIGN.md`(특히 §9 안티패턴) → `colors_and_type.css`
   → 관련 `preview/` 카드 순으로 확인.
2. **토큰 바인딩:** `colors_and_type.css` 를 첫 `<style>`/스타일시트에 로드하고,
   색·타입·간격은 직접 값 대신 `var(--token)` 으로 참조. 다크는 `data-theme="dark"`.
3. **에셋 재사용:** 브랜드 마크를 재그리지 말고 `assets/` 의 보존 파일을 `<img>`/
   `url()` 로 로드.
4. **컴포넌트 조합:** `ui_kits/app/components/` 의 역할 컴포넌트(셸·네비·레일·메인·
   컴포저·메시지) 패턴을 차용. 직접 JSX 엔트리는 React·ReactDOM·Babel standalone을
   포함하고 각 컴포넌트를 `window.Name` 으로 노출(`ui_kits/app/index.html` 참고).
5. **검증:** 패키지 변경 후
   `"$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings`
   를 통과시킨 뒤, 드래프트를 **퍼블리시**해야 다른 프로젝트가 사용할 수 있습니다.

## 빠른 미리보기

```bash
# preview 카드는 정적 파일이라 그냥 열어도 됩니다.
# UI 키트(JSX 외부 로드)는 정적 서버에서 확인하세요:
cd ui_kits/app && python3 -m http.server 8080   # → http://localhost:8080
```

## Provenance

Formalized by Open Design from candidate aa2fdc6a-79ea-4152-9378-c1be880582cc.
