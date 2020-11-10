| Column Name  | Column Description |
| ------------- | ------------- |
|Accessible|Whether the building as whole is ADA accessible|
|AMPSsync|Whether the record needs to be pushed into AMPS|
|AMPSSyncDate||	
|AMPStype|The type of AMPS object. Never edited through GIS after object exists in AMPS.|
|Borough||	
|Class|The AMPS object class; always BUILDING. Never edited through GIS after object exists in AMPS.|
|ClassOrg|The class organization in AMPS; always NYCPARKS. Never edited through GIS after object exists in AMPS.|
|ComfortStation3|Whether the building is identified as a Comfort Station for M&O.|
|Created_Date|The date the feature was created in Parks GIS.|
|Created_User|The username of the person who created the feature in IT/GIS.|
|Criticality_Class|The classification of a structure in relation the Continuity of Operations Planning (COOP), Executive Order 107 of 2007.|
|Department|The Parks maintenance district with which the asset is maintained. Not geographically based.|
|Description|The description of the structure so that it can be identified in the field. Typically the building name|
|FeatureStatus|The status of the building in Parks GIS.|
|GISobjID|The unique identifier tying the feature to an AMPS object. Never edited through GIS.|
|gispropnum||	
|GlobalID|The unique ESRI identifier of the feature.|
|Last_Edited_Date|The date the feature was last edited.|
|Last_Edited_User|The username of the last person who edited the feature geometry or attributes.|
|Location|The location of the structure; typically the cross streets. Limited to 80 characters|
|Maint_By|The party responsible for the general maintenance of the structure.|
|Maint_By_Spec|The specific party responsible for general maintenance of the structure. Only filled in if Other is selected in Maint_By|
|ObjectID|Critical attribute for ESRI|
|Organization|Always NYCPARKS. Never edited through GIS after object exists in AMPS.|
|ParentID|The ID of the parent object this object is within. Generated based on geographic location in most cases.|
|ParenttOrg|The parent organization; always NYCPARKS. Never edited through GIS after object exists in AMPS.|
|SDE_State_ID|Some ESRI thing.|
|Shape|The WKB representation of the geometry.|
|Site_Name|Name of park property or portion of a property.|
|Status|The status of the AMPS object. Never edited through GIS after object exists in AMPS.|
|StatusChangeDate|Date geometry and attributes are retired.|
|System|Unique ID for the structure. To avoid the use of reserved words, it is referred to as parks_id in structuresdb.|
|BIN|The Building Identification Number.|
|BBL|The Borough Block and Lot identification number.|
|Construction_Year|The year construction of the building was completed. Originally this column was populated using the Department of Finance Real Property Assessment Database (RPAD). Beginning in 2017 this will be the first year the completed structure is visible in available orthoimagery. Records where this is zero or NULL mean that this information was not available.|
|DOITT_ID|Unique identifier assigned by DOITT.|
|DOITT_Source|An indicator of whether the DOITT_ID is present in the historic or current DOITT Buildings feature class.|
|Ground_Elevation|Lowest Elevation at the building ground level. Calculated from LiDAR or photogrammetrically.|
|Height_Roof|Building Height is calculated as the difference from the building elevation from the Elevation point feature class and the elevation in the interpolated TIN model. This value then is the height of the roof above the ground elevation, NOT its height above sea level.|
|Demolition_Year|The year the building has been demolished.|
|CO_Status|The Certificate of Occupancy Status of the structure.|
|Commission_Date|The date on which the structure was constructed.|
|AIMS_Number|NYC is required to have all assets inspected once every 4 years that have a replacement value of $10M or more and a remaining useful life of 10 or more years. Links to an ID managed OMB.|
|Floors_Above_Grade|The number of stories of the structure above grade or ground level.|
|Floors_Below_Grade|The number of stories of the structure below grade or ground level.|
|FEMA_Risk|Flood insurance rates for the National Flood Insurance Program (NFIP), managed by the Federal Emergency Management Agency (FEMA), vary depending on your property’s flood zone, its height above sea level, and your building’s characteristics. In New York City, there are three different flood zones that determine these rates: VE, AE and X.|
|NFIP_Policy_Number|National Flood Insurance Policy Number|
|Est_SqFeet|The estimated square footage of the structure. Calculated by multiplying the area of the building footprint by the height of the roof (if applicable).|