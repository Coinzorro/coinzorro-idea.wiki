# 분석기

## 질문
- 어떤 데이터를 DB에 저장해야 할까? (thread가 중지한 상태에서 중지한 동안 손실된 데이터를 복원할수 있는가?)
  - 코인별 5분 거래량(?)
- thread를 중지하지 않고 운용할수 있을까? 
  - thread를 중지하더라도 데이터의 수집에 대한 영향없이 운용할수 있을까? 
  - thread를 중지하지 않고 코인을 추가하거나 삭제할수 있을까?
- 코인을 현재는 거래량으로 30개를 매일 업데이트 하고 있지만 그냥 30개를 픽스하는게 어떨까?
  - 만약에 코인 리스트가 변경된다면 제외될 코인에 대해서는 어떻게 데이터를 수집할수 있을까?  (코인 추가는 상관없음)
- thread에 대한 상태 모니터링을 할수 있을까?
- thread에 대한 로그를 수집할수 있을까?
- 전체 코인정보를 취합하는 master thread가 필요함. 

## 흐름 요약 
- coinzorro-gatherer로 부터 websocket으로 데이터를 전달 받음. 
- 코인별로 멀티스레드로 운용됨. 
- 웹소켓으로 받은 tiker, trade, orderbook 데이터는 update_data를 통해서 하위 멀티스레드로 데이터를 내려줍니다. 
- Thread Safe한 방식으로 구현. 
 
## main.py
- websocket을 통하여 coinzorro-gatherer로부터 데이터를 수신받는다. 
- multi thread를 생성하고 실행하고 각 스레드의 queue를 통해서 데이터를 전달한다. 

## coin-thread.py
- price, trade_volume의 데이터를 어느 주기로 삭제할수 있는가? 시간대별로 해야 하는지?

## 매수 취소 로그 
tests/test_upbit_api_order_state_cancel.py order_response: {'uuid': '958460a6-09a3-4023-856c-0d6649a96013', 'side': 'bid', 'ord_type': 'limit', 'price': 1477.5, 'state': 'wait', 'market': 'KRW-USDT', 'created_at': '2025-03-28T14:49:02+09:00', 'volume': 4.0, 'remaining_volume': 4.0, 'reserved_fee': 2.955, 'remaining_fee': 2.955, 'paid_fee': 0.0, 'locked': 5912.955, 'executed_volume': 0.0, 'trades_count': 0}
get_order_response: {'uuid': '958460a6-09a3-4023-856c-0d6649a96013', 'side': 'bid', 'ord_type': 'limit', 'price': 1477.5, 'state': 'wait', 'market': 'KRW-USDT', 'created_at': '2025-03-28T14:49:02+09:00', 'volume': 4.0, 'remaining_volume': 4.0, 'reserved_fee': 2.955, 'remaining_fee': 2.955, 'paid_fee': 0.0, 'locked': 5912.955, 'executed_volume': 0.0, 'trades_count': 0, 'trades': []}
cancel_response: {'uuid': '958460a6-09a3-4023-856c-0d6649a96013', 'side': 'bid', 'ord_type': 'limit', 'price': 1477.5, 'state': 'wait', 'market': 'KRW-USDT', 'created_at': '2025-03-28T14:49:02+09:00', 'volume': 4.0, 'remaining_volume': 4.0, 'reserved_fee': 2.955, 'remaining_fee': 2.955, 'paid_fee': 0.0, 'locked': 5912.955, 'executed_volume': 0.0, 'trades_count': 0}
get_cancel_response: {'uuid': '958460a6-09a3-4023-856c-0d6649a96013', 'side': 'bid', 'ord_type': 'limit', 'price': 1477.5, 'state': 'cancel', 'market': 'KRW-USDT', 'created_at': '2025-03-28T14:49:02+09:00', 'volume': 4.0, 'remaining_volume': 4.0, 'reserved_fee': 2.955, 'remaining_fee': 2.955, 'paid_fee': 0.0, 'locked': 5912.955, 'executed_volume': 0.0, 'trades_count': 0, 'trades': []}