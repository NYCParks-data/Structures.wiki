# [Structures Wiki Home](./home)
# [structuresdb](./structuresdb)
# [ETL](./ETL)

## Introduction
The process of matching NYC Parks structures with DoITT building footprints can't be fully automated at this point in time because of downstream impacts on other NYC Parks IT Systems. There structures feature class in ParksGIS is pushed to or pulled by other systems and certain changes could cause these processes to fail. This is especially problematic if geometries go from having a one-to-one relationships between NYC Parks and DoITT to having a many-to-one (or one-to-many) relationship. These structures would feed other systems, such as that for the Parks Inspection Program (PIP) or the inventory and work order system, Asset Management Parks System (AMPS). Complex changes require intensive review and the reconciliation of historic information to the new records.




## Light Review

### Software Requirements
- A connection to SQL Server
- QGIS version 3 or greater
 - Note that you cannot use ArcGIS to conduct the review because structuresdb is not part of a geodatabase and is not a feature class. Because of the exception handling that's done with triggers, it cannot be integrated in the the ESRI ecosystem.
This review takes place on the tbl_check_structures table in structuresdb. 

## In-Depth Review