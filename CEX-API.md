### Intro

Website: https://cex.io/

Documentation: https://cex.io/rest-api

Limits: UNKNOWN.


### Order book
https://cex.io/api/order_book/BTC/USD/?depth=50

If limit is omitted then all orders will be returned.

Response: JSON

```javascript
{
  "timestamp": 1513173506,
  "bids": [
      [7572.3, 0.04],
      [7572.0, 2.401],
      ...
  ],
  "asks": [
      [7603.3, 2.08128],
      [7603.4, 0.3],
      ...
  ],
  "pair": "BTC:USD",
  "id": 158217212,
  "sell_total": "1299.73578729",
  "buy_total": "10006393.37"
}
```

| Field | Type | Meaning |
| ----- | ---- | ------- |
| timestamp | number | UNIX timestamp |
| bids | [number] | |	
| asks | [number] | |	
| pair | string | Pair name symbol1:symbol2 |
| id | integer | Incremental version id of order-book snapshot, may be used to check if order-book changed |
| sell_total | string | Total available in symbol1 (e.g. BTC) |
| buy_total | string | Total available in symbol2 (e.g. USD) |


### Ticker
https://cex.io/api/ticker/BTC/USD

Response: JSON

```javascript
{
    'timestamp': '1523544161',
    'low': '6734',
    'high': '7950.8',
    'last': '7621.7',
    'volume': '1669.39889875',
    'volume30d': '36675.76574049',
    'bid': 7617.8,
    'ask': 7620.8
}
```