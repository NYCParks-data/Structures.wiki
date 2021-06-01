- In most cases, the GIS team will field a GIS change request that asks to add a new structure or to change the geometry or attributes of an existing structure. The GIS Team should consult the [building footprints dataset on NYC Open Data](https://data.cityofnewyork.us/Housing-Development/Building-Footprints/nqwf-w8eh) to see if the structure exists. Be sure to also check [the historic building footprints dataset on NYC Open Data](https://data.cityofnewyork.us/Housing-Development/Building-Footprints-Historical-Shape/s5zg-yzea). Check whether the structure exists in this dataset.


## Adding a Structure to ParksGIS that exists in DoITT
- In ParksGIS add a new record with SYSTEM identifier, the correct doitt_id and a generic ID. The structures script will populate the remainder of the authoritative information including the correct geometry. 

## Submit a City Street Center Line (CSCL) Ticket
- In the event that a structure doesn't exist in the DoITT building footprints dataset, then you will need to submit a CSCL ticket through DoITTs ticketing system. 
>- Make sure to provide an image of the structure if you have one and additional information to help DoITT determine where and how to draw the structure.
- Once DoITT has completed the ticket you can go to the "Adding a Structure to ParksGIS that exists in DoITT" section.

## Updating an existing Structure to ParksGIS
- I submitted a GIS change request that I wanted to flag because it is yet another structure that was added via the CSCL ticket process and leverages the structures process. Ideally in ParksGIS we could add a SYSTEM identifier, the doitt_id = 1293427 and a generic geometry. The rest of the information (including the actual geometry) should be pushed into production structures the Sunday following its addition into the system.

 

This request also requires the featurestatus of the existing structure be changed to demolished.

 

Please let us know if you have any questions or concerns.

 