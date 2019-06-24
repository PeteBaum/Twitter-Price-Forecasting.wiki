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

### neural_network_gridsearch:
_Purpose_

The function takes the input parameters and creates a neural network for every given parameter combination. The result of the function is a ranking of the performance of the NN for the different parameters. 

_Inputs_

* data_and_labels (`data_and_labels`) --> list of train, validation and test data including labels
* tweets_per_obs (`100`) --> same as in Data Processing, also needs to be the same number (!)
* word_count (`100`) --> same as in Data Processing, also needs to be the same number (!)
* layers (`c(1,2,3)`) --> vector with layer settings
* dropout (`c(0.2, 0.5, 0.7)`) --> vector with dropout settings
* regularizer (`c(0.1, 0.01, 0.001)`) --> vector with regularizer settings
* learning_rate (`c(0.1, 0.01, 0.001)`) --> vector with learning rate settings
* nodes_per_layer (`c(16, 32, 64)`) --> vector with number of nodes per layer settings
* epochs(`200`) --> epochs for every model run
* batch_size (`100`) --> batch size for every model run

### gbm_gridsearch:
_Purpose_

The function takes the input parameters and creates a gradient boosting model for every given parameter combination. The result of the function is a ranking of the performance of the gbm for the different parameters. 

_Inputs_

* data_and_labels (`data_and_labels`) --> list of train, validation and test data including labels
* tweets_per_obs (`100`) --> same as in Data Processing, also needs to be the same number (!)
* word_count (`100`) --> same as in Data Processing, also needs to be the same number (!)
* layers (`c(1,2,3)`) --> vector with layer settings
* subsample (`c(0.2, 0.5, 0.7)`) --> vector with dropout settings for variables
* row_subsample (`c(0.2, 0.5, 0.7)`) --> vector with dropout settings for observations
* learning_rate (`c(0.1, 0.01, 0.001)`) --> vector with learning rate settings
* depth (`c(8, 10, 12)`) --> size of every tree that gets created