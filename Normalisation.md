Normalisation process:

A suggested method for normalizing the data is:

\frac{X-\text{mean}}{\text{sd}}

Upon exploring the standard deviation I checked the train data and the test data. There appears to be a significant difference:

def: 
""trainresult"" is the training data after the columns were merged
""testresult"" is the test data after the columns were merged

First I checked the sd of the Elevation:
sd(trainresult$Elevation)
[1] 417.6782

sd(testresult$Elevation)
[1] 273.157




