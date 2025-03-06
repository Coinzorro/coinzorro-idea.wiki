# 급등 조건 분석: checkPrePumpCondition 함수 상세 설명
## 1. 거래량 급증 체크 (detectVolumeSurge)

### 거래량 급증 체크
```
const volumeSurge = detectVolumeSurge(market);
if (!volumeSurge) return false;
```

### 작동 방식
volumeHistoryData에서 해당 코인의 거래량 기록 확인
거래량 기록이 5개 미만이면 데이터 부족으로 판단하여 false 반환
최근 5개 거래량의 평균 계산
현재 거래량(최신 데이터)이 평균의 200% 이상이고, 직전 거래량보다 큰지 확인

### 중요성
급등 신호 포착: 거래량은 가격 움직임의 강도를 나타내는 핵심 지표
추세 확인: 평균보다 200% 이상 높으면서 증가 추세를 보이는지 확인
허위 신호 필터링: 최소 5개의 거래량 기록을 요구하여 신뢰성 확보
급등 예측 요소: 가격 급등 전에는 종종 거래량이 먼저 급증하는 패턴 발생

## 2. 전일 대비 가격 변동률
### 전일 대비 가격 변동률 체크
```
const prevClosingPrice = parseFloat(data.prev_closing_price);
const currentPrice = parseFloat(data.trade_price);
const priceChangePercent = ((currentPrice - prevClosingPrice) / prevClosingPrice) * 100;
if (priceChangePercent > 5) return false;
```

### 작동 방식
-- 업비트에서 받은 데이터에서 전일 종가(prev_closing_price)와 현재가(trade_price) 추출
-- 두 가격 간의 백분율 변화 계산
-- 변화율이 5%를 초과하면 false 반환

### 중요성
-- 이미 급등한 코인 제외: 이미 상당한 상승(5% 이상)을 경험한 코인은 제외
-- 진입 타이밍 최적화: 급등 초기 단계의 코인을 찾기 위함
-- 조정 위험 회피: 상당한 가격 상승 후에는 조정 위험이 크기 때문에 제외


## 3. 연속적인 매수 체결 패턴 분석
### 작동 방식
- 데이터 준비:
  - recentTrades.get(market)으로 최근 거래 내역 확인
  - 거래 내역이 20개 미만이면 false 반환
- 최근 20개 거래만 추출
- 변수 초기화:
  - consecutiveBuyCount: 전체 매수 체결 수
  - totalBuyVolume: 전체 매수 거래량
  - maxConsecutiveBuys: 최대 연속 매수 체결 수
  - currentConsecutiveBuys: 현재 연속 매수 체결 수

### 거래 분석:
- 매수 체결(BID)인 경우 카운터 증가 및 거래량 합산
- 매도 체결인 경우 최대 연속 매수 체결 수 업데이트 및 현재 카운터 초기화
- 마지막 거래가 매수인 경우를 위해 한 번 더 최대값 업데이트
- 핵심 조건 검사:
- 조건 1: 최근 20개 체결 중 최소 12개(60%)가 매수여야 함
- 조건 2: 최소 7개 이상의 연속 매수 체결이 있어야 함

### 중요성
- 매수세 강도 측정: 전체 거래 중 매수 비율이 60% 이상이면 강한 매수세 형성
- 연속적인 매수 패턴 확인: 7개 이상의 연속 매수는 지속적이고 강한 매수세 의미
- 급등 예측의 핵심 지표: 많은 매수 체결과 연속적인 매수 패턴은 가격 급등 신호


## 4. 체결강도 급증
```
const tradeStrength = getTradeStrength(market);
// [핵심] 체결강도 급증
if (tradeStrength < 120) return false;
```

### 작동 방식
getTradeStrength(market) 함수로 체결강도 계산
체결강도가 120 미만이면 false 반환

### 체결강도 계산
```
수식: 체결강도 = (매수 거래량 / 매도 거래량) 100
예시:
매수량 120, 매도량 100 → 체결강도 = 120
매수량 = 매도량 → 체결강도 = 100
매수량 < 매도량 → 체결강도 < 100
```

### 중요성
-- 매수세 우위 확인: 체결강도 120은 매수량이 매도량보다 20% 많음을 의미
-- 가격 상승 압력 측정: 매수세가 매도세보다 강하면 가격 상승 압력 발생
-- 시장 심리 반영: 높은 체결강도는 시장 참여자들의 긍정적 전망 시사
-- 급등 예측 지표: 체결강도가 높은 상태에서는 가격 급등 가능성 증가

## 5. 호가창 분석
```
// 호가창 분석
const orderBookAnalysis = analyzeOrderBookRealtime(market);
if (!orderBookAnalysis) return false;
if (orderBookAnalysis.bidAskRatio < 1.5) return false;
```

### 작동 방식
- 데이터 준비
  - orderbookData.get(market)으로 호가창 데이터 확인
  - 데이터가 없으면 null 반환

### 변수 초기화:
- totalBidVolume: 총 매수 주문량
- totalAskVolume: 총 매도 주문량
- bidStrength: 가중치 적용된 매수 강도
- askStrength: 가중치 적용된 매도 강도

