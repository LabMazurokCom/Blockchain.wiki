### Intro
Documentation: https://www.bitstamp.net/api/

Limits: 600 requests per 10 minutes.

Timestamps: ms (milliseconds).


### Order book
https://www.bitstamp.net/api/v2/ticker/btcusd

Response: JSON

```javascript
{
    'high': '8069.34',
    'last': '7675.00',
    'timestamp': '1523543610',
    'bid': '7675.00',
    'vwap': '7369.00',
    'volume': '15671.15645338',
    'low': '6758.45',
    'ask': '7675.01',
    'open': '6940.94'
}
```

last	Last BTC price.

high	Last 24 hours price high.

low	Last 24 hours price low.

vwap	Last 24 hours volume weighted average price.

volume	Last 24 hours volume.

bid	Highest buy order.

ask	Lowest sell order.

timestamp	Unix timestamp date and time.

open	First price of the day.


### Tickers
https://api.binance.com/api/v3/ticker/bookTicker?symbol=BTCUSDT

Response: JSON

```javascript
```