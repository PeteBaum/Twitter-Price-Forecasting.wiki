## Summary:
This script scrapes Twitter for certain search terms and saves them as .RData files.

## Libraries:
* twitteR
* dplyr

## Functions:
### get_tweets:
_Purpose_

The function makes API calls to the Twitter API and creates a data frame of the results. To ensure that all Tweets in a certain time frame are gathered a while loop is introduced that runs until the number of tweets returned by the API of the last call is smaller the number of tweets that was asked by the API. Additionally the API checks how many calls are still allowed to be made in the current 15 minute interval and if there are no calls left the function waits until the next interval starts before the API is called again.

_Inputs_

* search_term (no default) --> a vector of search terms the function scrapes
* start_date (`Sys.Date()-1`) 
* end_date (`Sys.Date()`)
* location (`'37.706017,-92.008812,1700mi'`) --> location where the tweets need to be made, default is approximately the USA
* language (`en`) --> language of the tweets 
* sleep_time (`60`) --> how long the functions wait to check again, once the maximum number of calls is reached
* tweets_per_call(`100`) --> how many tweets are returned for every call to the API
