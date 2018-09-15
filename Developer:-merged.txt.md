### Notes
The place data source data is [`merged.txt`](https://github.com/EarthViewer/bible-atlas/blob/master/public/openbibleinfo/places/merged.txt) from [Bible GeoCoding](http://www.openbible.info/geo/).

#### merged.txt
- Format: tab delimited
- Layout: ESV	Root	Lat	Lon	Verses	Comment
- Key
  - "Root" means the location that's used for the Latitude and Longitude. 
  - \> means the location surrounds the given point: Greece >Athens. 
  - < means the location is inside the given city: Gate of the Guard <Jerusalem. 
  - ~ means the location is approximate.

