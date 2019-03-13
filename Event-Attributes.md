# Basic Event Properties

### Title
`title`

The title of the event that outlines a basic description.
### Category 
`category`

The type of event such as music/concert, standup comedy, community meeting, etc.
### Location
`location`

The area of San Diego where the event is located.
### Price
`price`

The price to attend the event, or free if the event is free.
### Dates

`dates`

An object with the attributes: `start_date` and `end_date`. If there is no `end_date`, the value will be `0`. Dates are stored in ISO 8601 i.e. `2019-03-13`. An event that is "ongoing" will have the value: `ongoing` for its `end_date`. 

Example:
```json
{
    "event": {
        "dates": {
            "start_date": "2019-03-13",
            "end_date": 0
        }
    }
}
```

### Time

`time`

A string formatted representation of the time of the event e.g. 7:00AM - exact formatting is not currently important.

### Thumbnail image URL

`thumbnail_url`

The thumbnail image used on the events list page.

### Detail URL

`detail_url`

URL to the site hosting more information about the event. When a user clicks an event, this is where they are taken.

### Source URL

`source_url`

The site where the event was scraped from.

# Event Metadata

Metadata is an object stored on the event with the following attributes:

### Date Scraped

`date_scraped`

The date the event data was pulled from the source site. 

### Status

`status`

The system status of the event i.e. new, active, inactive. Used by the API to determine which events are returned.

### Quality Rating

`quality_rating`

The score given to an event for its completeness and quality of information available. Used when de-duplicating events to determine which event to keep.

### Original Values

`original_values`

Any object that contains all of the original values of the attributes that have been reformatted.

Example:

```json
{
    "event": {
        "metadata": {
            "date_scraped": "",
            "status": "",
            "quality_rating": "",
            "original_values": {
                "dates": "April 13, 2019"
            }
        }
    }
}
```