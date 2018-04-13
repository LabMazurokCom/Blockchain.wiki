### [Арбитражный индикатор](https://rate-indicator-with-volume.herokuapp.com/)

имеет следующий вид (12.04.2018):

![Table](https://github.com/LabMazurokCom/Blockchain/blob/master/Arbitrage/Pictures/OnLine_Table_Rates.png)

![Plot](https://github.com/LabMazurokCom/Blockchain/blob/master/Arbitrage/Pictures/OnLine_Profit_Amount.png)

### Percentage change
Вычисляется по формуле (Max_Bid - Min_Ask)/Min_Ask

Отметим, что 12.04.2018 показания этого индекса превышали **5%** на фоне роста курса BTC на 1,000$. Объем торгов также значительно вырос (см. график ниже). Возможность арбитража сохранялась в течении нескольких часов.

![BTC](https://github.com/LabMazurokCom/Blockchain/blob/master/Arbitrage/Pictures/BTC.JPG)
![5%](https://github.com/LabMazurokCom/Blockchain/blob/master/Arbitrage/Pictures/Screenshot_2018-04-12.png)

Можно выдвинуть гипотезу, что такие существенные "неэффективности" возникают в период нестабильности, когда ценоформирование на одной из бирж отстает от другой.

### Profit:

Максимальная величина потенциального дохода от арбитражной сделки (без учета комиссии).

### Volume:

Объем средств необходимый для сделки с получением потенциального дохода.

### Number of trades:

Максимальное количество ордеров ask и bid, которые формируют необходимый объем средств. 

### Для сравнения приведем графики соотношения "доход-инвестиции" с комиссией и без.

![without](https://github.com/LabMazurokCom/Blockchain/blob/master/Arbitrage/Pictures/Profit-Amount%20relation.png)
![with](https://github.com/LabMazurokCom/Blockchain/blob/master/Arbitrage/Pictures/Profit-Amount%20relation_002.png)

![Yield](https://github.com/LabMazurokCom/Blockchain/blob/master/Arbitrage/Pictures/Yield.gif)