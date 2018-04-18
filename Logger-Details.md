1) Bitstamp doesn't allow to get top orders. It always returns the whole order book with approximately 21000 orders in total.
2) GDAX allow to get either one best order (aggregated), or top 50 best orders (aggregated) or all orders
3) All current exchanges except EXMO and KuCoin have the same JSON path to obtain bids and asks: response.json() --> "bids"/"asks"

Current implementation bounds the limit to be not greater than 50.
Serious refactoring might be required if the whole order books should be received.