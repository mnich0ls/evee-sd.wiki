We're currently using a [Firebase realtime database](https://firebase.google.com/products/realtime-database/) to store events. There are currently two main collections: `scraped_events` and `events`. 

`scraped_events` serves as a staging collection for events scraped from other sites. Ideally all available scrapers will run within a short, specified window. When they are all complete and their data persisted to `scraped_events`, other services will do some work like data formatting/transformation, de-duping, etc. and then the events will be moved to the `events` collection used by the API.

You can use the auth token: `TMe7oNMbWHLHcN45t2uYcpltEQCAeHCrKeh8V7Xn` to read and write from this database. Please be curious to other developers and only write here once your service has been tested locally or with your own Firebase database.

Example of writing to the database:

```
curl -X POST -d '{"title" : "Test scraped event from CLI"}' https://evee-sd.firebaseio.com/scraped_events.json?auth=TMe7oNMbWHLHcN45t2uYcpltEQCAeHCrKeh8V7Xn

{"name":"-L_T4A4hL2e1WoEydHqF"}
```

Example of reading from the database:
```
curl  https://evee-sd.firebaseio.com/scraped_events.json?auth=TMe7oNMbWHLHcN45t2uYcpltEQCAeHCrKeh8V7Xn

{"-L_T8AQPuNUouGszODz_":{"title":"Test scraped event from CLI"}}
```