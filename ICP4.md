# Student Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 4 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP is an introduction to Spark programming using its functionalities.

# Objectives

### Create a Spark project, to perform the data analysis on the given data file
- Perform at least 3 transformations and 3 actions on the datafile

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

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/1.PNG)

- Then I loaded the data inside **SparkContext**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/2.PNG)

- Finally, I retrieved the data using the ***collect*** action.

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/3.PNG)


### Doing mapreduce function to show how many females and males

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/4.PNG)

**Output**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/5.PNG)

### Doing mapreduce function to show how many people have a partner

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/6.PNG)

**Output**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/7.PNG)

**- I used the take and count beside the collect actions in here**

### using take

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/8.PNG)

### Using count

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/9.PNG)

### Returning a new dataset that contains the distinct elements of the source dataset

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/10.PNG)

**Output**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/11.PNG)

### Returning the customerID, InternetService, and MonthlyCharges using flatMap

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/12.PNG)

**Output**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/13.PNG)

### Returning a new dataset formed by selecting an element from the source 

**Input**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/14.PNG)

**Output**

![image](https://raw.githubusercontent.com/Dhabbah/CS5560-KDM/master/ICP4/Documentation/15.PNG)


# Conclusion
That concludes my implementation for ICP 4.  I successfully met all the requirements, and I will continue to learn about the coming classes.

# Reference
- Source Code (https://github.com/Dhabbah/CS5560-KDM/blob/master/ICP4/Source/ICP4.ipynb)
- RDD Programming Guide (https://spark.apache.org/docs/latest/rdd-programming-guide.html)