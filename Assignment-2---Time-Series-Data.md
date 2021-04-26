OM
# a) ICP Tasks: 
## • For this ICP we used text data to train the model for text generation, however RNN (including LSTM) are well known for time series data.
## • Find a time-series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and  make predictions (for example predicting the stocks for that company). 
## • This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters).     

## Description: What you learnt from this ICP:
### I learnt about the RNN and LSTM models, how to use the TensorFlow and Keras libraries library for executing the respective model. RNN is recurrent in nature as it performs the same function for every input of data while the output of the current input depends on the past computation. After producing the output, it is copied and sent back into the recurrent network. For making a decision, it considers the current input and the output that it has learned from the previous input. In this assignment, we have used the time series forecasting model to predict future values based on previously observed values. The example used for time series data is Stock prices over time.

### Question: Find time-series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and make predictions (for example predicting the stocks for that company). 

Screenshots of code and Data Analysis Tasks:

1) Import Libraries

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/1.%20import%20libraries.JPG?raw=true)

2) Download the data and load it

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/2.%20download%20the%20%20data%20and%20load%20it.JPG?raw=true)

3) Split the data into the training and testing part

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/3.%20Split%20the%20data%20into%20training%20and%20testing%20part.JPG?raw=true)

4) Normalize the data before fitting the model

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/4.%20Normalize%20the%20data%20before%20model%20fitting.JPG?raw=true)

5) Build a sequential model

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/5.%20Build%20a%20sequential%20model.JPG?raw=true)

6) The training of the model and the screenshot of the epochs

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/6.%20View%20after%20fitting%20is%20finished.JPG?raw=true)

7) Prepare the testing data and reshape them to use the data for model prediction

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/7.%20Prepariing%20the%20data%20to%20reshape%20them.JPG?raw=true)

8) Prediction using the test data

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/8.%20Predictions%20using%20test%20data.JPG?raw=true)

9) Accuracy of the model

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/9.%20Accuracy%20of%20the%20results.JPG?raw=true)

Description of Data Analysis Task:

1) Time-series data is a sequence of observations taken sequentially in time. Here we used the stock price data to perform the analysis and build LSTM model. WE import the libraries required to build the model and fit the model.
2) The data for the stock price is downloaded from the yahoo finance website in a CSV format. After downloading the dataset, it is loaded in google colab. The data is from 2015 till 2020
3) 









