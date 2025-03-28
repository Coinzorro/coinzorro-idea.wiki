이슈 3/28 7:44분경 에러 발생

`    error: {}`
`[2025-03-28 08:01:55.191 +0900] ERROR (1477): Error updating markets:`
`[2025-03-28 08:04:44.669 +0900] INFO (1477): fetchTopMarkets`
    `count: 30`
`[2025-03-28 08:04:55.189 +0900] ERROR (1477): Error fetching top 30 markets:`
    `error: {}`
`[2025-03-28 08:04:55.189 +0900] ERROR (1477): Error updating markets:`
`[2025-03-28 08:07:44.670 +0900] INFO (1477): fetchTopMarkets`

`Ticker 조회 중 오류 발생: TypeError: fetch failed`
    `at getTickers (src/server/upbitApiFetcher.ts:52:21)`
    `at fetchTopMarkets (src/server/wsServer.ts:52:20)`
    `at Timeout._onTimeout (src/server/wsServer.ts:94:28)`
  `50 |`
  `51 |     const url = `${UPBIT_API_BASE_URL}/ticker?${params.toString()}`;`
`> 52 |     const response = await fetch(url, {`
     `|                     ^`
  `53 |       method: "GET",`
  `54 |       headers: defaultHeaders,`
  `55 |     }); {`
  `[cause]: [Error [ConnectTimeoutError]: Connect Timeout Error (attempted address: api.upbit.com:443, timeout: 10000ms)] {`
    `code: 'UND_ERR_CONNECT_TIMEOUT'`
  `}`
`}`
