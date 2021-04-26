## Name: Zeal Patel

## ICP 12: Recurrent Neural Network - LSTM

### Objective : 

> For this ICP we used a text data to train the model for text generation, however RNN (including LSTM) are well known for time series data.

> Find a time series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and  make predictions (for example predicting the stocks for that company).

> This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters). 


### Implementation:

In this ICP I used `yfinance and yahoofinancials` library to download stock data of TSLA (Tesla). Also used other libraries i.e. sklearn, keras (LSTM, sequential etc).  

Download stock data directly in pd data frame is really easy using the yahoo finance library's download function. It takes parameters of the start date, end date, and stock name. Below is shown how to download data and data I used for training.

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/raw_training_data.JPG)

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/tesla_stock.png)



***

After getting raw_input data, preprocess data by removing unwanted columns from raw data. After that normalized data to a scale of 0 to 1. and change data set to a set of 60 points so it predicts the next one based on the last 60 data points. The final shape of our data was (1199,60,1)


![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/preprocessing.JPG)


***


Now that we have data ready to train the model. I configured the LSTM model of 4 layers with 20% dropout after each layer. Then the model is complied using `sgd` optimizer and loss with mean squared error. Training model for 15 epochs with batch_size of 16.


![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/model_configuration_and_hyperparameters.JPG)

We got training loss of approx. 0.5%

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/model_loss.JPG)


***

Once model training is complete, download next year i.e. 2018-2019 TESLA stock data for testing. Also preprocess that data by joining data in 60 size.

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/test_data_fetch_preprocess.JPG)

Below is shown test data shape and its predicting code.

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/test_data_shape_predicting.JPG)

***

Finally, Here is final output comapring predicted stock price close and actual stock input. Here we can see prediction don't have sudden peak and lows but real data have. Also prediction data tents to follow to actual data in smooth curve is 1 or 2 day of lag in prediction.


![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/test_data_output.png)


## Video link 
[https://youtu.be/CYo5HySk4Vo](https://youtu.be/CYo5HySk4Vo)

## Conclusion 
> ### What you have learned from the ICP:
Learned about the behavior of different hyperparameters for the RNN -LSTM model. Also learned how they affect model losses and accuracy.

> ### What challenge you have faced:
Easy to understand with already given code. Tried different machines to get faster model training speeds.


