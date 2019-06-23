# **Twitter Price Forecasting:**

Scripts to scrape Twitter for certain search terms, transform them so they can be used by a machine learning algorithm and creating a solid machine learning model, employing both NNs and gbm using grid search. This repo was part of a master thesis at [Aalborg University](https://www.en.aau.dk/) by Peter Baumgartl about text-mining based time-series forecasting which is also included in the repo. 

## # **Requirements**
To run the scripts in these repo R has to be installed on the machine and all the required packages also need to be pre-installed (meaning the code does not check if they are installed or not). There are two additional requirements:
1. Keras (tensorflow) needs to be installed to run the NN part of the scripts. This can easily be done by running the install_keras() function from the Keras package. 
2. It is required that you have a key to the public Twitter API. A guide on how to do that can be found [here](https://developer.twitter.com/en/docs/tweets/search/quick-start/premium-30-day). 
3. Sample data for the project can be downloaded [here](https://drive.google.com/open?id=1lgHMCTRyh3BGSUSFjcxQpoEaB-bB5_mb). 

## # **Content**
The repo consists of three R-scripts, some csv-files that contain required data and some example data.

_scripts_
1. Tweet Scraper.R
2. Data Processing.R
3. Model Creation and Testing.R

_csv files_
1. search terms - a simple csv file containing the search terms that twitter is scraped for
2. twitter api auth - contains the keys to the twitter api (empty for obvious reasons)

_sample data (needs to be downloaded [here](https://drive.google.com/open?id=1lgHMCTRyh3BGSUSFjcxQpoEaB-bB5_mb)) _
1. example data (in tweets raw) - raw tweet data for about three months (about 6 million tweets) that was scraped in from march to may 2018
2. example data raw (in price data raw) - half hourly DIJ data from the corresponding time span to the tweet data
3. All other data that can be found in the folders was created by running the scripts with the example input data