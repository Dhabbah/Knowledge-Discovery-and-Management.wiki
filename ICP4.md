# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is an introduction to Spark programming using its functionalities.

# Objectives

### Create a Spark project, to perform the data analysis on the given data file
- Perform at least 3 transformations and 3 actions on the datafile**

# Design/Implementation

I have implemented the following transformations and actions:

| TRANSFORMATION | DEFINITION |  ACTION | DEFINITION |
| :------: | :------: | :------: | :------: |
| map | return a new distributed dataset formed by passing each element of the source through a function  | collect | return all the elements of the dataset as an array at the driver program |
| flatMap | similar to map, but each input item can be mapped to 0 or more output items | take(n) | return an array with the first n elements of the dataset |
| reduceByKey |when called on a dataset of (K, V) pairs, returns a dataset of (K, V) pairs where the values for each key are aggregated using the given reduce function | count | return the number of elements in the dataset |
| distinct |return a new dataset that contains the distinct elements of the source dataset| |
| groupByKey | when called on a dataset of (K, V) pairs, return a dataset of (K, Seq[V]) pairs | |
| filter | return a new dataset formed by selecting those elements of the source on which func returns true|  |

# Part 1:

- First, I imported the libraries.

![image]()

- Then I loaded the data inside **SparkContext**

![image]()

- Finally, I retrieved the data using the ***collect*** action.

![image]()


### Doing mapreduce function to show how many females and males

**Input**

![image](a)

**Output**

![image](a)

### Doing mapreduce function to show how many people have a partner

**Input**

![image](a)

**Output**

![image](a)

**- I used the take and count beside the collect actions in here**

### using take

![image](a)

### Using count

![image](a)

### Returning a new dataset that contains the distinct elements of the source dataset

**Input**

![image](a)

**Output**

![image](a)

### Returning the customerID, InternetService, and MonthlyCharges using flatMap

**Input**

![image](a)

**Output**

![image](a)

### Returning a new dataset formed by selecting an element from the source 

**Input**

![image](a)

**Output**

![image](a)


# Conclusion
That concludes my implementation for ICP 4.  I successfully met all the requirements, and I will continue to learn about the coming classes.