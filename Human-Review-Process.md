## Introduction
The process of matching NYC Parks structures with DoITT building footprints can't be fully automated at this point in time because of downstream impacts on other NYC Parks IT Systems. There structures feature class in ParksGIS is pushed to or pulled by other systems and certain changes could cause these processes to fail. This is especially problematic if geometries go from having a one-to-one relationships between NYC Parks and DoITT to having a many-to-one (or one-to-many) relationship. These structures would feed other systems, such as that for the Parks Inspection Program (PIP) or the asset management and work order system, Asset Management Parks System (AMPS). Complex changes require a more intense review and necessitate the reconciliation of historic information with the new records.

## Software Requirements
- A connection to SQL Server
- QGIS version 3 or greater
 - Note that you cannot use ArcGIS to conduct the review because structuresdb is not part of a geodatabase and is not a feature class. Because of the exception handling that's done with triggers, it cannot be integrated in the the ESRI ecosystem.
This review takes place on the tbl_check_structures table in structuresdb. 

## Light Review
- In QGIS open a connection to the vpipm server and then open the tbl_park_structures, tbl_doitt_structures and tbl_check_structures tables.
- Open a connection to the DoITT orthoimagery ()
- Open the tbl_check_structures table, this table will be reviewed and edited, the other data sources are there to provide assistance throughout the decision making process.

## In-Depth Review
