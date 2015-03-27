# Normalisation process:

There are a number of ways to normalise the data for the purposed of machine learning. They depend on how much info we have such as min and max values, population mean and standard deviation. 

As we can calculate the sd from both test and training data, a suggested method for standardising that gives the data Z scores is:

X - mean / sd

Upon exploring the standard deviation I checked the train data and the test data. There appears to be a significant difference:


def:
* "trainresult" is the training data after the columns were merged
* "testresult" is the test data after the columns were merged

## $Elevation - Metres

First I checked the sd of the Elevation:
* sd(trainresult$Elevation)
[1] **417.6782**

* sd(testresult$Elevation)
[1] **273.157**

This raises the question of why the training data has a much larger sd that the test data??

Further exploration and comparison of the training and test data:

        summary(trainresult$Elevation)
        Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
        1863    2376    2752    2749    3104    3849 
        summary(testresult$Elevation)
        Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
        1859    2818    2999    2965    3164    3858 


       describe(trainresult$Elevation)
       vars     n    mean     sd median trimmed    mad  min  max range skew kurtosis  se
          1 15120 2749.32 417.68   2752  2746.1 544.11 1863 3849  1986 0.08    -1.08 3.4

       describe(testresult$Elevation)
       vars      n    mean     sd median trimmed    mad  min  max range  skew kurtosis   se
          1 565892 2964.98 273.16   2999 2987.77 253.52 1859 3858  1999 -0.82     0.82 0.36

It also appears there are no missing values in $Elevation