# Regressive Encoder-Decoder LSTM
The autoregressive model presented below makes predictions regarding the 7-day exchange rate based on a 14-day history for 16 currencies: ['AUD', 'CAD', 'CHF', 'CZK', 'DKK', 'EGP', 'EUR', 'GBP', 'HUF', 'JPY', 'MDL', 'NOK', 'PLN', 'SEK', 'TRY', 'USD']

The database was taken from https://www.bnro.ro/Raport-statistic-606.aspx (04.07.2005 – 25.03.2025) and is adapted for the model, being a multivariate time series 4981 x 16.

The architecture of this model is an autoencoder in which there are five layers of Long Short-Term Memory recurrent neural networks in the encoder block, which compresses and delivers the information to the decoder, also consisting of five layers of Long Short-Term Memory recurrent neural networks.  

The model's operating concept is based on a recursive strategy, so the data set was created with a time step equal to the number of prediction days, i.e., 7.


## Time series dataset (TSDB)

## Multivariate Time Series (MTS)

## Recursive strategy
<img width="627" height="203" alt="grafic_dataset" src="https://github.com/user-attachments/assets/080f0909-a584-46e8-9745-1f18a390908c" />

## Time series cross-validation (TSCV)
<img width="604" height="299" alt="grafic_tscv" src="https://github.com/user-attachments/assets/6128e2a7-665e-4b46-b2ec-c905701b216d" />

## Regressive Encoder-Decoder Model
<img width="566" height="416" alt="grafic_autoencoder" src="https://github.com/user-attachments/assets/fcfeadd0-7d10-45f0-85c0-83be3e98d6bd" />

## Loss

<img width="1000" height="600" alt="loss_fold_1" src="https://github.com/user-attachments/assets/c938355f-a055-4325-92d4-7dd75bf51590" />
<img width="1000" height="600" alt="loss_fold_2" src="https://github.com/user-attachments/assets/9a7e06d0-1719-4a15-8083-46e15b36ebcb" />
<img width="1000" height="600" alt="loss_fold_3" src="https://github.com/user-attachments/assets/722ef6e8-a129-4227-b8e6-a5e755a37c24" />
<img width="1000" height="600" alt="loss_fold_4" src="https://github.com/user-attachments/assets/2242d84d-90c6-4773-be4d-0d07215b1801" />
<img width="1000" height="600" alt="loss_fold_5" src="https://github.com/user-attachments/assets/07b12042-8ba7-4851-8356-9fe9a48bdb8c" />
<img width="1000" height="600" alt="loss_fold_6" src="https://github.com/user-attachments/assets/f0c6c0b5-0e6c-4039-88ae-f5d088e7e5ce" />
<img width="1000" height="600" alt="loss_fold_7" src="https://github.com/user-attachments/assets/7f119fd5-29c1-4d9b-9258-4151e305c2a8" />
<img width="1000" height="600" alt="loss_fold_8" src="https://github.com/user-attachments/assets/b9d3a8d0-0754-4a15-9811-1c9f128585b4" />
<img width="1000" height="600" alt="loss_fold_9" src="https://github.com/user-attachments/assets/7de764ee-8793-4318-b7c2-9960caa52427" />
<img width="1000" height="600" alt="loss_fold_10" src="https://github.com/user-attachments/assets/728ecf74-5525-4db7-89c4-6821d6ec4175" />



## Model Performance
<img width="1000" height="600" alt="model_performance" src="https://github.com/user-attachments/assets/aa5a2376-aeab-404d-be8b-ed9161db356b" />

