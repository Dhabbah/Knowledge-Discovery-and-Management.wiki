# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is about how to use NLP tools. For this ICP, Information Extraction and wordnet are implemented.

# Objectives

**1- Using python library/custom code performs the following tasks.**

## IE: Triplet Extraction:

- Perform triplet extraction on input sentences.

## WordNet Task:

- Perform the following lexical relations:

1. Hyponym (a more specific concept)
2. Hypernym (a more general concept)
3. Meronym (denotes a part of something)
4. Holonym (denotes membership to something)
5. Entailment (denotes how verbs are involved)


# Design/Implementation

# Part 1:

- First, I imported the libraries.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t1-1.PNG)

- Then I used the input function to let the user enter their text.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t1-2.PNG)

- Finally, I used Spacy to insert my text and get its attributes to do the Triplet Extraction.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t1-3.PNG)


***Input***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t1-4.PNG)


***Output***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t1-5.PNG)

# Part 2:

- First, I installed the libraries.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t2-0.PNG)

**NOTE:** This part has two codes:
- In the first one, I used for loop to print the whole list.
- In the second code, I printed a specific once.

### Hyponym and Hypernym 

In linguistics, a hyponym is a word or phrase whose semantic field is included within that of another word, its hyperonym or hypernym. In simpler terms, a hyponym is in a type-of relationship with its hypernym.

# 1. Hyponym (a more specific concept)


***Input/Output***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t2-1.PNG)


# 2. Hypernym (a more general concept)


***Input/Output***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t2-2.PNG)


### Meronym and Holonym 

Meronyms and Holonyms represent the part-whole relationship. The meronym represents the part and the holonym represents the whole. For example, ‘kitchen’ is a meronym of ‘home'(the kitchen is a part of the home), ‘bread’ is a meronym of ‘sandwich’, and ‘sandwich’ is a holonym of ‘bread’.

# 3. Meronym (denotes a part of something)


***Input/Output***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t2-3.PNG)


# 4. Holonym (denotes membership to something)


***Input/Output***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t2-4.PNG)


# 5. Entailment (denotes how verbs are involved)


***Input/Output***

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP3/Documentation/t2-5.PNG)



# Conclusion
That concludes my implementation for ICP 3.  I successfully met all the requirements, and I will continue to learn about the coming classes.