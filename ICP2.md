# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is about how to use NLP tools, such as CoreNLP, to perform part of speech(POS), named entity recognizer(NER), co-reference resolution system, and sentiment analysis.

# Objectives

**1- Generate the following NLP tasks for the following sentence manually.**

## Input:
- a. The dog saw John in the park
- b. The little bear saw the fine fat trout in the rocky brook.
## Tasks:
- a. Part-of-speech(POS) tagger
- b. Named entity recognizer (NER)
- c. Co-reference resolution system

**2- Create an NLP project for the following tasks using CoreNLP.**

## Input:
- Choose Dataset from the web (a text file)
## Tasks:
- a. Part-of-speech(POS) tagger
- b. Named entity recognizer (NER)
- c. Co-reference resolution system
- d. Sentiment Analysis

# Design/Implementation

# Part 1:

- First, I got my texts ready for my implementation.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t1-1.PNG)

- Then I imported the libraries that I used for this ICP and personal testing.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t1-2.PNG)

- Finally, I have done the tokenization.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t1-3.PNG)

### a. Part-of-speech(POS) tagger

For this task, I used ***nltk.pos_tag*** as shown below 

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t1-4.PNG)

***Output***

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t1-5.PNG)

### b. Named entity recognizer (NER)

To tackle this one, I used ***nltk.ne_chunk()***

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t1-6.PNG)

***Output***

- For the first text, I draw the result as shown below 

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t1-7.PNG)

- For the second text, I just printed it.
![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t1-8.PNG)

### c. Co-reference resolution system

Since NLTK does not support coreference, I had to find another way to implement it. 
There are some ways to it. One of them is using StanfordCoreNLP, which I have done in the second part. It is by using API. However, for this part, I am supposed not to use API, only libraries.
The most recent one is using [neuralcoref](https://github.com/huggingface/neuralcoref), which also still has some bugs.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t1-9.PNG)

# Part 2:

- First, I installed the libraries.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t2-2.PNG)

- Then I run the Stanford NLP Server in my end.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t2-1.PNG)

- Finally, I connected with the API and loaded the file.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t2-3.PNG)

### a. Part-of-speech(POS) tagger

I used ***nlp.pos_tag()*** to have the part of speech as shown below with its result.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t2-4.PNG)

### b. Named entity recognizer (NER)

I used ***nlp.ner()*** function to get the named entity recognizer. The input and output are shown below.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t2-5.PNG)

### c. Co-reference resolution system

For coreference, I initialized annotate to use annotators for ***coref*** as shown below

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t2-6.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t2-7.PNG)


### d. Sentiment Analysis

For the sentiment analysis, I have done the same, but instead of ***coref*** I used sentiment.

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t2-8.PNG)

**Output**

![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP2/Documentation/t2-9.PNG)

# Conclusion
That concludes my implementation for ICP 2.  I successfully met all the requirements, and I will continue to learn about the coming classes.
