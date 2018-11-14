### Parser & Data Model Rules
The following data model is the expected ouutput of all parsers[link].
The adherence to the data model ensures that the 'plug-n-play' functionality of the parsers remains cohesive. To re-iterate, parsers should be able to be dropped here, and only have a single import statement added to this[link] file. See parser documentation for the expected class structure.
```
{	'theatre_chain' : 'harkins',
	'theatre_chain_url': "https://www.harkins.com/locations",
	'theatres' : {
		'Tempe Marketplace 16' : {
			'addrress' : '123 Main St.',
			'city' : 'Tempe',
			'state' : 'AZ',
			'zip' : '85266',
			'phone' : '480-123-4567'
			'theatre_location_url' : <url>
			'showtimes_location_url' : <url>,
			'theatre_showtimes' : ['1:00PM', '2:00PM', '3:00PM']
		}, 
                'Tempe Marketplace 17' : {
			'addrress' : '1453 Main St.',
			'city' : 'Tempe',
			'state' : 'AZ',
			'zip' : '85266',
			'phone' : '480-123-4567'
			'theatre_location_url' : <url>
			'showtimes_location_url' : <url>,
			'theatre_showtimes' : ['7:00PM', '1:00PM', '5:00PM']
		}
	}
}
```