**Python for Deep Learning for LAB 2	**

1. Using sequential model from keras, we have implemented the linear regression model in the boston house dataset.

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png) 

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/2.png)

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/3.png)

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/4.png)

b) Used different hyper parameters with learning rate as 0.01, and optimizers like adam, sigmoid and changed the batch size from 40 to 50, and activation functions like tanh and relu with softmax functions.

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/5.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/6.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/7.png)
And trained the model,
 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/9.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/10.png)

a) The change in hyperparemeters can be noted in the log files and the loss curve and mse, mean squared error chosen as metrics. 

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/11.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/12.png)

The note of change in colors of the tensorboard can be observed with different timestamps.

 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/13.png)


2.	Heart disease csv file is used for logistic regression here.

a)	after normalizing data,
 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/14.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/15.png)

c)	after changing the hyperparameters like optimizers, loss functions with different batch sizes and epochs and learning rate,

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png) 

Before changing the hyperparameters,
 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/16.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/17.png)

After changing the hyperparameters the accuracy is,

 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/18.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/19.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/20.png)

 

b)	
 


![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/21.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/22.png)



3.	Ten different monkey species is taken as our dataset from Kaggle and implemented the image classification on it.
 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/23.png)
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/24.png)

Label info is displayed,

 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/25.png)

Common monkey species,
 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/26.png)

Data is trained here,

 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/27.png)
Sample images are shown,
 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/28.png)
Defining the neural network model,
 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/29.png)
Using callback functions here,

 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/30.png)

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/31.png)


Accuracy of our model,

 


 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/32.png)
 


Classification report,

 



![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/33.png)


4.	Text classification is done through parsing and tokenization of phrases and sentimental analysis is done.
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/34.png)
Here, we used the movie review dataset,

 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/35.png)

Data is split into training and testing datasets,

 

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/36.png)





Train data is tokenized using 3000 max features,
Similarily,test data is tokenized using 5000 max features,

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/37.png)
 

After the train and test data shape matches we use label encoder and train our model,
 

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/38.png)
the accuracy of the model is,
 

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/39.png)

5.	Text classification is done through parsing and tokenization of phrases and sentimental analysis is done.

Here, we used the movie review dataset,

 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/40.png)
Train data is displayed,
 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)
Test data is displayed,

 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)

Train data is tokenized using 5000 max features,
Similarily, test data is tokenized using 2000 max features,


![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)
 


After the train and test data shape matches we use label encoder and train our model,

 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)


The accuracy for the model is,

 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)



6.	The CNN Model for the 4th question after changing the hyperparameters,
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)

After changing the hyperparameters such as,
learning rate to 0.01, 
optimizers like adam and sgd,
epochs from 5 to 15, 
batch size from 41 to 51,
activation functions such as tanh and relu
and loss function from binary_crossentropy to categorial_crossentropy

 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)

the accuracy is:
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)
 



For the LSTM Model in the 5th question after changing the hyperparameters,

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)
 


The hyperparameters are changed such as, 
embedded dimensions to 50,
lstm_out as 50,
optimizers,
loss and activation functions,
epochs and batch sizes,


![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)

The model accuracy is:
 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)

LSTM Model is observed as best for text classification after the results.

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)

7.	Using Autoencoders for the MNIST data set,

Preprocessing the data such as normalizing and scaling the images,

 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)


Defining the model,

 ![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)

Encoding dimensions is set to 32
And the activation functions such as relu and sigmoid have been used,
Optimizer adadelta is used with binary_crossentropy as loss function.

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)
Compiling the model with 5 epochs and 256 as batch size,

 
![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)


The input image is displayed,
 

![](https://github.com/avinashganguri/Python-Lab2/blob/master/pics/1.png)
 

 

