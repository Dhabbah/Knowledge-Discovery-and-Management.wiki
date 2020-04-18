# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is about artificial neural networks using convolutional neural network (CNN).

# Objectives
1- Use the source code for CNN and run it on a different data set and report the following:
- Accuracy of the model.
- Describe the Data set.
- Hyperparameters that you have used.
- Any other observation that you have made.

# Design/Implementation

I have used the fashion_mnist data set from Keras for this implementation. The full source code is [here](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP11/Source/ICP11.ipynb).

### Accuracy of the model

I have gotten accuracy 0.9008 when I applied multiple layers and changed some hyperparameters.

### Describing the Data set
The fashion MNIST dataset has 10 different clothing, which is captured in 28x28 images. I have directly download the dataset using Keras. This data just need normalization to be performed, which has already done in the source code. 
**I have splited the data into images and labels and added the classes names for illustration** as shown below:

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/1.JPG)

Then I displayed the information about the dataset to get the number of training and testing as well as with labels shape.

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/2.JPG)

**Output**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/3.JPG)

Here how I illustrated five of the training images.

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/4.JPG)

**Output**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/5.JPG)


### Hyperparameters that you have used
I have added many layers for building the model and used the same hyperparameters in num_filters, filter_size, and pool_size since this dataset is similar to the one used in the source code given. However, I have used the hyperparameter for the activation function as ***"relu"***.

So for this section, I used relu for hyperparameters with adding some layers as shown below

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/6.JPG)

Also, I added another hyperparameter for the batch_size, which is the number of training examples in one forward/backward pass. This part I have added which it was not in the original source code. Then I changed the hyperparameter for the epochs to **50** as shown below:

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/7.JPG)

**Output**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/8.JPG)

Here is the summary of the model after training.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/9.JPG)

### Any other observation that you have made
I notice that when I change the layers the accuracy and loss changed as well. The same thing happened when I changed the epochs number to 50. While I added that, it took a little more time. Nevertheless, in my end, it was fine because I am using GPU, but if a device does not have GPU but instead CPU, it will take longer. 

In addition, I was comparing the training data with validation data. I found that my model was trained well as shown below:

**Model Accuracy**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/10.JPG)

**Model Loss**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/12.JPG)

Finally, I have tested five images; then the model predicted them well.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP11/Documentation/13.JPG)

# Conclusion
That concludes my implementation for ICP 11.  I successfully met all the requirements, and I will continue to learn about the coming classes.

# Reference
- Source Code ([here](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP11/Source/ICP11.ipynb))