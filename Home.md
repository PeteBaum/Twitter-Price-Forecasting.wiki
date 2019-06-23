## **Twitter Price Forecasting:**

Scripts to scrape Twitter for certain search terms, transform them so they can be used by a machine learning algorithm and creating a solid machine learning model, employing both NNs and gbm using grid search. This repo was part of a master thesis at [Aalborg University](https://www.en.aau.dk/) by Peter Baumgartl about text-mining based time-series forecasting which is also included in the repo. 

# **Requirements**
To run the scripts in these repo R has to be installed on the machine and all the required packages also need to be pre-installed (meaning the code does not check if they are installed or not). There are two additional requirements:
1. Keras (tensorflow) needs to be installed to run the NN part of the scripts. This can easily be done by running the install_keras() function from the Keras package. 
2. It is required that you have a key to the public Twitter API. A guide on how to do that can be found [here](https://developer.twitter.com/en/docs/tweets/search/quick-start/). 