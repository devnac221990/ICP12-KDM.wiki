
# a) ICP Tasks: 
## • For this ICP we used text data to train the model for text generation, however RNN (including LSTM) are well known for time series data.
## • Find a time-series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and  make predictions (for example predicting the stocks for that company). 
## • This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters).     

## Description: What you learnt from this ICP:
### I learnt about the RNN and LSTM models, how to use the TensorFlow and Keras libraries library for executing the respective model. RNN is recurrent in nature as it performs the same function for every input of data while the output of the current input depends on the past computation. After producing the output, it is copied and sent back into the recurrent network. For making a decision, it considers the current input and the output that it has learned from the previous input. In this assignment, we have used the time series forecasting model to predict future values based on previously observed values. The example used for time series data is Stock prices over time.

### Question 1a: Find time-series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and make predictions (for example predicting the stocks for that company). 

## For the time series data analysis task we are using stock price data.

## Question 1b: Screenshots of code and Data Analysis Tasks:

### 1) Import Libraries

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/1.%20import%20libraries.JPG?raw=true)

### 2) Download the data and load it

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/2.%20download%20the%20%20data%20and%20load%20it.JPG?raw=true)

### 3) Split the data into the training and testing part

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/3.%20Split%20the%20data%20into%20training%20and%20testing%20part.JPG?raw=true)

### 4) Normalize the data before fitting the model

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/4.%20Normalize%20the%20data%20before%20model%20fitting.JPG?raw=true)

### 5) Build a sequential model

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/5.%20Build%20a%20sequential%20model.JPG?raw=true)

### 6) The training of the model and the screenshot of the epochs

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/6.%20View%20after%20fitting%20is%20finished.JPG?raw=true)

### 7) Prepare the testing data and reshape them to use the data for model prediction

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/7.%20Prepariing%20the%20data%20to%20reshape%20them.JPG?raw=true)

### 8) Prediction using the test data

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/8.%20Predictions%20using%20test%20data.JPG?raw=true)

### 9) Accuracy of the model

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/9.%20Accuracy%20of%20the%20results.JPG?raw=true)

## Description of Data Analysis Task:

### 1) Time-series data is a sequence of observations taken sequentially in time. Here we used the stock price data to perform the analysis and build LSTM model. WE import the libraries required to build the model and fit the model.
### 2) The data for the stock price is downloaded from the yahoo finance website in a CSV format. After downloading the dataset, it is loaded in google colab. The data is from 2015 till 2020
### 3) The next step is to split the data into training and testing sets to avoid overfitting and be able to investigate the generalization ability of our model. The target value to be predicted will be the close stock price value.
### 4) We have normalized the data before fitting the model. This will boost the model performance. The Min-Max scaler is used here:
### 5) Then the data is reshaped into the following format (#values, #time-steps, #1-dimensional output).
### 6) To build the LSTM sequential model with 50 Neurons and 4 hidden layers. 1 output neuron is assigned for predicting the normalized stock price. The MSE loss function and the Adam stochastic gradient descent optimizer.
### 7) After fitting the model and training it for 25 epochs we will use it for prediction.
### 8) The test data is prepared and reshaped.
### 9) Now we make predictions using the test data.
### 10) The results are visualized showing the plots for the real stock price and predicted stock price. From the plots it can be observed there is a huge drop in the stock price in March 2020 due to covid-19 lockdown.


## Question 1c: This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters). 

## The results are visualized showing the plots for the real stock price and predicted stock price. From the plots it can be observed there is a huge drop in the stock price in March 2020 due to covid-19 lockdown.  Visualization of the Accuracy of the model.

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%202a/9.%20Accuracy%20of%20the%20results.JPG?raw=true)

## Conclusion: The model performance is really good and it is able to accurately follow most of the highs and lows in the recent timeline, except for some values which were predicted to be lower as compared to the real price.   









