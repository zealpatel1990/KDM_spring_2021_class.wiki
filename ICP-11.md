## Name: Zeal Patel

## ICP 11: Artificial Neural Network - AutoEncoders

### Objective : 
> Using the source code for CNN and run it on a different data set and report the following:

> a) accuracy of the model.

> b) Describe the Data set.

> c) Hyperparameters that you have used.

> d) Any other observation that you have made


### Implementation:

In this ICP I used `yfinance and yahoofinancials` library to download stock data of TSLA (Tesla). Also used other library i.e. sklearn, keras (LSTM, sequential etc).  

Download stock data directly in pd dataframe is really easy using yahoo finance library's download function. It takes parameters of start date, end date and stock name. Below is shown how to doanload data and data I used for training.

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/raw_training_data.JPG)

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/tesla_stock.png)



***

After getting raw_input data, preprocess data by removing unwanted columns from raw data. After that normalized data to scale of 0 to 1. and change data set to set of 60 points so it predict next one based on last 60 data points. Final shape of our data was (1199,60,1)


![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/preprocessing.png)


***


Now that we have data ready to train model. I configured LSTM model of 4 layer with 20% dropout after each layer. Then model is complied using `sgd` optimizer and loss with mean squared error. Trainned model for 15 epochs with batch_size of 16.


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



![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2012/screenshots/test_data_output.JPG)

## Video link 
![image not found](https://youtu.be/CYo5HySk4Vo)

## Conclusion 
> ### What you have learned from the ICP:
Learned about the behavior of different hyperparameters for the Auto Encoders model. Also learned how they affect model losses and accuracy.

> ### What challenge you have faced:
Easy to understand with already given code. Tried different machines to get faster model training speeds. I used google Colab GPU for faster performances.