### 3. 상위 5호가 분석:
- 각 호가에 가중치 적용 (현재가에 가까울수록 높은 가중치)
- 첫 번째 호가: 1.0
- 두 번째 호가: 0.85
- 세 번째 호가: 0.7
- 네 번째 호가: 0.55
- 다섯 번째 호가: 0.4
- 각 호가의 매수/매도 주문량 합산 및 가중 강도 계산

### 결과 반환:
- bidAskRatio: 총 매수 주문량 / 총 매도 주문량
- strengthRatio: 가중 매수 강도 / 가중 매도 강도
- totalBidVolume: 총 매수 주문량
- totalAskVolume: 총 매도 주문량

### 중요성
매수 압력 측정: 매수 주문량이 매도 주문량보다 1.5배 이상 많으면 강한 매수 압력 존재
시장 심리 반영: 매수 주문이 많다는 것은 시장 참여자들의 긍정적 전망 의미
가격 지지력 확인: 매수 주문이 많으면 하락 시 지지력이 강해 하락 폭 제한
급등 가능성 예측: 매수세가 매도세보다 현저히 강할 때 작은 매수만으로도 가격 급등 가능


## 6. 매도벽 체크
```
// 매도벽 체크
const sellWall = checkSellWall(market);
if (sellWall.hasSellWall) return false;
```

### 작동 방식
- 데이터 준비:
  - orderbookData.get(market)으로 호가창 데이터 확인
  - 데이터가 없으면 안전하게 { hasSellWall: true } 반환

### 변수 초기화:
- totalAskSize: 상위 5개 호가의 총 매도 주문량
- maxAskSize: 상위 5개 호가 중 가장 큰 매도 주문량

### 상위 5호가 분석:
- 각 호가의 매도 주문량 합산 및 최대값 업데이트

### 매도벽 판단:
- 매도벽 기준값 = 총 매도 주문량의 40%
- 가장 큰 매도 주문량이 기준값보다 크면 매도벽 존재로 판단

```
수식: 단일 호가의 매도 주문량 > 총 매도 주문량의 40%
중요성
가격 상승 장벽 식별: 매도벽은 가격 상승을 방해하는 장벽 역할
급등 가능성 평가: 매도벽이 없는 코인은 가격이 더 쉽게 상승 가능
시장 조작 가능성 고려: 의도적인 매도벽 형성은 시장 조작 시도일 수 있음
매수 진입 타이밍 판단: 매도벽이 없는 상태는 매수 진입에 유리한 조건
```

## 7. 거래대금 급증 체크
```
// 거래대금 급증 체크
const tradeAmount = tradeAmounts[market];
if (!tradeAmount) return false;
```

### [핵심] 거래대금 급증 (15분 -> 5분으로 변경)
```
const currentAmount = calculateRecentTradeAmount(market, 5);
const prevAmount = calculatePreviousTradeAmount(market, 5);
if (currentAmount < prevAmount * 2) return false;
```

### 작동 방식
- 기본 데이터 확인:
  - tradeAmounts[market]으로 거래대금 정보 확인
  - 정보가 없으면 false 반환

### 거래대금 급증 확인:
- 현재 5분간의 거래대금(currentAmount) 계산
- 이전 5분간의 거래대금(prevAmount) 계산
- 현재 거래대금이 이전 거래대금의 2배 미만이면 false 반환

### tradeAmounts 구조
```
tradeAmounts[market] = {
    timeSlot: timeSlot,  // 15분 단위로 버킷팅된 시간
    buyAmount: 0,        // 매수 거래대금 합계
    sellAmount: 0,       // 매도 거래대금 합계
    trades: 0            // 총 거래 수
};
```

### 중요성
- 데이터 기반 분석의 기본 요소: 거래대금 정보는 시장 활동 분석의 기본 데이터
- 거래 활성화 여부 확인: 거래대금 정보 존재는 활발한 거래 의미
- 급격한 관심 증가 감지: 거래대금이 2배 이상 증가는 코인에 대한 관심 급증 의미
- 급등 가능성 예측: 거래대금 급증은 가격 급등의 전조 현상일 수 있음
- 거래량 급증: 평균 대비 200% 이상 & 증가 추세
- 가격 변동 제한: 전일 대비 5% 이하 상승 (이미 급등한 코인 제외)
- 매수 체결 패턴: 최근 20개 중 12개 이상 매수 & 7개 이상 연속 매수
- 체결강도: 120 이상 (매수량이 매도량보다 20% 이상 많음)
- 호가창 분석: 매수 주문이 매도 주문의 1.5배 이상
- 매도벽 부재: 단일 호가에 전체 매도량의 40% 이상이 집중되지 않음
= 거래대금 급증: 최근 5분 거래대금이 이전 5분의 2배 이상

#### 위 조건들이 모두 충족될 때, 해당 코인은 가격 급등 가능성이 높다고 판단. 
#### 각 조건은 시장의 다양한 측면(거래량, 가격, 체결 패턴, 호가창 등)을 분석하여 종합적인 판단