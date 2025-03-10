# fAuto.js 로직 분석 
## 간략한 정리 
- 변수명
  - data (socket response)
  - market (data.code)
    - coinData (data.type = ticker)
    - recentTrades (data.type = trade)
    - orderbookData (data.type = orderbook)
- ticker process
  - trade_price의 가격이 이전데이터와 변경된 경우에만 update합니다.
  - priceHistoryData 변수에 변경된 가격을 추가합니다.
    - 데이터는 100개까지만 유지합니다.
  - checkTrading 드디어 등장하는 그 이름 (실시간 매매 체크)
    - checkPrePumpCondition (아랫쪽에 상세하게 다시...)
- orderbook process
  - orderbookData 
- trade process
  - recentTrades 변수에 data를 넣습니다.
  - updateTradeAmounts (체결 데이터 update)
    - volumeHistoryData (거래량 히스토리 데이터)
    - tradeAmounts (체결량으로 보인다. 매수, 매도 거래량과 거래수를 update한다)
    - updateTradeStrength (체결강도)
***
## checkPrePumpCondition 정밀 분석
- 사전 체크
  - 9:00 ~ 9:20 이 기간이 아닐때 추가 체크 
    - analyzeTickInterval
      - 최근 10개만 
      - 30초 이내 체결 간격만 4개 이상 필요
      - 신호의 유의성 판단 (isSignificant)
    - analyzeOrderBookChange
      - 매도호가 소진 속도 계산
      - 매수호가 쌓이는 속도 계산
    - analyzeFiveSecondTrades
      - 5초간 체결량 
      - 최소 2건
      - 매수 체결이 전체 체결의 70% 이상이고, 매수금액이 매도금액의 2배 이상
      - 연속 매수 체결금액이 전체 체결금액의 40% 이상
  - 9:00 ~ 9:20 (출근봇)
    
  