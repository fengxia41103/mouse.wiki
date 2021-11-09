
# CRNN Model

CRNN model is a combination of **Time Distributed Convolutional Neural Network** and **Recurrent Neural Network(Gated Recurrent Unit)**

This model is used to detect specific behaviors from given videos. Ideally, the first part of the model, Convolutional Neural Network(CNN), will recognize objects from video and then use Gated Recurrent Unit(GRU) to analyze the time sequence.


## Convolutional Neural Network

CNN description,

example


## Recurrent Neural Network

RNN works with time-distributed data only. In other words, each input of RNN must be a time series. The main idea of RNN is to keep short-term memory for previous data and make predictions, not simply relying on a current single number but all other numbers in the same input. 

An example for RNN is stock price prediction based on previous prices. In order to use a simple RNN network to predict the stock price for the next trading day, in the long run, each input should be a list of stock prices from the last many days. The number of prices in that list is hyperparameters defined by humans. In detail, each row of the input should look like [p1,p2,p3,p4....], and there should be many such rows in the whole input data, requiring a 2d array,[rows, num of stock prices]. With such an input dataset, a simple RNN will examine the relationship between each price and the next day's price from the beginning of the list. When moving to the next price, the model will also use information from the previous node. 

The image shows an example of RNN using JAZZ as input for a simple RNN model.

![RNN](https://www.dummies.com/wp-content/uploads/deep-learning-recurrent-neural-networks.png)


## Time Distributed CRNN Model

![TimeDistributedCRNN](https://miro.medium.com/max/700/1*0dNoo5Y8AnUoXMSFLWpIyA.gif)


In our case, the time is the length of small video clips, 21 frames here. Each input, which is one row of the dataset, should have shape [time(21 frames), width, length, channel(1)]. As a result, the whole input dataset must be **5-dimension**, **[rows, time, width, length, channel]**.


