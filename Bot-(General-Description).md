Bot monitors the arbitrage opportunities for given list of pairs among given exchanges, chooses the best opportunity, generates list of orders which allow to get profit and sends this orders to corresponding exchanges.

**REBALANCING should be added.**

* **bot_config.json** is the main configuration file. It specifies bot parameters:
    * limit (how many top orders to take from each exchange's order books)
    * config_file (technical details of interaction with exchnges' API)
    * exchs_credentials (API keys required to perform trading actions on exchanges)
    * pairs (list of currency pairs to be monitored)
* **main.py** is the main source code file. 
