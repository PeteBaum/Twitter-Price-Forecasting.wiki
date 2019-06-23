## Summary:
This script uses the processed data and creates Machine learning models that forecast if the price is going to go up or down in the next 30 minutes. For this purpose both NN are tested and gbm models by grid search and the results of these grid searches are also the results of these scripts. This is done in order to get both an idea about the accuracy of the model and a good parameter setting.

## Libraries:
* keras (if you run this package for the first time you need to run install_keras after installing the package)
* abind
* xgboost
* rlist

## Functions:
### prepare input data:
_Purpose_

Final preparation of the input data. Turns the data into 3 dimensional matrixes (the three dimensions being timestamp, terms and tweets). Also cleans the data for faulty observations (too little tweets etc.), creates the labels for the classifying algorithms and splits the data into training, validation and test sets. 

_Inputs_

* path (`paste0(getwd(), "\\data\\model input\\")`) --> path of the input data
* tweets_per_obs (`100`) --> same as in Data Processing, also needs to be the same number (!)
* word_count (`100`) --> same as in Data Processing, also needs to be the same number (!)
* train_percentage (`0.6`) --> percentage of the data set that is used for model training
* val_percentage (`0.2`) --> percentage of the data set that is used for model validation
* test_percentage (`0.2`) --> percentage of the data set that is used for model testing