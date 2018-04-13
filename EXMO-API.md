### Intro
Website: https://exmo.com/

Documentation: https://exmo.com/en/api

Limits: UNKNOWN.


### Order book

https://api.exmo.com/v1/order_book/?pair=BTC_USD&limit=50

**N.B.** They also have BTC_USDT pair.

Response: JSON

```javascript
{
    "BTC_USD": {
        "ask_quantity": "3",
        "ask_amount": "500",
        "ask_top": "100",
        "bid_quantity": "1",
        "bid_amount": "99",
        "bid_top": "99",
        "ask": [
            ['8197.99764077', '0.02328718', '190.9082467'],
            ['8198', '0.00002172', '0.17806056'],
            ...
        ]
        "bid": [
            ['8161.26830272', '0.00100225', '8.17963115'],
            ['8161.26818147', '0.00746168', '60.89677156'],
            ...
        ]
    }
}
```

Field | Meaning
--- | ---
	
ask_quantity | the sum of all quantity values in sell orders
ask_amount | the sum of all total sum values in sell orders
ask_top | minimum sell price
bid_quantity | the sum of all quantity values in buy orders
bid_amount | the sum of all total sum values in buy orders
bid_top | maximum buy price
bid | the list of buy orders where every field is: price, quantity and amount
ask | the list of sell orders where every field is: price, quantity and amount


### Ticker

Response: JSON

```javascript
```