### Objective:
To review forecasting methods for the crypto currency exchange rate.

### What would we like to get?
1) The trend of exchange rate in the nearest time interval or for several intervals (the number is set in advance);
2) The numerical value of the exchange rate.


### Methodology:
1) Technical analysis;
2) Fundamental analysis.

### Literature:
* Article [«Forecasting models for the dynamics of the exchange rate on the basis of fundamental indicators»](https://github.com/LabMazurokCom/Blockchain/blob/master/Forecasting/modeli-prognozirovaniya-dinamiki-valyutnogo-kursa-na-osnove-analiza-fundamentalnyh-pokazateley-ekonomiki.pdf);

* Book [«Computer analysis of the futures market»](https://github.com/LabMazurokCom/Blockchain/blob/master/Forecasting/%D0%A7.%20%D0%9B%D0%B5%D0%B1%D0%BE%20%D0%B8%20%D0%94.%20%D0%9B%D1%83%D0%BA%D0%B0%D1%81%20'%D0%9A%D0%BE%D0%BC%D0%BF%D1%8C%D1%8E%D1%82%D0%B5%D1%80%D0%BD%D1%8B%D0%B8%CC%86%20%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D1%84%D1%8C%D1%8E%D1%87%D0%B5%D1%80%D1%81%D0%BD%D1%8B%D1%85%20%D1%80%D1%8B%D0%BD%D0%BA%D0%BE%D0%B2'.pdf);

* PhD (math) thesis [«Behavioral Models of the Foreign Exchange Market»](https://github.com/LabMazurokCom/Blockchain/blob/master/Forecasting/dis.pdf);

* Сайт [BERG](berg.com.ua).

### Approaches:
1) Multiple Regression (linear, non-linear, piece-wise);
2) Discriminate analysis (standard or generalized);
3) Time series analysis (ARIMA);
4) Neural networks.

### Input Data:
We can use both indices of technical analysis (if necessary, transform them according to a selected approach) and the indicators (time series) that are used in fundamental analysis. So we will synthesize two methods!

  The significant indices and indicators should be d. Also we compared two results.

### Findings:
* We should provide a market strategy and take it into account developing and diagnosing our forecasting models;
* The prediction problem can be transformed to the classification task, but we also can get a numerical forecast of the exchange rate for the nearest time interval;
* We should find and explore appropriate indices and indicators;
* We can merge technical analysis and fundamental analysis into one model.