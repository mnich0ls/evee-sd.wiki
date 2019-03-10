## Web Scrapers

Services that pull event information from disparate sties to compile into a single database. These services are scheduled to run a regular interval and push data into a staging database with some additional metadata such as the date the information was scraped and the source site it was scraped from.

## Converters

Services that take unformatted event data from other sites and convert them into standardized formats. For example, dates are sometimes scraped from a site in a formatted version such as March 11, 2019. The formatted date need to be converted into a standardized format (such as a ISO 8601) 2019-03-11. This allows dates to be sorted for proper chronological order when shown to the user.

## Event Information Quality Evaluators

Services that inspect an event object and calculate a quality score (perhaps a ranking from 0-100) that determines the completeness or thoroughness of the data. This score is used be the de-dupe components to remove duplicate events by determining duplicates and then closing the event with the highest quality ranking.

## Event De-Duplicators

Services that determine and remove duplicate events (the same event may be hosted on multiple sites from which they were scraped). Once a duplicate is determined, the event with the higher quality ranking will prevail and the lower ranking event will be marked as a duplicate and will not be moved to the the staging database to the live database.

## Event Loaders

Services that take events from the staging database and move them into the live database. As events are moved into the live database, metadata is added that indicates the events are new. Once all events have been moved from staging to live, an atomic transaction should be completed to update the status of currently live/active events to "inactive" and all the "new" events to "active." This logic can be accomplished in other ways, and any simpler implementation is welcomed. The problem we're trying to avoid is determining when an event may have been removed from the source site i.e. if we scrape a site on day 1 and pull events A, B, and C, and then later scrape that site on day two, but only pull events A and C, we would need some way of knowing that we should pull event B from the live database, I believe the easiest solution to this problem is just to replace all events in the live database once each iteration of scraping and transforming the event data is complete.