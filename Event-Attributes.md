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
### Date

`date`

An ISO 8601 formatted date of the event.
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

### Date Scraped

`date_scraped`

The date the event data was pulled from the source site. 

### Status

`status`

The system status of the event i.e. new, active, inactive. Used by the API to determine which events are returned.

### Quality Rating

`quality_rating`

The score given to an event for its completeness and quality of information available. Used when de-duplicating events to determine which event to keep.

### Original Data

`original_`

Any attribute which requires reformatting to a standardized format, such as dates, will store the original information under `original_[attribute_name]` i.e. `date` would be `original_date`