<img width="2816" height="1536" alt="Gemini_Generated_Image_gxpeiigxpeiigxpe" src="https://github.com/user-attachments/assets/ee943e07-3445-45a2-b8d4-abbc121e7970" />

# 🔗 Link 
1. https://www.cryptoexp.xyz
2. https://www.cryptoexp.xyz/dashboard

# Service
기존 암호화폐 프리미엄 서비스들은 다양한 암호화폐 거래소를 제공하지 않았고, 통화도 KRW에 대한 비교만 제공했습니다.<br/>
제 서비스는 다양한 거래소, 다른 통화(EUR, JPY 등)간 프리미엄 계산이 모두 다 가능하도록 바꿔봤습니다.<br/>
이를 바탕으로 국내 사용자들 뿐아니라 국외 사용자들도 거래소간 프리미엄을 한눈에 볼 수 있도록 하여 최적의 거래 기회를 제공할 수 있게됩니다.

# Stack 

## Infrastructure & CI/CD

<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"> <img src="https://img.shields.io/badge/GitHub%20Runners-2088FF?style=for-the-badge&logo=github&logoColor=white"> <img src="https://img.shields.io/badge/Docker%20Hub-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white">
<img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white"><img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white">

## 🖥️ Server

<img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white"> <img src="https://img.shields.io/badge/Drizzle-4A4A55?style=for-the-badge&logo=drizzle&logoColor=white"> <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">

## 🧑‍💻 Client

<img src="https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img src="https://img.shields.io/badge/Zustand-orange?style=for-the-badge&logo=zustand&logoColor=white">
<img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white">
<img src="https://img.shields.io/badge/shadcn/ui-000000?style=for-the-badge&logo=tailwindcss&logoColor=white">
<img src="https://img.shields.io/badge/React--Haiku-61DAFB?style=for-the-badge&logo=react&logoColor=white">

## 📦 Common

<img src="https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black"> <img src="https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white">
<img src="https://img.shields.io/badge/zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white">
<img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white">

# Lighthouse score
<img width="502" height="193" alt="스크린샷 2026-01-22 오전 1 52 27" src="https://github.com/user-attachments/assets/22556ec5-56e8-4107-935d-13b0738ce5c4" />


# 🛠️ 구현 기능 및 기술적 의사결정

## 실시간 데이터 수집

### 1. **데이터 수집 다이어그램**
<img width="1604" height="863" alt="스크린샷 2026-01-21 오후 9 25 29" src="https://github.com/user-attachments/assets/08b35023-e459-41b9-a9a8-7c8cb3dc1943" />

### 2. **거래소 Websocket을 사용한 거래소 실시간 데이터 수집**
  - Template Method 패턴으로 거래소별 시세 수집 프로세스의 표준 정의
  - Strategy 패턴을 통해 각 거래소의 상이한 API 통신 로직을 캡슐화하여 새로운 거래소 확장에 용이한 구조 설계
    
### 3. **환율 데이터 크롤링**
  - 거래소 간 프리미엄 계산에 필요한 yahoo finance 환율 데이터 크롤링 (yahoo-finance2)

### 4. **용어집의 필요성**
  - 수집 모듈의 코드의 구조를 명료하게 하기위해 사용한 방법으로 문서화를 진행했습니다.
```md
# 📖 Crypto Express(Spot)

## 거래소: Exchange

- 가상자산(코인/토큰)을 매매할 수 있는 플랫폼
- e.g: Upbit, Binance, OKX

## 트레이딩 카테고리: Trading Category

- Spot(+margin), derivative(+futures, options)

## 마켓 : Market

- 특정 baseAsset으로 거래되는 곳
- e.g:
  - `BTC/USDT`, `ETH/USDT` → **USDT Market**
  - `BTC/KRW`, `ETH/KRW` → **KRW Market**
  - `BTC/USDT`, `BTC/KRW` → **Market**

## 자산: Asset

- 거래 가능한 모든 것, 코인, 화폐 등
- e.g: `BTC`, `ETH`, `USDT`

## 기준 자산: Base Asset

- 거래 대상이 되는 자산
- e.g: `BTC/KRW` → **BTC**

## 비교자산: Quote Asset

- 가격을 매기는 기준이 되는 자산
- e.g: `BTC/KRW` → **KRW**

## 심볼: Symbol

- 두 자산(Base + Quote)이 조합된 거래 쌍, 즉 ID 로 사용할 수 있는 상품
- e.g: `BTC-USDT`, `BTC-KRW`, `BTC/USDT`
- convention: `Base/Quote` 로 사용

## 티커: Ticker

- Asset들의 주가 정보 시세표시기 라고도 함 (numeric한 정보들)
- 정보에는 다음과 같은 데이터들이 포함됨
  - Price
  - Volume
  - Change Rate
  - etc

---

# 통화(Currency) 관련

## Fiat

- 국가에서 실제로 사용하는 법정 화폐
- 예시: KRW(한국 원), USD(미국 달러), EUR(유로)

## Stable Coin as SC(암호화폐로 발행된 통화)

- Fiat-backed 된 자산
- USDT, USDC, PYUSD 등
```
수집 모듈의 복잡성 때문에 구체적인 용어집을 만들어서 각 거래소마다 다른 용어를 제 프로젝트 기준에 맞게 재정의하여 일관된 네이밍 컨벤션 제공하였고<br/>
이를 바탕으로 다이어그램 및 구체적인 비즈니스 로직까지 이끌어 냈습니다.


## 실시간 데이터 송출

### 1.데이터 송출 다이어그램
<img width="1486" height="411" alt="스크린샷 2026-01-22 오전 1 06 40" src="https://github.com/user-attachments/assets/740371b2-9b74-46bd-a0a4-82338dcba159" />

