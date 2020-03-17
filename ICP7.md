# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is about using the tool Protege, which is used for creating ontologies. It is a free platform to construct domain models and knowledge-based applications.  

# Objectives
1- Create an ontology using Protege tool and:
- Report the entities.
- Report the predicates.
- Report the triplets.

2- Display the ontology using VOWL 
(http://www.visualdataweb.de/webvowl/)

# Design/Implementation

For this ICP, I used the students and teachers as an example to create an ontology.

## Part 1

### Report the entities

- First I have created Two classes; one is for the program, and the other one is for the person.
 
| Class Name | SubClass | SubClass | SubClass |
| :------: | :------: | :------: | :------: |
| Program | Software Engineering | Data Science | Bioinformatics |
| Person | Teacher | Student | | |

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/1.JPG)

- Then I have created some object properties as listed below:

| Object Properties | 
| :------: | 
|hasHealthInsurance|
|hasFinancialGuarantee|
|teaches|
|studies|

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/2.JPG)

**Note:** for each object, I gave domains and ranges.

### Report the predicates

- After that, I add some Data properties like shown below with its domains and ranges.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/3.gif)

### Report the triplets

- The next is about the individuals; I have created 18 individuals as triplets.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/4.JPG)

### SPARQL Queries

***I used the queries to find the subjects, objects, etc.***

- Finding the subjects and objects
 
![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/sq1.JPG)

- Finding the subjects

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/sq2.JPG)

- Finding the subjects predicates

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/sq5.JPG)

- Finding the objects

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/sq3.JPG)

- Finding the objects predicates

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/sq6.JPG)


- Finding the predicates

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/sq4.JPG)

- Finding subjects and predicates and objects

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/sq5.JPG)



### Part 2

- Visualization

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/5.JPG)

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP7/Documentation/6.gif)

# Conclusion
That concludes my implementation for ICP 7.  I successfully met all the requirements, and I will continue to learn about the coming classes.

# Reference
- Source Code ([here](https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP7/Source/cs.owl))