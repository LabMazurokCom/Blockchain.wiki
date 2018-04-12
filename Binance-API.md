### Intro
Base endpoint: https://api.binance.com

Documentation: https://github.com/binance-exchange/binance-official-api-docs/blob/master/rest-api.md

Limits: 1200 requests per minute.

Timestamps: ms (milliseconds).


### Order book
https://api.binance.com/api/v1/depth?symbol=BTCUSDT&limit=50

Valid limits: 5, 10, 20, 50, 100, 500, 1000

If limit is set to 0 then all orders will be returned.

Response: JSON

<pre>
{
    "lastUpdateId": 1027024,
    "bids": [
        [
            "4.00000000", // PRICE
            "431.00000000", // QTY
            [] // Ignore.
        ]
    ],
    "asks": [
        [
            "4.00000200",
            "12.00000000", []
        ]
    ]
}
</pre>

### Tickers
```javascript
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
{
    "lastUpdateId": 1027024,
    "bids": [
        [
            "4.00000000", // PRICE
            "431.00000000", // QTY
            [] // Ignore.
        ]
    ],
    "asks": [
        [
            "4.00000200",
            "12.00000000", []
        ]
    ]
}
```