### 2. **zlib을 통한 데이터 압축**
   - 기존 64.44KB 크기로 송출되던 데이터를 zlib을 활용해 11.2KB로 최적화<br/>
     (데이터 비교 참고자료: https://velog.io/@hunter_joe99/websocket-data-%ED%85%8C%EC%8A%A4%ED%8C%85)

### 3. **데이터 비교 알고리즘 구축**
   - 첫 송출 이후 대량의 웹소켓 데이터를 그대로 송출하지 않고 중요 필드(가격, 거래량 등)의 변화 여부를 감지해 업데이트 필요한 데이터만 재송출
```ts
import type { Comparison } from '@/types';

function hasChanged(previous: Comparison[string], current: Comparison[string]): boolean {
  return (
    previous.basePrice !== current.basePrice ||
    previous.comparePrice !== current.comparePrice ||
    previous.changeRate !== current.changeRate ||
    previous.tradeVolume !== current.tradeVolume ||
    previous.premium !== current.premium
  );
}

export function getChangedTickers(previous: Comparison, current: Comparison): Comparison {
  const changed: Comparison = {};

  for (const [currency, currentData] of Object.entries(current)) {
    const previousData = previous[currency];

    // 값이 변경 -> changed에 추가
    if (!previousData || hasChanged(previousData, currentData)) {
      changed[currency] = currentData;
    }
  }

  return changed;
}
```

## 실시간 채팅 시스템

### 1. Socket.IO 기반 실시간 익명 채팅 구현
  - Room 기반 채팅방 제공
  - 사용자 채팅 도배 방지를 위해 Rate Limit 적용

## Table UI

### 1. TanStack-table 도입에 대한 고민
   - TanStack-table의 장점은 Headless UI와의 완벽한 호환, 정렬 기능, 가상테이블 등 많은 기능을 제공하지만<br/>
   TanStack-table이 제공하는 캡슐화된 기능들은 오히려 데이터가 고빈도로 바뀌는 환경에서 제가 할수있는 부분까지도 제어권을 뺐긴다고 생각했습니다.<br/>
   예를 들어 `<tbody>`안을 세밀하게 메모이제이션을 할 수 없었던 점과 이중 `map()`구조로 렌더링이 된다는 점이 가독성 및 유지보수성을 해친다고 생각했습니다.<br/>
   그래서 TanStack-table을 사용하면서 느꼈던 장점 부분만 착안해서 직접 테이블을 구현했습니다.

### 2. 테이블 구조

```ts
// 테이블 column 스키마 
export const TABLE_COLUMNS: ColumnDef[] = [
  { id: "watchlist", label: "", sortable: false },
  { id: "ccyImage", label: "", sortable: false },
  { id: "coin", label: "Coin", align: "left", sortable: true },
  { id: "price1", label: "Price1", align: "right", sortable: true },
  { id: "price2", label: "Price2", align: "right", sortable: true },
  { id: "change", label: "Change", align: "right", sortable: true },
  { id: "volume", label: "Volume", align: "right", sortable: true },
  { id: "premium", label: "Premium", align: "right", sortable: true },
```
테이블 header에 해당하는 컬럼값들은 미리 정의를 하는것은 TanStack-table과 동일하게 구현

```tsx
// TableView.tsx
<Table className="table-fixed">
  <CcyTableHeader
    handleHeaderClick={handleHeaderClick}
    sortConfig={sortConfig}
  />
<TableBody>
  {startPadding > 0 && (
    <tr style={{ height: `${startPadding}px` }} />
  )}

  {visibleData.map((t, index) => (
    <TickerRow
      key={t.symbol}
      ticker={t}
      index={startIndex + index}
    />
  ))}

  {endPadding > 0 && (
    <tr style={{ height: `${endPadding}px` }} />
  )}
</TableBody>
```
TanStack-table은 이중으로 `map()`을 써야하지만 단 하나의 map으로 직접 `TickerRow`를 컴포넌트로 구현해서 반복작업을 처리<br/>
→ 단 하나의 `map()`으로 되어 있기에 더욱 가독성있는 코드로 작성했습니다.

이제 세부적인 기능들(hooks, memoization 등)은 테이블 요소들은 `TickerRow`에서 직접 설정할 수 있게 됩니다.<br/>
필요하다면 `TickerRow`안에서 다루는 `<td>`요소들을 세부 컴포넌트로 또 다시 나눠서 다룰 수 있습니다.<br/>
이 방법이 기존 Tanstack-table을 썼을 때보다 제게는 코드흐름이 더 명료했습니다.

---

### 3. 테이블 가상화
  - 도입 배경: 기본적으로 모든 거래소의 최소 100개 이상의 데이터를 받아오고 업데이트 해주는 작업이 필요합니다. 이 과정에서 브라우저의 메인쓰레드를 너무 오래 붙잡고 있어 성능 문제로 이어집니다.
<img width="745" height="520" alt="스크린샷 2026-01-22 오전 12 31 17" src="https://github.com/user-attachments/assets/44dce6d0-b231-463b-98c9-56064d2ad4d9" />

  - 구현 및 해결: 사용자의 뷰포트 위치를 추적해 화면에 보이는 범위(start ~ end)에만 UI들 표시되게 바꾸고 그 뷰포트 밖에 있는 컴포넌트들은 dom에서 정리해 메모리를 효율적으로 관리하도록 했습니다.
 <img width="839" height="319" alt="스크린샷 2026-01-22 오전 1 47 20" src="https://github.com/user-attachments/assets/7febc6b2-97e7-415c-89dd-e5a38c5b0b90" />
    <br/>
  - 기존 Long Task 문제 해결

### 4. 메모리 누수 문제 해결

## 검색 및 필터링

- 개별 코인 검색, 정렬 기능 (가격, 변동률, 거래량), 즐겨찾기

