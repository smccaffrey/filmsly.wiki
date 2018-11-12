### Parser & Data Model Rules
The following data model is the expected ouutput of all parsers[link].
The adherence to the data model ensures that the 'plug-n-play' functionality of the parsers remains cohesive. To re-iterate, parsers should be able to be dropped here, and only have a single import statement added to this[link] file. See parser documentation for the expected class structure.
```
theatre_chain
└─── theatre_name
│   │   theatre_address
│   │   theatre_city
│   │   theatre_zip
│   │   theatre_phone 
│   │   theatre_url
│   └─── theatre_showtimes
│       │    current_datetime
│       │    movie_name
│       │       └─── active_showtimes -> list
│       │                 └─── showtime_purchase_link
│       │       └─── inactive_showtimes -> list
│       │       
```
