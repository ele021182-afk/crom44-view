# crom44 View — 서버 없는 단일 HTML 웹사이트

`index.html` **파일 하나**로 동작하는 무료 실시간 차트·지표 체크 페이지입니다. Flask 백엔드(`app.py`)가 하던 일(외부 API 호출·이평선 계산·온체인 조합·점수/코멘트)을 전부 **브라우저가 직접 무료 공개 API를 호출하고 JS에서 계산**하도록 옮겼습니다. 외부 CDN·폰트·스크립트 의존성 0개.

- 파일: `index.html` (196 KB / 약 192 KiB, 단일 파일) · `README.md`(이 문서)
- 대상: PC(≥1024px 와이드 2분할 레이아웃) / 아이폰 / 안드로이드 브라우저
- 문구: **"기준 체크용 · 투자 조언 아님"** 유지, 규칙 기반 체크만 수행
- 로컬에서 `index.html`을 더블클릭(`file://`)해도 그대로 동작합니다 (테스트된 소스들은 `Origin: null`도 허용).

---

## 1. 배포 — 3단계

### 방법 A. Netlify Drop (가장 빠름, 10초 · 무료 · 가입 불필요)

1. <https://app.netlify.com/drop> 을 연다.
2. 이 폴더(`crom44-view-web/`)를 통째로 **드래그 앤 드롭**한다 (또는 `index.html` 하나만 끌어다 놓아도 됨).
3. 잠시 후 생성된 `https://<랜덤-이름>.netlify.app` 주소를 열면 끝. (Netlify 계정으로 로그인하면 주소를 바꾸거나 사이트를 유지할 수 있음)

### 방법 B. GitHub Pages (무료 · 주소 고정)

1. GitHub에 새 **Public 저장소**를 만든다 (예: `crom44-view`). → **Add file → Upload files**로 `index.html`(과 `README.md`)을 올리고 Commit.
2. 저장소 **Settings → Pages**에서 Source = `Deploy from a branch`, Branch = `main`, 폴더 = `/ (root)` → **Save**.
3. 1~2분 뒤 `https://<아이디>.github.io/crom44-view/` 가 열리면 끝. (이후 파일을 올릴 때마다 자동 재배포)

### 방법 C. Vercel (선택)

1. <https://vercel.com/new> → **Import Git Repository**에서 위 저장소를 고르거나, Vercel CLI로 폴더에서 `vercel --prod`.
2. Framework Preset = **Other**, Build Command·Output 비움 → Deploy.
3. `https://<프로젝트>.vercel.app` 주소로 열림.

> 서버·DB·환경변수·빌드 과정이 없습니다. 어느 방법이든 `index.html` 하나만 올리면 됩니다.
> 휴대폰에서는 주소를 열고 **홈 화면에 추가**하면 앱처럼 쓸 수 있습니다.

---

## 2. 외부 API — 브라우저 CORS 실제 검증 결과 (2026-12-25, `curl -H "Origin: https://example.com"`)

| 용도 | 엔드포인트 | 결과 (`access-control-allow-origin`) | 사용 |
|---|---|---|---|
| 캔들·티커·호가·체결 (1순위) | `data-api.binance.vision/api/v3/klines · ticker/24hr · depth · trades` | **`*`** ✅ | 주 소스 (BTC·ETH·ETH/BTC·PAXG·SOL·XRP·AAVE) |
| 캔들·티커·호가·체결 (2순위) | `www.okx.com/api/v5/market/candles · history-candles · ticker · books · trades` | **Origin 반사** ✅ (OPTIONS도 200) | Binance 실패 시 자동 폴백 |
| 캔들·티커·호가·체결 (3순위) | `api.gateio.ws/api/v4/spot/candlesticks · tickers · order_book · trades` | **`*`** ✅ | 2차 폴백 |
| 선물 펀딩비 | `www.okx.com/api/v5/public/funding-rate` | **Origin 반사** ✅ | 자동 |
| 선물 미결제약정(OI) | `www.okx.com/api/v5/public/open-interest` | **Origin 반사** ✅ | 자동 |
| OI 24h 변동 · 롱숏 계정 비율 | `api.gateio.ws/api/v4/futures/usdt/contract_stats?interval=1d` | **`*`** ✅ | 자동 (OKX rubik 차단 대체) |
| 공포·탐욕 지수 | `api.alternative.me/fng/?limit=2` | **`*`** ✅ | 자동 |
| 도미넌스 BTC.D/ETH.D/USDT.D | `api.coinlore.net/api/global/` + `/api/ticker/?id=518` | **`*`** ✅ | 자동 (1순위) |
| 도미넌스 폴백 | `api.coingecko.com/api/v3/global` | **`*`** ✅ | CoinLore 실패 시 |
| 해시레이트·난이도 | `mempool.space/api/v1/mining/hashrate/1m` | **`*`** ✅ | 자동 |
| 멤풀 수수료 | `mempool.space/api/v1/fees/recommended` · `/api/mempool` | **`*`** ✅ | 자동 |
| 김프 (업비트 KRW 괴리) | `api.upbit.com/v1/ticker` + `open.er-api.com/v6/latest/USD` | **Origin 반사(=`null`도 허용)** ✅ | 자동 (호출 제한 600회/분) |
| BTC/PAXG 금비율 | Binance `BTCUSDT ÷ PAXGUSDT` 캔들·티커를 브라우저에서 나눠 계산 | 위와 동일 ✅ | 자동 (PAXG=금 프록시 근사) |

