### Intro
Base endpoint: https://api.binance.com

Documentation: https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md

Limits: 1200 requests per minute.


## Order book
https://api.binance.com/api/v1/depth?symbol=BTCUSDT&limit=50

Valid limits: 5, 10, 20, 50, 100, 500, 1000

If limit is set to 0 then all orders will be returned.


