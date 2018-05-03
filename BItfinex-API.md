### Intro

Website: https://www.bitfinex.com/

Documentation: https://bitfinex.readme.io/v1/reference

Limits: UNKNOWN

### List of symbols

https://api.bitfinex.com/v1/symbols

### Order book

https://api.bitfinex.com/v1/book/btcusd?limit_bids=10&limit_asks=10&group=1

**N.B.** symbol (btcusd etc.) is required. List of all symbols can be found here: https://api.bitfinex.com/v1/symbols

Ratelimit: 60 req/min

Request keys

Key|Required|Type|Default|Description
---|---|---|---|---
limit_bids|false|[int]|50|Limit the number of bids returned. May be 0 in which case the array of bids is empty
limit_asks|false|[int]|50|Limit the number of asks returned. May be 0 in which case the array of asks is empty
group|false|[0/1]|1|If 1, orders are grouped by price in the orderbook. If 0, orders are not grouped and sorted individually

Response

```javascript
{
  "bids":[{
    "price":"574.61",
    "amount":"0.1439327",
    "timestamp":"1472506127.0"
  }],
  "asks":[{
    "price":"574.62",
    "amount":"19.1334",
    "timestamp":"1472506126.0"
  }]
}
```

### Ticker

https://api.bitfinex.com/v1/pubticker/btcusd

**N.B.** symbol (btcusd etc.) is required. List of all symbols can be found here: https://api.bitfinex.com/v1/symbols

Ratelimit: 30 req/min

Response

```javascript
{
  "mid":"244.755",
  "bid":"244.75",
  "ask":"244.76",
  "last_price":"244.82",
  "low":"244.2",
  "high":"248.19",
  "volume":"7842.11542563",
  "timestamp":"1444253422.348340958"
}
```

Key|Type|Description
---|---|---
mid|[price]|(bid + ask) / 2
bid|[price]|Innermost bid
ask|[price]|Innermost ask
last_price|[price]|The price at which the last order executed
low|[price]|Lowest trade price of the last 24 hours
high|[price]|Highest trade price of the last 24 hours
volume|[price]|Trading volume of the last 24 hours
timestamp|[time]|The timestamp at which this information was valid