Knn is defined as a non parametric lazy learning algorithm. 
Non parametric - meaning it odes not make any assumptions on the underlying dataset.
Lazy algorithm - meaning that there is no explicit training phase.

Assumptions in KNN
Before using KNN, let us revisit some of the assumptions in KNN.

KNN assumes that the data is in a feature space. More exactly, the data points are in a metric space. The data can be scalars or possibly even multidimensional vectors. Since the points are in feature space, they have a notion of distance – This need not necessarily be Euclidean distance although it is the one commonly used.

This is what I am using - Euclidean distance
Each of the training data consists of a set of vectors and class label associated with each vector. In the simplest case , it will be either + or – (for positive or negative classes). But KNN , can work equally well with arbitrary number of classes, again this is what I am using Classes 1-7.

We are also given a single number "k" . This number decides how many neighbours (where neighbours is defined based on the distance metric) influence the classification. This is usually a odd number if the number of classes is 2. If k=1 , then the algorithm is simply called the nearest neighbour algorithm.  

I am also using a linear model to try !!!! and predict The most significant variables.
Then using this determine the best fit and plot.