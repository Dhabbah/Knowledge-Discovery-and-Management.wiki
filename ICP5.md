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

![image]()

- Then I used five documents.

![image]()

- I Extracted features from the texts in a bucket.

![image]()

- I removed the duplicate words.

![image]()

- I created a dictionary of words.

![image]()

- I used the stopwords module to remove the useless words and find the Term Frequency (TF) and Inverse Data Frequency (IDF)

### TF

![image]()

**Output**

![image]()

### IDF

![image]()

**Output**

![image]()


### Find out the top TF-IDF words for the above input

**Input**

![image]()

**Output**

![image]()

### Find out the top TF-IDF words for the lemmatized input

**Input**

![image]()

**Output**

![image]()


### Find out the top TF-IDF words for the n-gram based input

**Input**

![image]()

**Output**

![image]()

# Part 2

## Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words

### Try without NLP

**Input**

![image]()

**Output**

![image]()

### Try with Lemmatization

**Input**

![image]()

**Output**

![image]()


### Try with N-Grams

**Input**

![image]()

**Output**

![image]()

### The comparative from the above result


# Conclusion
That concludes my implementation for ICP 5.  I successfully met all the requirements, and I will continue to learn about the coming classes.

# Reference
- Source Code (https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP4/Source/ICP4.ipynb)
- RDD Programming Guide (https://spark.apache.org/docs/latest/rdd-programming-guide.html)