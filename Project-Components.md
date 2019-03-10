## Web Scrapers

Services that pull event information from disparate sties to compile into a single database. These services are scheduled to run a regular interval and push data into a staging database with some additional metadata such as the date the information was scraped and the source site it was scraped from.

## Converters

Services that take unstructured event data from other sites and convert them into standardized, structured formats. For example, dates are sometimes scraped from a site in a formatted version such as March 11, 2019. The formatted date needs to be converted into a standardized encoding (such as a ISO 8601) 2019-03-11. This allows dates to be sorted for proper chronological order when later shown to the user.

## Event Information Quality Evaluators

Services that inspect an event object and calculate a quality score (perhaps a ranking from 0-100) that determines the completeness or thoroughness of the data. This score is used by the de-duplicator component to remove duplicate events by first determining duplicates and then choosing the event with the highest quality ranking. An initial implementation of these services may simply calculate the percentage of total information available for the event i.e. does the event have a thumbnail URL, description, type, and location, etc. Weights can be assigned to different pieces of data i.e. the Title and Date probably have a higher weight than say the location or thumbnail URL.

## Event De-Duplicators

Services that determine and remove duplicate events (the same event may be hosted on multiple sites from which they were scraped). Once a duplicate is determined, the event with the higher quality ranking will prevail and the lower ranking event will be marked as a duplicate and will not be moved from the staging database to the live database.

## Event Loaders

Services that take events from the staging database and move them into the live database. As events are moved into the live database, metadata is added that indicates the events are new. Once all events have been moved from staging to live, an atomic transaction should be completed to update the status of currently live/active events to "inactive" and all the "new" events to "active." This logic can be accomplished in other ways, and any simpler implementation is welcomed. The problem we're trying to avoid is determining when an event may have been removed from the source site i.e. if we scrape a site on day 1 and pull events A, B, and C, and then later scrape that site on day two, but only pull events A and C, we would need some way of knowing that we should pull event B from the live database, I believe the easiest solution to this problem is just to replace all events in the live database once each iteration of scraping and transforming event data is complete.

## Events API

This service feeds the UI with live event information. Ideally the API will provide sorting and filtering functionality, but initially may simply provide paginated events in chronological order starting from the current date. In future iterations, the user would ideally be able to:
1. Perform a keyword search 
2. Filter by date (and perhaps time of day)
3. Filter by event type
4. Filter by distance from a given location
5. Filter by free/paid events

## Events UI 

The user interface that allows users to find events. The UI should focus on being simple and unobstructed. Each event displayed should have enough information to convey its title, type, price, time, and location.
![UI](https://www.finestcitycarpentry.com/wp-content/uploads/2019/03/Screen-Shot-2019-03-10-at-4.01.31-PM.png)