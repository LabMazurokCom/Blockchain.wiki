Пример вычисления максимального дохода от арбитражной сделки в пакете R.
Учитываются кумулятивные суммы ордеров Bid и Ask, объем доступных средств и комиссия.

[Ссылка](https://github.com/LabMazurokCom/Blockchain/blob/master/Arbitrage/Arbitrage_in_R.zip) на файлы скрипта и "сопутствующие" файлы (данные, результат) в репозитарии.

R-скрипт считывает данные с "control.csv" файла:
* Amount_USD - объем доступных средств в USD;
* Buy_percent, Sell_percent - процент при покупке и продаже BTC;
* k.max - технический параметр, который определяет число точек на графике.

Также R-скрипт считывает order-book с файлов "ask.csv" (цены и объемы в BTC для наших покупок) и "bid.csv" (цены и объемы в BTC для наших продаж).

Результат записывается в файл "maxprofit.csv":
* Amount.USD - оптимальный объем для операции покупка-продажа в USD.
* Profit.USD - величина прибыли в USD.

Для наглядности записываются 4 графика в файлы:
* "Cumulative curves.png" - Кумулятивные объемы Bid и Ask;
* "Price-Amount relation.png" - Средние цены покупки-продажи в зависимости от объема средств;
* "Profit-Amount relation.png" - Величина прибыли в зависимости от объема средств;
* "Profit Percent-Amount relation.png" - Процент прибыли в зависимости от объема средств. 

### Примеры графиков
![Cumulative curves](https://a.radikal.ru/a37/1804/e2/df5a36b0591e.png)
![Price-Amount](https://a.radikal.ru/a37/1804/94/ad936cc8d298.png)
![Profit-Amount](https://d.radikal.ru/d35/1804/85/685962d70416.png)
![Percent](https://c.radikal.ru/c27/1804/b8/a007fbc841f9.png)

