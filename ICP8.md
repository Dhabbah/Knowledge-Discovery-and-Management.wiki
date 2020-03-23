# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is about using the same tool Protege after taking two abstracts.

# Objectives
1- Take Two or more Abstracts.

2- Perform OpenIE (triple extraction) on the abstracts by using python and have Triplets ready for ontology <S,P,O>

3- Create the ontology from the triplet using Protege tool and:
- List the unique Predicates <P>
- List the unique Subjects <S>
- List the unique Objects <O>

4- Display the ontology using VOWL 
(http://www.visualdataweb.de/webvowl/)

# Design/Implementation

## Taking Two Abstracts

### Abstract 1
```!
The disease causes respiratory illness (like the flu) with symptoms such as a cough, fever, and in more severe cases, difficulty breathing. You can protect yourself by washing your hands frequently, avoiding touching your face, and avoiding close contact (1 meter or 3 feet) with people who are unwell.
```

### Abstract 2
```!
Coronavirus disease spreads primarily through contact with an infected person when they cough or sneeze. It also spreads when a person touches a surface or object that has the virus on it, then touches their eyes, nose, or mouth.
```

## Perform OpenIE

For this part, I have used the StanfordOpenIE to get the triplets.

- The code will read two abstracts from different two text files.
- Then it creates the triplets using ***client.annotate***.
- Finally, it stores the triplets in a JSON file.

### Input

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/o1.JPG)

### Output

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/o2.JPG)

### Part 3
After saving the triplets in a JSON file, I have used the protege tool to create the ontology by following these steps:

- First I have created Two classes; one is for the program, and the other one is for the person.
 
| Class Name | SubClass | SubClass | SubClass | SubClass | SubClass | SubClass | SubClass |
| :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: |
| Action | object | nose | their_eyes | mouth | surface | close_contact | hands |
| Person | female | male | | | | | | |
| Disease | coronavirus | | | | | | | |
| symptoms | | | | | | | | |

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/1.JPG)

- Then I have created some object properties as listed below:

| Object Properties | 
| :------: | 
|avoiding|
|has|
|spreads_through|
|couses|
|washing|

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/2.gif)

**Note:** for each object, I gave domains and ranges.

- The next is about data properties, I have created some of them.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/3.JPG)

- Last, I have created 1 individual because it was the only one in the abstracts.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/4.JPG)

### SPARQL Queries

***I used the queries to find the subjects, objects, etc.***

- Finding the subjects and objects
 
![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/5.JPG)

- Finding the subjects

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/6.JPG)

- Finding the subjects predicates

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/7.JPG)

- Finding the objects

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/8.JPG)

- Finding the objects predicates

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/9.JPG)


- Finding the predicates

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/10.JPG)

- Finding subjects and predicates and objects (Triplets)

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/11.JPG)



### Part 2

- Visualization

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP8/Documentation/12.gif)

# Conclusion
That concludes my implementation for ICP 8.  I successfully met all the requirements, and I will continue to learn about the coming classes.

# Reference
- Source Code ([here](https://github.com/Dhabbah/CS5560-KDM/tree/master/ICP8/Source))