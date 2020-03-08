# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is about information Retrieval (TFIDF), which stands for Term Frequency and Inverse Document Frequency.

# Objectives

## Generate the output (changes or transformations in the data) manually when the following tasks are applied to the input text. Show your output in detail.

### Input
- 5 Abstracts saved in separate files.

### Tasks
- Find out the top TF-IDF words for the above input.
- Find out the top TF-IDF words for the lemmatized input.
- Find out the top IF-IDF words for the n-gram based input.

## Write a simple spark program to read a dataset and find the W2V Synonyms for the top TF-IDF Words.


### Tasks
- Try without NLP.
- Try with lemmatization.
- Try with n-grams.
- Compare the results.

# Design/Implementation

# Part 1:

- First, I imported the libraries.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/1.PNG)

- Then I used five documents.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/2.PNG)

- I Extracted features from the texts in a bucket.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/3.PNG)

- I removed the duplicate words.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/4.PNG)

- I created a dictionary of words.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/5.PNG)

- I used the stopwords module to remove the useless words and find the Term Frequency (TF) and Inverse Data Frequency (IDF)

### TF

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/6.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/7.PNG)

### IDF

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/8.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/9.PNG)


### Find out the top TF-IDF words for the above input

**Input**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/10.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/11.PNG)

### Find out the top TF-IDF words for the lemmatized input

**Input**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/12.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/13.PNG)


### Find out the top TF-IDF words for the n-gram based input

**Input**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/14.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/15.PNG)

# Part 2

## Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words

### the W2V Synonyms

**Input**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/u1.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/u2.PNG)

### Try without NLP

**Input**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/16.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/17.PNG)

### Try with Lemmatization

**Input**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/18.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/19.PNG)


### Try with N-Grams

**Input**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/20.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/21.PNG)

### The comparative from the above result

| A| B | C |
| :------: | :------: | :------: |
| ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/17.PNG) | ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/19.PNG) | ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Documentation/21.PNG) |

# Conclusion
That concludes my implementation for ICP 5.  I successfully met all the requirements, and I will continue to learn about the coming classes.

# Reference
- Source Code (https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP5/Source/ICP5.ipynb)