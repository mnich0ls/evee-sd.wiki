## Web Scrapers

Services that pull event information from disparate sties to compile into a single database. These services are scheduled to run a regular interval and push data into a staging database with some additional metadata such as, date information was scraped and source site it was scraped from.

## Converters

Services that take unformatted event data from other sites and convert them into standardized formats. For example, dates are sometimes scraped from a site in a formatted version such as March 11, 2019. The formatted date need to be converted into a standardized format (such as a ISO 8601) 2019-03-11. This allows dates to be sorted for proper chronological order when shown to the user.

## Data Quality Evaluators

Services that inspect an event object and calculate a quality score (perhaps a ranking from 0-100) that determines the completeness or thoroughness of the data. This score is used be the de-dupe components to remove duplicate events by determining duplicates and then closing the event with the highest quality ranking.

To be continued.. 
