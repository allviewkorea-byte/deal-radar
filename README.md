# 득템픽·초특가 레이더 (정적 웹)

**쿠팡 실사진 특가 50선** — 쿠팡 파트너스 오픈 API(골드박스 + 카테고리 베스트)에서 수집한 실제 상품을 실사진·실제 판매가로 보여 주는 정적 사이트입니다.
빌드 과정 없는 순수 정적 파일로 이루어져 있습니다. (`index.html`은 CSS·JS·내장 50선을 한 파일에 담은 단일 HTML, 약 86KB)

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 실사진 특가 웹 앱. `https:` 웹에서 `./feed.json`을 불러와 표시하고, 실패·오프라인에서는 `localStorage['deal-live-feed']` → 내장 50선 순으로 폴백합니다. 상단 **▷ 자동 시작 / □ 중단** 토글, 플랫폼 칩(가로 스크롤), 카테고리 탭 6종(밑줄 탭), 가격대 필터·정렬(추천순·할인율순·낮은 가격순·높은 가격순), 검색, 실사진 카드(정사각 `object-fit:cover`, `loading=lazy`, `referrerpolicy=no-referrer`, 로드 실패 시 폴백 타일), 상세 시트(자동 카피 복사 · 쿠팡 파트너스 고지 포함), 찜·최저가 알림(`localStorage`). **빨간 % 배지**는 `discountPct`(공개 표시 정가 교차 검증) 또는 `dropPct`(가격 이력 하락)가 있는 상품에만 표시되고, 정가 줄긋기·절약 배지(`-139,200원`)가 함께 붙습니다. `%`가 없는 상품은 진한 `오늘만 · 골드박스` 리본 / 빨간 `초특가 픽`·`실시간 1위` 태그 / 1줄 어필 문구로 표시합니다. |
| `feed.json` | 큐레이션 실사진 특가 **50선**(첫 화면 히어로 = 검증 할인 골드박스 + 고매력 뷰티·전자). 필드: `id · mall · cat · title · fullTitle · price · origPrice · discountPct · wowPrice · pending · prevPrice · dropPct · dropAmt · appeal · slot · rank1 · source · rocket · image · url · fetchedAt`. 가짜 원가·할인율 0건 — `origPrice/discountPct`는 판매가를 공개 가격기록과 대조해 검증한 20선(골드박스 13 + 카테고리 베스트 7, 6개 카테고리 모두)만, `pending:true`는 정가 확인 중(배지 보류) 12선, 나머지 18선은 공개 정가 기록 없음, `prevPrice/dropPct/dropAmt`는 `price_history.json`의 직전 수집가 대비 실제 하락이 있을 때만 채워집니다(2026-12-25 첫 기준선 스냅샷이라 현재 전부 `null`). 전 상품 `lptag=AF6410952`, 로켓배송 49/50. 패션 9 · 뷰티 10 · 가전·디지털 11(60%) / 홈·리빙 6 · 식품·생필품 8 · 키즈·육아 6(40%). |
| `llms.txt` | 처음 방문한 사용자의 피클이 사이트 구조와 `feed.json` 형식, 미니앱 `deal-live-feed` 동기화 방법을 바로 이해하도록 만든 안내서. |
| `og-main.png` | OG 공유 카드 이미지 (1200×630). |
| `favicon.png`, `apple-touch-icon.png` | 사이트 아이콘. |
| `robots.txt`, `sitemap.xml` | 검색 안내. |
| `wrangler.jsonc` | Cloudflare Workers 정적 에셋 설정 (`assets.directory = "."`). Cloudflare 대시보드에서 이 저장소를 연결할 때 사용. |
| `README.md` | 이 문서. |

## 데이터·개인정보 안내

