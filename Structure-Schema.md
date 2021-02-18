| Column Name  | Column Description |Source|
| ------------- | ------------- |----------|
|objectid|A unique, not null integer field used to uniquely identify a row|NYC Parks|
|accessible|Whether the building as whole is ADA accessible|NYC Parks|	
|ampstype|The type of AMPS object. Never edited through GIS after object exists in AMPS.|NYC Parks|
|borough||NYC Parks|	
|class|The AMPS object class; always BUILDING. Never edited through GIS after object exists in AMPS.|NYC Parks|
|classorg|The class organization in AMPS; always NYCPARKS. Never edited through GIS after object exists in AMPS.|NYC Parks|
|created_date|The date the feature was created.|NYC Parks|
|created_user|The username of the person who created the feature.|NYC Parks|
|criticalityclass|The classification of a structure in relation the Continuity of Operations Planning (COOP), Executive Order 107 of 2007.|NYC Parks|
|department|The Parks maintenance district with which the asset is maintained. Not geographically based.|NYC Parks|
|description|The description of the structure so that it can be identified in the field. Typically the building name|NYC Parks|
|featurestatus|The status of the building in Parks GIS.|NYC Parks|
|featurestatuschangedate|The last date on which the featurestatus was updated.|NYC Parks|
|gisobjid|The unique identifier tying the feature to an AMPS object. Never edited through GIS.|NYC Parks|
|gispropnum||NYC Parks|	
|omppropid||NYC Parks|	
|globalid|The unique ESRI identifier of the feature.|NYC Parks|
|last_edited_date|The date the feature was last edited.|NYC Parks|
|last_edited_user|The username of the last person who edited the feature geometry or attributes.|NYC Parks|
|location|The location of the structure; typically the cross streets.|NYC Parks|
|maintby|The party responsible for the general maintenance of the structure.|NYC Parks|
|maintbyspec|The specific party responsible for general maintenance of the structure. Only filled in if Other is selected in Maint_By|NYC Parks|
|organization|Always NYCPARKS. Never edited through GIS after object exists in AMPS.|NYC Parks|
|parentid|The ID of the parent object this object is within. Generated based on geographic location in most cases.|NYC Parks|
|parentorg|The parent organization; always NYCPARKS. Never edited through GIS after object exists in AMPS.|NYC Parks|
|sde_state_id|An integer value used in the versioning of the table.|NYC Parks|
|shape|The WKB representation of the geometry.|NYC Parks or NYC DoITT|
|status|The status of the AMPS object. Never edited through GIS after object exists in AMPS.|NYC Parks|
|system|Foreign key: Unique NYC Parks ID for the structure. To avoid the use of reserved words, it is referred to as parks_id in structuresdb.|NYC Parks|
|bin|The Building Identification Number.|NYC DoITT|
|bbl|The Borough Block and Lot identification number.|NYC DoITT|
|construction_year|The year construction of the building was completed. Originally this column was populated using the Department of Finance Real Property Assessment Database (RPAD). Beginning in 2017 this will be the first year the completed structure is visible in available orthoimagery. Records where this is zero or NULL mean that this information was not available.|NYC DoITT|
|demolition_year|The year the building has been demolished.|NYC DoITT|
|alteration_year|The year the building was last altered.|NYC DoITT|
|doitt_id|Unique identifier assigned by DOITT.|NYC DoITT|
|doitt_source|An indicator of whether the DOITT_ID is present in the historic or current DOITT Buildings feature class.|NYC DoITT|
|ground_elevation|Lowest Elevation at the building ground level. Calculated from LiDAR or photogrammetrically.|NYC DoITT|
|height_roof|Building Height is calculated as the difference from the building elevation from the Elevation point feature class and the elevation in the interpolated TIN model. This value then is the height of the roof above the ground elevation, NOT its height above sea level.|NYC DoITT|
|costatus|The Certificate of Occupancy Status of the structure.|NYC Parks|
|commissiondate|The date on which the structure was constructed.|NYC Parks|
|aims_number|NYC is required to have all assets inspected once every 4 years that have a replacement value of $10M or more and a remaining useful life of 10 or more years. Links to an ID managed OMB.|NYC Parks|
|floors_above_grade|The number of stories of the structure above grade or ground level.|NYC Parks|
|floors_below_grade|The number of stories of the structure below grade or ground level.|NYC Parks|
|nfip_policy_number|National Flood Insurance Policy Number|NYC Parks|
|est_sqfeet|The estimated square footage of the structure. Calculated by multiplying the area of the building footprint by the height of the roof (if applicable) divided by 10 (the approximate height of one story).|NYC Parks|
|actualsqfeetabovegrade||NYC Parks|
|actualsqfeetbelowgrade||NYC Parks|
|jurisdiction||NYC Parks|
|comments|Comments unrelated to a particular structure that don't necessarily relate to other data captured.|NYC Parks|