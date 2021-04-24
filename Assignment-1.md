## Download the source code from the following link and make sure it runs at your end. 
## https://umkc.box.com/s/423b1ist6f8nrzaerpi9wflrejh8v1ny

## Description:
### I learnt about the RNN and LSTM models, how to use the TensorFlow and Keras libraries library for executing the respective model.  RNN is recurrent in nature as it performs the same function for every input of data while the output of the current input depends on the past computation. After producing the output, it is copied and sent back into the recurrent network. For making a decision, it considers the current input and the output that it has learned from the previous input.

## Question: Download the data and source code from the following link and make sure the source code is running at your end.
## Screenshots of code and Data Analysis Tasks:


### Part 1: In this step, we import the libraries required to execute the RNN and LSTM model, also the tools required for preprocessing the text data.We download and load the data on which the model will be trained. The Github link is used to get the data and load it in the colab.

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%201/1.%20import%20and%20get%20file.JPG?raw=true)

### Part 2: We see the contents of the file and then in the next part pre-processing of the data is performed using NLTK libraries. The text is tokenized and the stop words, punctuations are removed.

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%201/2.%20preprocess%20text.JPG?raw=true)

### Part 3: After printing the length of the file to check the text data has been processed or not, we check the length of data before processing and after processing. Since the neural networks work with numbers and not text characters, the characters in the input data are converted to numbers. The list of characters is sorted.

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%201/3.%20chars%20to%20num.JPG?raw=true)

### Part 4: To confirm the length  and the characters are converted to integers, we check the number of characters and the total vocabulary.
![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%201/4.%20char%20to%20integer.JPG?raw=true)

### Part 5: To label the data we will use one-hot encoding, then we create an LSTM model and specify the kind of sequential model to be used, with the parameters. 

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%201/5.%20one%20hot%20encode%20and%20model.JPG?raw=true)

### Part 6:The model is trained using LSTM model and fit model function is used to fit the model on the respective data. The model is saved using keras library so that it can used again for text data.

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%201/6.%20train%20and%20fit%20the%20model.JPG?raw=true)

### Part 7: Using the model developed and trained, we will try to predict using the model and set a random seed number, converting numbers to characters and append it to the pattern.

![Alt text](https://github.com/devnac221990/ICP12-KDM/blob/main/Screenshots/Assignment%201/7.%20generate%20text.JPG?raw=true)


## Analysis of the Data Execution:

### 1) First, we import the libraries required to execute the RNN and LSTM model, also the tools required for preprocessing the text data.We download and load the data on which the model will be trained. The Github link is used to get the data and load it in the colab.
### 2) Then  we see the contents of the file and then in the next part pre-processing of the data is performed using NLTK libraries. 
### 3) The text is tokenized and the stop words, punctuations are removed.
### 4) After printing the length of the file to check the text data has been processed or not, we check the length of data before processing and after processing. 
### 5) Since the neural networks work with numbers and not text characters, the characters in the input data are converted to numbers. The list of characters is sorted.
### 6) To confirm the length  and the characters are converted to integers, we check the number of characters and the total vocabulary.
### 7) To label the data we will use one-hot encoding, then we create an LSTM model and specify the kind of sequential model to be used, with the parameters.
### 8) The model is trained using LSTM model and fit model function is used to fit the model on the respective data. The model is saved using keras library so that it can used again for text data.
### 9)  The model is trained using LSTM model and fit model function is used to fit the model on the respective data. The model is saved using keras library so that it can used again for text data.
### 10) Using the model developed and trained, we will try to predict using the model and set a random seed number, converting numbers to characters and append it to the pattern.



