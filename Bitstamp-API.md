### Intro
Website: https://www.bitstamp.net/

Documentation: https://www.bitstamp.net/api/

Limits: 600 requests per 10 minutes.

Timestamps: ms (milliseconds).


### Order book
https://www.bitstamp.net/api/v2/order_book/btcusd/

Response: JSON

```javascript
{
    'timestamp': '1523543859',
    'bids': [
        ['7679.39', '1.00000000'],
        ['7678.69', '3.29966991'],
        ...
    ],
    'asks': [
        ['7684.90', '0.94800000'],
        ['7685.00', '1.81480172'],
        ...
    ]
}
```


### Tickers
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

| Field | Meaning |
| ----- | ------- |
|last | Last BTC price |
|high | Last 24 hours price high |
|low | Last 24 hours price low |
|vwap | Last 24 hours volume weighted average price |
|volume | Last 24 hours volume |
|bid | Highest buy order |
|ask | Lowest sell order |
|timestamp | Unix timestamp date and time |
|open | First price of the day |