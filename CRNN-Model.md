
# CRNN Model

CRNN model is a combination of **Time Distributed Convolutional Neural Network** and **Recurrent Neural Network(Gated Recurrent Unit)**

This model is used to detect specific behaviors from given videos. Ideally, the first part of the model, Convolutional Neural Network(CNN), will recognize objects from video and then use Gated Recurrent Unit(GRU) to analyze the time sequence.


## Convolutional Neural Network
 
CNN is a powerful structure to handle object detection. CNN mainly contains three parts, convolutional layers, pooling layers, and fully connected layers. The core of CNN is the convolutional part. The main idea of the convolutional operation is to extract features from the input image and transfer a large number of pixels into multiple small size arrays. Then find typical patter or features based on resulting arrays. More detailed information can be found here: 
[Detailed Explained CNN ](https://towardsdatascience.com/convolutional-neural-networks-explained-9cc5188c4939)

A typical example for CNN is the classification of the fashion mnist dataset. By using a well-trained CNN model, the model could make reliable classification predictions on the input images. 

In a word, CNN is an excellent structure for object detection and classification; however, it only works with a single image. For motion detection, such as behaviors, simple CNN is not capable.

## Recurrent Neural Network

RNN works with time-distributed data only. In other words, each input of RNN must be a time series. The main idea of RNN is to keep short-term memory for previous data and make predictions, not simply relying on a current single number but all other numbers in the same input. 

An example for RNN is stock price prediction based on previous prices. In order to use a simple RNN network to predict the stock price for the next trading day, in the long run, each input should be a list of stock prices from the last many days. The number of prices in that list is hyperparameters defined by humans. In detail, each row of the input should look like [p1,p2,p3,p4....], and there should be many such rows in the whole input data, requiring a 2d array,[rows, num of stock prices]. With such an input dataset, a simple RNN will examine the relationship between each price and the next day's price from the beginning of the list. When moving to the next price, the model will also use information from the previous node. 

The image shows an example of RNN using JAZZ as input for a simple RNN model.

![RNN](https://www.dummies.com/wp-content/uploads/deep-learning-recurrent-neural-networks.png)


## Time Distributed CRNN Model

![TimeDistributedCRNN](https://miro.medium.com/max/700/1*0dNoo5Y8AnUoXMSFLWpIyA.gif)

So far, we have some initial insight into CNN and RNN. In order to approach our goal, detecting mouse behaviors, we need to do make CNN works with time-series data instead of a single image since behaviors can not be completed within a single frame. Then, we can implement time distributed operation on CNN, to make it capable for small videos. A demo is shown in the above figure. The output from this time-distributed CNN will have a time dimension. Then, with time-distributed data from CNN, we can connect an RNN afterward, which will examine behaviors based on previous frames. 

In our case, the time is the length of small video clips, 21 frames here. Each input, which is one row of the dataset, should have shape [time(21 frames), width, length, channel(1)]. As a result, the whole input dataset must be **5-dimension**, **[rows, time, width, length, channel]**.

Other resources for time-distributed CRNN:
- [Training a neural network with an image sequence — example with a video as input](https://medium.com/smileinnovation/training-neural-network-with-image-sequence-an-example-with-video-as-input-c3407f7a0b0f)
- [How to work with Time Distributed data in a neural network](https://medium.com/smileinnovation/how-to-work-with-time-distributed-data-in-a-neural-network-b8b39aa4ce00)
- [Automated detection of mouse scratching behaviour using convolutional recurrent neural network](https://www.nature.com/articles/s41598-020-79965-w#data-availability)

