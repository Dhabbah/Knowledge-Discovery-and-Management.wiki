# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is Latent Dirichlet allocation (LDA). It is a model that generates a statistical of observations to illustrate the data similarities.

# Objectives

- Find open-source text data and run the source code on this new data with a different number of topics and words and show pyLDAvis visualization.

- Write down the differences/similarities you observed while running the model on a different number of topics and words.

# Design/Implementation

- For this implementation, I used a dataset that my friend and I collected in 2019. It is about the State of the Union, #SOTU, which is the annual speech by the U.S. president in front of the two houses of Congress to present his view on the state of the nation and his legislative goals for the year.


### Running the source code on this new data with a different number of topics and words and show pyLDAvis visualization.

I have run the source code with two different topics and words, which shown in the table below.

| # | Topics | Words |
| :------: | :------: | :------: |
| 1 | 4 | 10 |
| 2 | 7 | 4 |

I also run ***Part 1*** with two different numbers of words.

| # | Topics | Words |
| :------: | :------: |  :------: |
| Part 1 | 4 | 8 |
| Part 1 | 4 | 15 |

**Input**

- Source code for the number of topics.

```!
#LDA
t1 = time.time()
ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 4, id2word=dictionary, passes=15)
t2 = time.time()
print("Time to clean and tokenize", len(reviews_df), "tweet:", (t2-t1)/60, "min")
```

- Source code for the number of words.

```!
#saving the model
ldamodel.save('model_combined.gensim')
topics = ldamodel.print_topics(num_words=10)
```

- Visualization.

| Part 1: 4 topics and 10 words | Part 2: 7 topics and 4 words |
| :------: | :------: |
| ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP6/Documentation/Part1/4-1.PNG) | ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP6/Documentation/Part2/4.PNG)|

### Write down the differences/similarities you observed while running the model on a different number of topics and words.

**Similarities/Differences**

- From the Intertopic Distance Map section, there is a mixture over ***topic 1*** and ***topic 2***. This occurred in part 1 whereas, in Part 2, there is a dramatic difference. The mixture went over topics 1 and 4. Not only that but also there was another mixture over topics 2, 5 and 7. This is because I had more topics in part 2 than part 1.
 
| Part 1 | Part 2|
| :------: | :------: |
| ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP6/Documentation/Part1/g.gif) | ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP6/Documentation/Part2/g.gif)|
| ![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP6/Documentation/Part1/g3.gif) | ![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP6/Documentation/Part2/g1.gif)|

- When I change the words' number, I notice there was a difference in the similarities of the words that appeared at the Top-30 Most Salient Terms. I think this is due to the dataset I had while chaining the number of words. Multiple outputs with the different numbers of words are shown below.

| 4 Topics and 8 Words | 4 Topics and 10 Words| 4 Topics and 15 Words |
| :------: | :------: |  :------: |
| ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP6/Documentation/Part1/4-1.PNG) | ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP6/Documentation/Part1/8.PNG) | ![image](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP6/Documentation/Part1/15.PNG) |

- I also noticed that by increasing the number of words the topics got closer to each other, which concludes that **each document can be described by a distribution of topics and each topic can be described by a distribution of words**. 

# Conclusion
That concludes my implementation for ICP 6.  I successfully met all the requirements, and I will continue to learn about the coming classes.

# Reference
- Source Code ([here](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP6/Source/ICP6.ipynb))