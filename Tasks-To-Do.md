# Unordered list of tasks to be completed  

## Data Tidying:
* Normalization of quantitative variables (PCA?)<br> 
do we need to turn everything to a decimal number here as at the moment most columns are using a different scale <br>
i.e. hillshade is 0 to 255, aspect is '[degrees Azimuth](http://en.wikipedia.org/wiki/Azimuth)', elevation is metres etc...
* identification and dealing with missing variables - Possible errors with Aspect and Hillshade 3pm variables. Is it possible to statistically prove this?
* For Aspect locate closest geographic record using wilderness and three distance variables. Assign that value.
* For Hillshade calculate average difference from noon to 3pm for other records with the same 9am and noon values. 


## Classification:
Choose three/four (one per group member) classifiers from the following possibilities:
* Decision Trees
* Support vector machine (SVM)
* kNN
* Random Forests
* Gradient Boost Model
* Naive Bayesian
* Rule Induction

#some info it might be use full , u guys already did lot of this (this from previous guy who did the project on same topic.).
We as a team worked by dividing work for each and every stage and trying different techniques. In general for any Data Analysis problem, you start with cleaning data. Data in this case is clean and not big enough.
However the problem as you might have seen in my slides is that you have a limited training set and a huge testing set.

I would suggest you to first understand the data, this would involve creating bar charts to study distribution, sparse matrix, and these will be very large in number. Through this you would get to know the importance of attributes, like elevation is one of the major classification attribute, where as some attributes may not be at all important. You will then need to pre-process the data, this involves normalization etc. The key here is that you should normalize both training and testing set together otherwise there will be a disparity in the normalization of both if done separately.

This will give you idea on how to prepare your data as per the classification technique you wish to follow, we tried several techniques (svm, decision tree, gbm, random forest etc.) each of these technique needs data in some particular format (like combining Soil type in a numerical form, or making the forest cover type in training set to binary format). You will also need to refine each of these techniques because each technique involves a lot of parameters. Based on the result you get you will get insights of the limitations of the classification models that you will prepare and try to overcome that.

The hint that I can provide you is that the test data set consist 80% of Forest type 1 and 2, however in training set all 7 are equally distributed.