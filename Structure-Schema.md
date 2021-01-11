| Column Name  | Column Description |Source|
| ------------- | ------------- |----------|
|Accessible|Whether the building as whole is ADA accessible|NYC Parks|
|AMPSsync|Whether the record needs to be pushed into AMPS|NYC Parks|
|AMPSSyncDate||NYC Parks|	
|AMPStype|The type of AMPS object. Never edited through GIS after object exists in AMPS.|NYC Parks|
|Borough||NYC Parks|	
|Class|The AMPS object class; always BUILDING. Never edited through GIS after object exists in AMPS.|NYC Parks|
|ClassOrg|The class organization in AMPS; always NYCPARKS. Never edited through GIS after object exists in AMPS.|NYC Parks|
|ComfortStation3|Whether the building is identified as a Comfort Station for M&O.|NYC Parks|
|Created_Date|The date the feature was created in Parks GIS.|NYC Parks|
|Created_User|The username of the person who created the feature in IT/GIS.|NYC Parks|
|Criticality_Class|The classification of a structure in relation the Continuity of Operations Planning (COOP), Executive Order 107 of 2007.|NYC Parks|
|Department|The Parks maintenance district with which the asset is maintained. Not geographically based.|NYC Parks|
|Description|The description of the structure so that it can be identified in the field. Typically the building name|NYC Parks|
|FeatureStatus|The status of the building in Parks GIS.|NYC Parks|
|GISobjID|The unique identifier tying the feature to an AMPS object. Never edited through GIS.|NYC Parks|
|gispropnum||NYC Parks|	
|GlobalID|The unique ESRI identifier of the feature.|NYC Parks|
|Last_Edited_Date|The date the feature was last edited.|NYC Parks|
|Last_Edited_User|The username of the last person who edited the feature geometry or attributes.|NYC Parks|
|Location|The location of the structure; typically the cross streets.|NYC Parks|
|Maint_By|The party responsible for the general maintenance of the structure.|NYC Parks|
|Maint_By_Spec|The specific party responsible for general maintenance of the structure. Only filled in if Other is selected in Maint_By|NYC Parks|
|ObjectID|Critical attribute for ESRI|NYC Parks|
|Organization|Always NYCPARKS. Never edited through GIS after object exists in AMPS.|NYC Parks|
|ParentID|The ID of the parent object this object is within. Generated based on geographic location in most cases.|NYC Parks|
|ParenttOrg|The parent organization; always NYCPARKS. Never edited through GIS after object exists in AMPS.|NYC Parks|
|SDE_State_ID|Some ESRI thing.|NYC Parks|
|Shape|The WKB representation of the geometry.|NYC Parks or NYC DoITT/NYC Planning|
|Site_Name|Name of park property or portion of a property.|NYC Parks|
|Status|The status of the AMPS object. Never edited through GIS after object exists in AMPS.|NYC Parks|
|StatusChangeDate|Date geometry and attributes are retired.|NYC Parks|
|System|Foreign key: Unique NYC Parks ID for the structure. To avoid the use of reserved words, it is referred to as parks_id in structuresdb.|NYC Parks|
|BIN|The Building Identification Number.|NYC DoITT/NYC Planning|
|BBL|The Borough Block and Lot identification number.|NYC DoITT/NYC Planning|
|Construction_Year|The year construction of the building was completed. Originally this column was populated using the Department of Finance Real Property Assessment Database (RPAD). Beginning in 2017 this will be the first year the completed structure is visible in available orthoimagery. Records where this is zero or NULL mean that this information was not available.|NYC DoITT/NYC Planning|
|DOITT_ID|Unique identifier assigned by DOITT.|NYC DoITT/NYC Planning|
|DOITT_Source|An indicator of whether the DOITT_ID is present in the historic or current DOITT Buildings feature class.|NYC DoITT/NYC Planning|
|Ground_Elevation|Lowest Elevation at the building ground level. Calculated from LiDAR or photogrammetrically.|NYC DoITT/NYC Planning|
|Height_Roof|Building Height is calculated as the difference from the building elevation from the Elevation point feature class and the elevation in the interpolated TIN model. This value then is the height of the roof above the ground elevation, NOT its height above sea level.|NYC DoITT/NYC Planning|
|Demolition_Year|The year the building has been demolished.|NYC DoITT/NYC Planning|
|CO_Status|The Certificate of Occupancy Status of the structure.|NYC Parks|
|Commission_Date|The date on which the structure was constructed.|NYC Parks|
|AIMS_Number|NYC is required to have all assets inspected once every 4 years that have a replacement value of $10M or more and a remaining useful life of 10 or more years. Links to an ID managed OMB.|NYC Parks|
|Floors_Above_Grade|The number of stories of the structure above grade or ground level.|NYC Parks|
|Floors_Below_Grade|The number of stories of the structure below grade or ground level.|NYC Parks|
|FEMA_Risk|Flood insurance rates for the National Flood Insurance Program (NFIP), managed by the Federal Emergency Management Agency (FEMA), vary depending on your property’s flood zone, its height above sea level, and your building’s characteristics. In New York City, there are three different flood zones that determine these rates: VE, AE and X.||
|NFIP_Policy_Number|National Flood Insurance Policy Number|NYC Parks|
|Est_SqFeet|The estimated square footage of the structure. Calculated by multiplying the area of the building footprint by the height of the roof (if applicable) divided by 10 (the approximate height of one story).|NYC Parks|
|ActualSqFeetAboveGrade||NYC Parks|
|ActualSqFeetBelowGrade||NYC Parks|