## Forecast
<img width="1500" height="600" alt="forecast_AUD" src="https://github.com/user-attachments/assets/1d99020b-6f51-4e4a-b780-50990a223b39" />
<img width="1500" height="600" alt="forecast_CAD" src="https://github.com/user-attachments/assets/66e5665a-82dd-470b-b8ba-32cfd545a0f8" />
<img width="1500" height="600" alt="forecast_CHF" src="https://github.com/user-attachments/assets/18325af0-c334-483c-8de3-8bc66ec0f43e" />
<img width="1500" height="600" alt="forecast_CZK" src="https://github.com/user-attachments/assets/33fe1815-dff0-4d16-8278-5b93440855bc" />
<img width="1500" height="600" alt="forecast_DKK" src="https://github.com/user-attachments/assets/aa9f49f6-a0fe-4bb9-b1fa-c5ecb85d97ef" />
<img width="1500" height="600" alt="forecast_EGP" src="https://github.com/user-attachments/assets/b8148238-8d00-4208-9f29-c1fd9ea20e3e" />
<img width="1500" height="600" alt="forecast_EUR" src="https://github.com/user-attachments/assets/a2a0cc7d-dce8-4229-91fc-45b30b5a1d3c" />
<img width="1500" height="600" alt="forecast_GBP" src="https://github.com/user-attachments/assets/783eb517-17c5-4f5a-8831-55f37b5ee86e" />
<img width="1500" height="600" alt="forecast_HUF" src="https://github.com/user-attachments/assets/546ed93e-1cff-47f1-b9b3-74ec6fd28162" />
<img width="1500" height="600" alt="forecast_JPY" src="https://github.com/user-attachments/assets/5057fbf8-b2da-47dd-992d-9ad82db4e7e1" />
<img width="1500" height="600" alt="forecast_MDL" src="https://github.com/user-attachments/assets/2ace9f24-d2a0-455e-ad99-ab443834b643" />
<img width="1500" height="600" alt="forecast_NOK" src="https://github.com/user-attachments/assets/a0f27585-3c17-42b5-aaae-b4cb92b033ea" />
<img width="1500" height="600" alt="forecast_PLN" src="https://github.com/user-attachments/assets/dd8d1dc4-9d89-4294-9d2c-c30e9dea69ff" />
<img width="1500" height="600" alt="forecast_SEK" src="https://github.com/user-attachments/assets/23c4e764-8c59-47de-ba98-9c04bf84d06e" />
<img width="1500" height="600" alt="forecast_TRY" src="https://github.com/user-attachments/assets/a6a625f6-05f7-49a2-be1e-e5568475ff7d" />
<img width="1500" height="600" alt="forecast_USD" src="https://github.com/user-attachments/assets/7fafeb95-7bc6-490f-814a-8330feeabd95" />


## Bibliography
https://medium.com/data-science/ml-time-series-forecasting-the-right-way-cbf3678845ff

https://www.tigerdata.com/learn/recursive-query-in-sql-what-it-is-and-how-to-write-one

https://www.diva-portal.org/smash/get/diva2:1135425/FULLTEXT01.pdf

https://skforecast.org/0.9.1/user_guides/autoregresive-forecaster

https://medium.com/intuition/statistics-multivariate-time-series-analysis-vma-var-varma-3cb1fbac5553

https://www.geeksforgeeks.org/r-language/multivariate-time-series-modelling-in-r/

https://skforecast.org/0.8.0/user_guides/dependent-multi-series-multivariate-forecasting

https://robjhyndman.com/hyndsight/tscv/

https://docs.h2o.ai/driverless-ai/1-11-lts/docs/userguide/time-series.html

https://www.tigerdata.com/blog/time-series-database-an-explainer

https://en.wikipedia.org/wiki/Time_series_database

https://www.kaggle.com/code/iamleonie/intro-to-time-series-forecasting

https://medium.com/@naveennjn1729/a-quick-introduction-to-time-series-forecasting-b1845beae9b4

https://www.mdpi.com/1424-8220/21/7/2430

https://medium.com/@anusaid/understanding-encoder-decoder-and-autoregressive-models-in-ai-8da6ce9d4901

https://www.geeksforgeeks.org/machine-learning/time-series-analysis-and-forecasting/

https://www.springboard.com/blog/data-science/time-series-forecasting/

https://pub.aimind.so/k-fold-cross-validation-with-keras-191816d22c96

https://www.geeksforgeeks.org/machine-learning/time-series-cross-validation/

https://medium.com/@soumyachess1496/cross-validation-in-time-series-566ae4981ce4

https://lindevs.com/calculate-mean-absolute-percentage-error-using-tensorflow-2

https://neuralbrainworks.com/lstm-seq2seq-tutorial-build-encoder-decoder-models/
