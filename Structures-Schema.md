| Column Name  | Column Description |
| ------------- | ------------- |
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