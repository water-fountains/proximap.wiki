To add a new city or location, changes have to be made to both the front and back end:
### In datablue 
1. Add the location's geocoordinates and if available, the wikidata QID of the fountain operator catalog. [see commit](https://github.com/water-fountains/datablue/pull/22/commits/96558a6ab58f127dff3f36ab181599c00a2d3f30)
2. Add location as allowable value in API endpoints. [see commit](https://github.com/water-fountains/datablue/pull/22/commits/a385a44da71dd23227355f136409201703fda843)

### In proximap
1. Add location as a valid url parameter, include aliases. [see commit](https://github.com/water-fountains/proximap/pull/111/commits/6f98403a4da66a77cb6bb863763b78049064f8eb)
2. Add translations for location name. [see commit](https://github.com/water-fountains/proximap/pull/111/commits/c975c6c7a1e73f3e78dcf52a8905bb4c0e3ad6a1)