importSplitData.r:
* Imports the training dataset into a dataframe called ForestData
* Randomly splits ForestData into two datasets with an 80 / 20 ratio
* The 80% split is read into a dataframe called ForestData.train
* The 20% split is read into a dataframe called ForestData.test  

To Do:
* Conduct correlation analysis on independent variables in ForestData.train
* Create regression model using all independent variables in ForestData.train
* Use results of regression model to predict ForestData.test
* Compare computed dependent variable with actual values
* Refine regression model to correct for autocorrelation