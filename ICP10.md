# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is about using python to perform basic sentiment analysis using machine learning like the Naive Bayes classifier.

# Objectives
1- Use the source code and change the train/test ratio and compare your findings with the original train/test split (80/20). Explain why you are observing these changes (if any).

2- Change the validation reviews and run the model again. Report any changes you observe and explain your results.

# Design/Implementation

## Part one

### The original model

I utilize the original model to get some insight when I change the parameters.

For this model, the train and test were split into 80/20.
```!
     # Split the data into train and test (80/20)
    threshold_factor = 0.8
``` 

***Input***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP10/Documentation/i1.JPG)

***Output***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP10/Documentation/o1.JPG)


### Changing the train & test ratio to 0.6

***Input***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP10/Documentation/i2.JPG)

***Output***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP10/Documentation/o2.JPG)

### Comparison and Explaining

When doing machine learning, the hyperparameters plays a major role in training the dataset to get the desired result. Therefore, changing the ratio of the training will divide the dataset into different percentages, which means the number of datasets is divided according to that. 
The difference between the first model and the second when changing the ratio is illustrated in the table down.
 
| Model | ratio | training datapoints | test datapoints | Accuracy |
| :------: | :------: | :------: | :------: | :------: |
| Orignal Model | 80/20 | 1600 | 400 | 0.735 |
| modified Model | 60/40 | 1200 | 800 | **0.76625** |

The accuracy as we can see it increased in the model as shown in the table, and also increased in the validation testing as shown in the output above. This is because we have more testing data but more importantly, it might because the number of tests increased may have easy words that the model can predict easily.

## Part Two
I have used my own validation reviews as below:
```
       "It is not an outstanding movie",
       "I love this group cast of actores, they made the movie great",
       "This movie can be good or bad depends on your taste",
       "The story was outstanding and the actores were amazing"
```

***Input***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP10/Documentation/i3.JPG)

***Output***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP10/Documentation/o3.JPG)

I have used the modified model to test them. the statement analysis results were changed due to the different words used in the validation. 

For example, the first review was "It is not an outstanding movie". For this example, the result must be negative. However, as it is shown in the execution, it gave it positively with a high percentage (0.93), **why?**

```
Review: It is not an outstanding movie
Predicted sentiment: Positive
Probability: 0.93
```

This is because the model takes the words and gives them weights, and every single word is independent. For this review, the word "outstanding" has more weight than the word "not". ***Another question, why are the words independent***?
It is because of the algorithm we used in the training, which is Naive Bayes.
- The same method is followed on all the validation review. 

# Conclusion
That concludes my implementation for ICP 10.  I successfully met all the requirements, and I will continue to learn about the coming classes.

# Reference
- Source Code ([here](https://github.com/Dhabbah/CS5560-KDM/tree/master/ICP10/Source))