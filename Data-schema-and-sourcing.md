# Overview of data flow
* fountain data is harvested off OpenStreetMap (OSM), WikiData (WD), and WikiMedia Commons (WM) on a regular basis
* The data is consolidated to remove duplicates and packaged into an application-ready file format
* Fountain data stored and served from the server on a city-by-city and language-by-language basis, e.g. `fountains_ch-zh-en.json`.

# Fountain data Schema (proposal)

The fountain objects should have the following properties should be included in the data sets. In parantheses, the probable source of the data is indicated, in order of priority. Asterisks indicate properties that may not yet be completely included in the data source). Square brackets indicate array values, curly brackets indicate object values, italics are comments.  
* `[coordinates]` (OSM, WD) _in WGS84_
* `fountain name` (WD, OSM) _name to be displayed as a header for the fountain's description_
* `[aka]` (WD) _other given names of the fountain_
* `short description` (WD, WM) _short description of fountain. WikiMedia Categories often have good descriptions._
* `[construction year(s)]` (WD)
* `[{artist(s)}]` (WD, OSM) _incl. link to artists' WD and Wikipedia page_
* `artwork title` (WD) _some artists give their fountain a title_
* `water source` (WD) _indicates whether spring water or normal water. Although the info is sometimes available in OSM, this is the wrong place since only visible information should be contained in OSM (ideally)_
* `{operator}` (WD*) _operator (e.g. WVZ), including link to website and contact info. Same remark as for 'water source'_
* `operator id` (WD*) _object identifier used by operator_
* `WikiData id` (WD, OSM)
* `OpenStreetMap id` (OSM, WD)
* `{main image}` (WM) _incl. img url, copyright info, and legend_
* `[{gallery images}]` (WM) _incl. img url, copyright info, and legend_
* `potable` (OSM) _information either stated explicitly with keyword `drinking_water`, or implied implicitly for certain tags, e.g. `man_made:drinking_fountain`. Additionally, the `legal` tag indicates whether the water is guaranteed by the operator as potable_
* `dog` (OSM) _whether the fountain is canine-accessible. OSM has the `dog` tag for this_
* `tap` (OSM) _whether you can refill your bottle at the fountain. It is an implied property of certain OSM tags, e.g. `manmade:water_tap`_
* `active season` (OSM/WD*) _indicates times of year in which the fountain is running_
* `streetViewUrl` (WD) 
* `[{wikipedia links}]` (WD) _incl. all available languages_
* `directions` (WD) _address for finding the object_

# Data source tags
## OSM
* `man_made:drinking_fountain`
* `amenity:drinking_water`
* `amenity:water_point` _tap-type source_
* `man_made:water_tap` _tap-type source_
* `natural:spring`*
* `amenity:watering_place`* _trough for animals_

Asterisk-marked tags should be used in combination with tag 'drinking_water'

### Data Query
OSM data can be queried using the Overpass Api, for example:
`https://www.overpass-api.de/api/interpreter?data=[out:json];(node[man_made=drinking_fountain](47.317,8.42,47.432,8.66);node[amenity=drinking_water](47.317,8.42,47.432,8.66););out%20meta;`

### not used
* ~ `waterway:water_point` _for boat refilling_
* `man_made:water_well` _the excavation, but maybe sometimes misused_

## WikiData
* `Q483453: fountain` 
* `Q1630622: drinking fountain` _subclass of `fountain`_
* `Q43483: water well` _often misused tag_

# Data collection and conflation diagram
![Data conflation scheme](https://www.lucidchart.com/publicSegments/view/fbd5eb93-ad45-4c2f-9502-17792052a63a/image.png)
[https://www.lucidchart.com/documents/view/2f1ad22a-fa35-4ac0-8856-092db6a4d286](https://www.lucidchart.com/documents/view/2f1ad22a-fa35-4ac0-8856-092db6a4d286)

## fountain config file
### fountain data source config
https://github.com/mmmatthew/datablue/blob/master/src/config/fountains.sources.json

# Questions 
## Questions for S Keller
* Tips and contact for complex OSM queries
* tool for combining OSM and WD data
* best way to show users how to edit OSM data
* how to store `water_source` (current solution kind of a hack)
* active date range keyword
* best data structure for wrangling (e.g. pandas)