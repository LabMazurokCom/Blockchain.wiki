### Introduction ###

Our logger currently lives in Firebase.

The latest entry can be fetched with the following GET request:
https://arbitrage-logger.firebaseio.com/log_btc_usd.json?orderBy=%22$key%22&limitToLast=1

Add
https://arbitrage-logger.firebaseio.com/log_btc_usd.json?orderBy=%22$key%22&limitToLast=1&print=pretty


### Example ### 