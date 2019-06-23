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

