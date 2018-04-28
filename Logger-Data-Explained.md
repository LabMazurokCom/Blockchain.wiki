### Introduction ###

Our logger gets and saves data about current arbitrage opportunities on several exchanges. It currently lives in Firebase cloud database and the latest entry can be fetched with the following GET request:

https://arbitrage-logger.firebaseio.com/log_btc_usd.json?orderBy=%22$key%22&limitToLast=1

Add &print=pretty at the end to obtain human-readable response:

https://arbitrage-logger.firebaseio.com/log_btc_usd.json?orderBy=%22$key%22&limitToLast=1&print=pretty

### Example ###


### Fields ###
