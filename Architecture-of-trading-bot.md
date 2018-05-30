* If arbitrage was not fully successful and sum of disbalance greater than some EPS, we have to rebalance our currency amounts by buying lack currency for best available price (maybe on several exchanges, using market orders). 

* Field "wait" in configuration file for order cancelling if not executed. To cancel order immediately set 0.

* Check if orders are correct after finishing matching. If order is not correct, ignore it.

* How to re-count amount and profit depending on non-correct orders?

* What to write into database - all the pairs, pair with maximal profit?

* Fees and available balance ?!

Structure of *main.py*:
1) Start
1.1) open bot_config.json
1.2) get numer of top orders to be considered
1.3) get list of pairs to be monitored
1.4) open orders_config.json
1.5) get exchanges' API credentials
1.6) get minimum volumes for each exchange
2) while loop
2.1) get current balances
2.2) form GET requests, send them and fetch results
2.3) form *huge* order book with fees
2.4) form our_orders for each pair
2.5) choose *best* pair
2.6) pass our_orders to trading module

