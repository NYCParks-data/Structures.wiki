# [Structures Wiki Home](./home)
# [ETL](./ETL)
# [human review process](./Human-Review-Process)



The Structures Database or structuresdb was created in order to receive input data sets, apply database constraint and relationships, apply business rules and create processed output that will be sent back to the NYC Parks source systems.

|SQL Object Name|SQL Object Description|
|---------------|----------- |
|fn_STFuzzyEquals|This is a function that is used to determine whether or not two geometries are approximately equal. This function needed to be created to account for floating point precision loss in the conversion of the WKB format to the WKT format.|
|sp_i_tbl_audit_structures|This stored procedure inserts records into the tbl_audit_structures table at the end of the ETL if they haven't undergone human review.|
|sp_i_tbl_check_structures|This stored procedure checks for the geometric or spatial overlap between an NYC Parks structure and a DoITT footprint and inserts matches into the tbl_check_structures table.|
|sp_i_tbl_compare_delta_parks|This stored procedure checks for changes in the attributes or geometries between the tbl_parks_structures table with the data in the tbl_delta_structures table. The expectation is that no rows should be different.|
|sp_i_tbl_delta_structures|This stored procedure inserts records into the tbl_delta_structures table when the doitt_id matches between the tbl_parks_structures and tbl_doitt_structures table and the attributes or geometries are different.|
|sp_i_tbl_delta_structures_archive|This stored procedure creates a snapshot of all records from the tbl_delta_structures table.|
|sp_i_tbl_duplicate_review|This stored procedure inserts records into the tbl_duplicate review table and removes corresponding records from the tbl_delta_structures table. Records are matched in this step if a Parks structure matches with more than one DoITT Building or a DoITT Building matches with more than one Parks Structure.|
|sp_i_tbl_overlap_exceptions|This stored procedure inserts records into the tbl_overlap_exceptions table and removes the corresponding records from the tbl_delta_structures table when a record in the tbl_delta_structures table when there is geometric or spatial overlap with a record in the tbl_parks_structures table and the parks_id is different.|
|sp_m_tbl_doitt_structures|This table merges the source table (DoITT Buildings) with the target table (tbl_doitt_structures) in structuresdb performing updates, inserts and deletes records as required.|
|sp_m_tbl_parks_structures|This table merges the source table (ParksGIS structures) with the target table (tbl_parks_structures) in structuresdb performing updates, inserts and deletes records as required.|
|tbl_audit_structures|This table tracks the life-cycle of a particular structure through the structuresdb ETL. This is important for understanding how a structure made it to a particular table and whether the correct exception handling has been implemented.|
|tbl_check_structures|This table contains records that were matched by geometric or spatial overlap between Parks Structures and DoITT Buildings so that they can undergo human review.|
|tbl_compare_delta_parks|This tables stores records where there were unexpected changes in attributes or geometries between the tbl_parks_structures table with the data in the tbl_delta_structures table.|
|tbl_delta_structures|This table contains records that were matched between Parks structures and DoITT fooprints. Records are in this table if they matched on doitt_id and had attribute or geometry changes or if geometric or spatial overlap between structures was validated.|
|tbl_delta_structures_archive|This table contains a snapshot of all historic records from the tbl_delta_parks table.|
|tbl_doitt_structures|This table stores an approximate copy of the records of the DoITT Buildings table. However, it has fewer attributes and applies constraints.|
|tbl_duplicate_review|This table contains records that require an additional level of human review because of the downstream implications on other NYC Parks IT Systems.|
|tbl_geosupport_address|This table stores address and other related information for Building Identification Numbers (BINs) that appear in tbl_parks_structures|
|tbl_parks_structures|This table stores an approximate copy of the records of the ParksGIS structures table. However, it has fewer attributes and applies constraints.|
|tbl_ref_audit_steps|This reference table contains codes and descriptions that indicate specific steps within the structuresdb ETL.|