- 모든 상품은 쿠팡 파트너스 오픈 API에서 수집한 **실제 상품**입니다. 예시·가짜 상품 0건.
- 실제 전화번호·토큰·API 키·비밀값은 포함되어 있지 않습니다. (쿠팡 파트너스 키는 수집 스크립트가 환경변수에서만 읽으며, 이 저장소에는 들어가지 않습니다.)
- 사이트에서 입력하는 값과 찜·알림 상태는 방문자 브라우저의 `localStorage`에만 저장됩니다. 서버 백엔드는 없습니다.
- **필수 고지**: `이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.` — 푸터, 상세 시트, 복사되는 카피에 모두 포함되어 있습니다. 문구를 지우거나 바꾸지 마세요.
- 상품 이미지는 쿠팡 CDN(`*.coupangcdn.com`) 원본 URL을 참조하며, 가격·재고는 수시로 변동됩니다.
- **할인율·정가 출처**: 쿠팡 파트너스 Open API 에는 정상가 필드가 없습니다(실응답 필드 확인). 그래서 판매가는 API `productPrice`, 정가는 쿠팡 공개 가격기록 3곳(`rankingbox.kr` · `goldbox.today` · `goodbuy.im`)이 표시한 정가를 대조했습니다. 판매가가 출처 확인가와 원 단위로 같고, `round((정가−판매가)/정가×100)`이 출처 표시 %와 같으며, 정가가 관측 최고 판매가의 2.5배 이하이고, 출처 간 정가가 일치하는 **20선만** `origPrice/discountPct`를 넣었습니다. 정가는 있으나 근거가 약한 **12선은 `pending:true`(회색 '정가 확인 중', % 숫자 없음)**, 공개 정가 기록이 없는 18선은 배지가 없습니다. 검증표: `work/lowest-deal-app/price_verification.md` · 검증 스크립트: `work/lowest-deal-app/verify_discounts.py`. 쿠팡 상품/골드박스 페이지 직접 요청은 Akamai 403으로 차단되어 긁지 않았습니다.
- **가격 이력**: `work/lowest-deal-app/price_history.json` (`{productId: [{ts, price}, ...]}`, 89개 상품) — 매 수집마다 자동으로 쌓이고, 직전보다 내려간 경우에만 `dropPct`·`dropAmt`·`prevPrice`가 붙습니다.

## 배포 메모

### GitHub Pages (현재 라이브)

- 저장소: `https://github.com/allviewkorea-byte/deal-radar` (public — 비밀값 0개)
- 라이브 주소: `https://allviewkorea-byte.github.io/deal-radar/`
- `feed.json`: `https://allviewkorea-byte.github.io/deal-radar/feed.json`
- `main` 브랜치에 푸시하면 자동 배포됩니다.

### Cloudflare 커스텀 도메인 `deal.allviewkorea.com` (대시보드에서 1단계)

저장소에 `wrangler.jsonc`가 있어 Cloudflare **Workers Builds** 정적 에셋 모드로 그대로 배포됩니다. (기존 `ssakthree.allviewkorea.com`과 같은 방식)

1. Cloudflare 대시보드 → **Workers & Pages → Create → Workers** → **Import from GitHub** 에서 `allviewkorea-byte/deal-radar` 선택 (Build command 비움, Deploy command `npx wrangler deploy`, Root directory `/`, 브랜치 `main`). 또는 **Pages** 로 연결한다면 Build output directory = `.`
2. 배포된 Worker/Pages → **Settings → Domains & Routes → Add → Custom domain** → `deal.allviewkorea.com` 입력 (allviewkorea.com이 같은 계정이면 DNS 레코드가 자동 생성됩니다).
3. `curl -I https://deal.allviewkorea.com/` 가 `HTTP/2 200` 인지 확인한 뒤, `index.html`의 OG `og:url`·`og:image`·`canonical`·`SITE`·`PROMPT_START` 주소와 `llms.txt`·`sitemap.xml`의 주소를 `https://deal.allviewkorea.com/`로 바꿔 주세요.

> 위 1~2단계 전까지는 `deal.allviewkorea.com`이 라이브가 아닙니다(DNS 미연결). 안내·프롬프트에는 라이브인 `https://allviewkorea-byte.github.io/deal-radar/` 주소를 사용합니다.

## 갱신 방법

```bash
python3 work/lowest-deal-app/fetch_coupang.py          # catalog_raw.json 갱신 (환경변수 키 사용)
python3 work/lowest-deal-app/build_feed_web.py --inject work/deal-radar-repo/index.html   # feed.json · price_history 스냅샷 · index.html 내장 50선 재주입
python3 work/lowest-deal-app/build_catalog.py --inject work/lowest-deal-app/index.html   # (미니앱 내장 24선 폴백 갱신)
python3 work/lowest-deal-app/verify_discounts.py   # price_sources_2026-12-25.json(공개 정가 기록) → verified_discounts.json · price_verification.md
git -C work/deal-radar-repo add -A && git -C work/deal-radar-repo commit -m "chore(feed): refresh deals" && git -C work/deal-radar-repo push
```
