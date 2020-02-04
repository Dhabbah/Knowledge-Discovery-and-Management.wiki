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

![image](test)

- Then I imported the libraries that I used for this ICP and personal testing.

![image](test)

- Finally, I have done the tokenization.

![image](test)

***Output***

![image](test)

### a. Part-of-speech(POS) tagger

For this task, I used ***nltk.pos_tag*** as shown below 

![image](test)

***Output***

![image](test)

### b. Named entity recognizer (NER)

To tackle this one, I used ***nltk.ne_chunk()***

![image](test)

***Output***

![image](test)

### c. Co-reference resolution system

# Part 2:

- First, I installed the libraries.

![image](test)

- Then I run the Stanford NLP Server in my end.

![image](test)

- Finally, I connected with the API and loaded the file.

![image](test)

### a. Part-of-speech(POS) tagger

I used ***nlp.pos_tag()*** to have the part of speech as shown below with its result.

![image](test)

### b. Named entity recognizer (NER)

I used ***nlp.ner()*** function to get the named entity recognizer. The input and output are shown below.

![image](test)

### c. Co-reference resolution system

For coreference, I initialized annotate to use annotators for ***coref*** as shown below

![image](test)

**Output**

![image](test)


### d. Sentiment Analysis

For the sentiment analysis, I have done the same, but instead of ***coref*** I used sentiment.

![image](test)

**Output**

![image](test)

# Conclusion
That concludes my implementation for ICP 2.  I successfully met all the requirements, and I will continue to learn about the coming classes.
