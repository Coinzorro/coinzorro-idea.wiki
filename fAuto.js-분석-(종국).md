
- 변수명
  - data (socket response)
  - market (data.code)
    - coinData (data.type = ticker)
    - recentTrades (data.type = trade)
    - orderbookData (data.type = orderbook)
- ticker logic
  - trade_price의 가격이 이전데이터와 변경된 경우에만 update합니다.
  - priceHistoryData 변수에 변경된 가격을 추가합니다.
    - 데이터는 100개까지만 유지합니다.
  - checkTrading 드디어 등장하는 그 이름 (실시간 매매 체크)
  