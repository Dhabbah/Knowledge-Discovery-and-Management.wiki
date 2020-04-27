# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is about RNN-LSTM in machine learning.

# Objectives
1- The data in the spam.csv file has a class imbalance issue. 
Usually, there are various techniques to handle a class imbalance in the data, but the two widely used one is: **Random Oversampling** and **Random Undersampling**.

2- ICP Tasks:
- Solve the data imbalance issue with either random Undersampling or random oversampling.
- Report on the new class ratio.
- Compare the model performance on this modified data.

# Design/Implementation
For this ICP, I first implement the existing code to get an insight into the dataset as well as the training section. For the original code, the test size was 0.15 while the validation split was 0.2. Therefore, I had an accuracy of 0.992 and a loss of 0.036 as shown below.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP12/Documentation/1.JPG)

**However,** observation from the dataset, has a class imbalance issue as shown below.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP12/Documentation/2.JPG)

### Solving the data imbalance issue

First,  I have checked the number of output classes using **value_counts** to get the exact number of missing data.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP12/Documentation/3.JPG)

As shown above, this is an example of imbalanced classes which might negatively affect our machine learning models and give us a misleading accuracy. Therefore, there are two techniques to solve it.

- **Random oversampling**: Randomly duplicate examples in the minority class.
- **Random undersampling**: Randomly delete examples in the majority class.

In this ICP I used a random oversampling technique to tackle this issue.

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP12/Documentation/4.JPG)

**Output**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP12/Documentation/5.JPG)


As you can see from the output, I had the classes balanced.

### Reporting on the new class ratio
Then I have changed some testing and validation ratio as shown in the table below:

| Name | Original Ratio | New Ratio |
| :------: | :------: | :------: |
| test_size | 0.15 | 0.10 |
| validation_split | 0.2 | 0.15 |

### Comparing the model performance on this modified data

**Original Performance**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP12/Documentation/6.JPG)

**New Performance**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP12/Documentation/7.JPG)

As you can see the accuracy increased from 0.992 to 0.993, which is good, but the loss was also increased from 0.036 to 0.037. We need to drop it down because the loss means the errors that happened while training the model, so we needed to decrease it down. 

For this purpose, I was playing around with the ratio I changed it to

| Name | Original Ratio | New Ratio |
| :------: | :------: | :------: |
| test_size | 0.15 | 0.20 |
| validation_split | 0.2 | 0.1 |

**New Performance**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP12/Documentation/8.JPG)

As a result, I got better accuracy and loss.

# Conclusion
That concludes my implementation for ICP 12.  I successfully met all the requirements, and I will continue to learn about the coming classes.

# Reference
- Source Code ([here](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP12/Source/Modified%20LSTM.ipynb))