**CORS가 막혀서 코드에서 아예 호출하지 않는 소스 (억지 프록시 안 씀 · UI에 정직하게 표기)**

| 소스 | 결과 | 대체 |
|---|---|---|
| `www.okx.com/api/v5/rubik/stat/*` (OI 변동·롱숏 원본) | `Access-Control-Allow-Origin` **없음** ❌ | Gate.io `contract_stats` (`*`) 사용 |
| `api.coinmarketcap.com/data-api/v3/global-metrics/...` | ACAO **없음** ❌ | CoinLore / CoinGecko |
| `fapi.binance.com` (선물) · `api.bybit.com` | 이 서버 기준 **HTTP 451 / 403** ❌ | OKX + Gate 선물 공개 API |

- 온체인 탭 상단에 "무료 공개 API · 브라우저 직접 호출" 배지와 차단 소스 안내문을 표시합니다.
- 조회 실패 시 카드 배지가 `조회 실패`로 바뀌고, 같은 세션에서 받아 둔 직전 값이 있으면 그 값을 유지합니다(stale fallback).

---

## 3. 서버에서 하던 계산 → 브라우저로 옮긴 것

| 기존 Flask | 지금 |
|---|---|
| `api/load` | `loadInitial()` — BTC/ETH 주봉 500봉 + 온체인 병렬 로드 |
| `api/market?symbol&interval` | `marketData()` — 캔들(1w 500 / 1M 300 / 그 외 450) + 티커 + 호가 12 + 체결 20 병렬, 실패 시 OKX → Gate 폴백 |
| `api/indicators` | `buildIndicatorsClient()` — 주봉 EMA 20/60/120/200/365 · MA 50/365 · EMA 50, 일봉 EMA 20/120/200, 월봉 EMA 20/60을 **클라이언트에서 직접 계산** (`emaSeries`/`smaSeries`), `short`(봉수 부족)·`current`·`intervals` 동일 구조 |
| `api/onchain` | `getOnchain()` — 공포탐욕 · 펀딩비 · OI · OI 24h · 롱숏 · 도미넌스 · 해시레이트 · 멤풀 · BTC/PAXG · 김프 병렬 + 부분별 TTL 캐시 |
| 서버 파일 캐시 | 메모리 `MEMO` 캐시 (TTL: 캔들 20s · 티커/호가/체결 8s · 펀딩/OI 40s · 도미넌스 3분 · 해시 5분 · 공포탐욕 10분 · 환율 6h) — **⟳ 새로고침**을 누르면 캐시를 비우고 즉시 재조회 |
| 45초 폴링 | 그대로 유지 (탭이 숨겨진 동안은 쉼) |

- BTCXAU / ETHBTC 추세 체크(점수·코멘트)도 클라이언트의 `ensureWeekly('BTC/PAXG')`, `ensureWeekly('ETHBTC')`로 주봉을 받아 동일하게 계산합니다.
- `localStorage` 키(`cv_*`: 지표 토글·수동 입력·계산기·종목별 설정)와 `sessionStorage` 키(`cv_s_*`: 분할/타임프레임/심볼)는 기존 앱과 동일한 접두사를 그대로 씁니다.

---

## 4. 화면·조작 요약

