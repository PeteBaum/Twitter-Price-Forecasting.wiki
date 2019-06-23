## Summary:
This script scrapes Twitter for certain search terms and saves them as .RData files.

## Libraries:
* readr
* dplyr
* lubridate
* tm
* qdap
* stringr

## Functions:
### process_price_data:
_Purpose_

Gets the sample price data (or whatever price data is desired) and adds a date time column. Also filters the data for a desired time frame (default is from 2000 to 2040).

_Inputs_

* path (`paste0(getwd(), "\\data\\price data raw\\")`) --> the path of the raw price data
* start_date (`as.Date("2000-01-01")`) 
* end_date (`as.Date("2040-01-01")`)

### process_raw_tweets:
_Purpose_

Loads all raw tweets that were caught by the scraper and standardizes them according to NLP standards. That means non-text elements are stripped, punctuation is removed, numbers are removed, all words are converted to lowercase, stopwords are removed, additional whitespaces are stripped and the words are stemmed.

_Inputs_

* path (`paste0(getwd(), "\\data\\tweets raw\\")`) --> the path of the raw tweets
* start_date (`as.Date("2000-01-01")`) 
* end_date (`as.Date("2040-01-01")`)
* include_retweets (`false`) --> option that can be chosen to either include or exclude retweets

### create_model_input:
_Purpose_

Since ML models can't use text data directly the input has to been translated into something the models understand. For this purpose a so called bag of words approach is used, where a matrix is created that contains the frequency of the words that occur. Additionally these matrixes are mapped to the price data provided, so there is one "tweet" matrix for every observation that can be found in the price data time series.

_Inputs_

* path_tweets (`paste0(getwd(), "\\data\\tweets processed\\")`) --> the path of the processed tweets
* path_price_data (`paste0(getwd(), "\\data\\price data processed\\")`) -> path to the processed price data
* tweets_per_obs (`100`) --> number of tweets which are allocated to each observation in the time series data
* word_count (`100`) --> the n most frequent words that are then used as a filter in the bag of words matrix
* tweet_sample (`500000`) --> number of tweets that are sampled. This might be necessary for performance reasons. If set to 0 all available tweets are used.
