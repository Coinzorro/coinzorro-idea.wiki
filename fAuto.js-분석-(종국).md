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
- analyzeTickInterval
  