- **차트(좌측/상단)**: BTC/USDT · ETH/USDT 2분할 기본. 상단 칩으로 ETH/BTC · BTC/PAXG(금) · SOL · XRP · AAVE 전환, 15m/1h/4h/1d/1w/1M, 1분할/2분할 토글. 로그/선형(LOG/LIN), 휠 확대·드래그 이동, 모바일 핀치 줌, 길게 눌러/탭으로 십자선·툴팁.
- **차트 좌상단 범례**: 1줄 초간결(`W20 49.2k  W200 54.1k  W365 53.4k`) — 최대 4개 + `+N`.
- **기본 ON**: 이평선 `20W EMA · 200W EMA · 365W EMA` 3개 + 자동작도 `기준선 · 몸통 RSI 다이버전스`. 나머지(60W/120W/365W MA/50W MA/일봉 20·120·200/월봉 20·60, 클러스터·피보나치·추세선)는 `crom44 작도` 탭에서 하나씩 켤 수 있습니다(켠 상태는 기기에 저장).
- **우측 패널 탭**: `crom44 작도`(이평선·기준선·자동작도·5분할 계산기) / `호가·체결` / `온체인·코멘트`(자동 지표 + 수동 입력 슬롯 + crom44 점수표·코멘트) / `기준표`(플레이북 요약) / **`질문`**.
- **질문 탭**: `지금 BTC 어때?`, `ETH 지금 자리?`, `365W/200W 얼마?`, `다이버전스 있어?`, `5분할 어떻게?`, `BTCXAU 기준은?`, `알트 사도 돼?` 칩을 누르거나 직접 입력 후 Enter / `보내기`.
  - **AI API 키 없이 브라우저 안에서 바로 답하는 규칙 기반 엔진**입니다. 실시간 가격·24h 등락률·주봉 이평선·RSI·다이버전스·온체인(공포탐욕·펀딩비·OI·롱숏·도미넌스·해시레이트·BTC/PAXG·김프)·수동 입력값·crom44 점수/판단 라벨·플레이북 원칙을 조합해 숫자가 들어간 답을 즉시 생성합니다.
  - 대화는 `sessionStorage`(`cv_ask_hist`)에 남아 탭을 닫기 전까지 유지됩니다. 외부 AI 서비스로 어떤 내용도 전송하지 않습니다.
- **모바일 확인 포인트**: `.pane-chart`가 `flex:none; min-height:300px`에 분할 시 400px/320px로 고정 유지되고(이전 높이 버그 수정 상태), 차트는 세로 바깥 스크롤·가로 드래그/핀치로 동작합니다.
- **PC 확인 포인트(≥1024px)**: 좌측 2분할 차트 + 우측 432px(1024~1220px 구간 380px) 지표/호가/온체인/질문 패널 고정 레이아웃, `#side`만 내부 스크롤.

---

## 5. 확인용 체크리스트

```bash
# 1) 외부 리소스 0개인지
grep -c '<script[^>]*src=' index.html      # → 0
grep -c '<link' index.html                 # → 0

# 2) 기존 서버 API 잔여 호출 0건인지
grep -nE "['\"]api/(load|market|indicators|onchain)" index.html   # → 결과 없음

# 3) 문법 체크(QuickJS 파이썬 모듈)
python3 - <<'EOF'
import re, quickjs
s = open('index.html', encoding='utf-8').read()
js = re.search(r'<script[^>]*>(.*?)</script>', s, re.S).group(1)
quickjs.Context().eval('new Function(' + __import__('json').dumps(js) + '); "OK"')
print('syntax OK')
EOF
```

## 6. 알려진 한계

- 무료 공개 API의 요청 제한(특히 업비트 티커 600회/분)을 넘지 않도록 캐시 TTL을 두었습니다. 여러 탭을 동시에 오래 열어 두면 일시적으로 `조회 실패` 배지가 뜰 수 있고, 다음 폴링에 다시 복구됩니다.
- PAXGUSDT는 금 가격 프록시 근사치이며 PAXG 상장(2020-09) 이전 데이터가 없어 BTCXAU의 365W 이평은 봉수 부족으로 표시됩니다(200W EMA로 대체 확인).
- 브라우저(회사/학교·일부 통신사 방화벽, 광고 차단기)에 따라 API 호출이 막히면 그 카드만 `조회 실패`로 표시됩니다. 이 경우 OKX·Gate 등 폴백 소스를 순서대로 시도합니다.
- 투자 조언이 아닙니다. crom44가 공개한 기준을 규칙으로 체크하는 참고용 도구입니다.
