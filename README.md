# 득템픽·초특가 레이더 (정적 웹)

**쿠팡 실사진 특가 50선** — 쿠팡 파트너스 오픈 API(골드박스 + 카테고리 베스트)에서 수집한 실제 상품을 실사진·실제 판매가로 보여 주는 정적 사이트입니다.
빌드 과정 없는 순수 정적 파일로 이루어져 있습니다. (`index.html`은 CSS·JS·내장 50선을 한 파일에 담은 단일 HTML, 약 77KB)

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 실사진 특가 웹 앱. `https:` 웹에서 `./feed.json`을 불러와 표시하고, 실패·오프라인에서는 내장 50선으로 폴백합니다. 상단 **▷ 자동 시작 / □ 중단** 토글, 플랫폼 칩(가로 스크롤), 카테고리 탭 6종(밑줄 탭), 가격대 필터·정렬, 검색, 실사진 카드(정사각 `object-fit:cover`, `loading=lazy`, `referrerpolicy=no-referrer`, 로드 실패 시 폴백 타일), 상세 시트(자동 카피 복사 · 쿠팡 파트너스 고지 포함), 찜·최저가 알림(`localStorage`). |
| `feed.json` | 큐레이션 실사진 특가 **50선**. 필드: `id · mall · cat · title · fullTitle · price · source · rocket · image · url · fetchedAt`. 가짜 원가·할인율 없음, 전 상품 `lptag=AF6410952`, 로켓배송 50/50. 패션 9 · 뷰티 10 · 가전·디지털 11(60%) / 홈·리빙 6 · 식품·생필품 8 · 키즈·육아 6(40%). |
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
python3 work/lowest-deal-app/build_feed_web.py         # work/deal-radar-repo/feed.json · 내장 블록 갱신
# index.html의 /*@@ITEMS:START@@*/ … /*@@ITEMS:END@@*/ 블록에 _web_embed.js 재주입
git -C work/deal-radar-repo add -A && git -C work/deal-radar-repo commit -m "chore(feed): refresh deals" && git -C work/deal-radar-repo push
```
