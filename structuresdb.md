The Structures Database or structuresdb was created in order to receive input data sets, apply database constraint and relationships, apply business rules and create processed output that will be sent back to the NYC Parks source systems.

|SQL Object Name|SQL Object Description|
|---------------|----------- |
|fn_STFuzzyEquals|This is a function that is used to determine whether or not two geometries are approximately equal. |
|sp_i_tbl_audit_structures|This stored procedure inserts records into the tbl_audit_structures table at the end of the ETL if they haven't undergone human review.|
|sp_i_tbl_check_structures|This stored procedure checks for the geometric or spatial overlap between an NYC Parks Structure and a DoITT footprint and inserts matches into the tbl_check_structures table.|
|sp_i_tbl_compare_delta_parks|This stored procedure checks for changes in the attributes or geometries between the tbl_parks_structures table with the data in the tbl_delta_structures table. The expectation is that no rows should be different.|
|sp_i_tbl_delta_structures|This stored procedure inserts records into the tbl_delta_structures table when the doitt_id matches between the tbl_parks_structures and tbl_doitt_structures table and the attributes or geometries are different.|
|sp_i_tbl_delta_structures_archive|This stored procedure creates a snapshot of all records from the tbl_delta_structures table.|
|sp_i_tbl_duplicate_review|description|
|sp_i_tbl_overlap_exceptions|description|
|sp_m_tbl_doitt_structures|description|
|sp_m_tbl_parks_structures|description|
|tbl_audit_structures|description|
|tbl_check_structures|description|
|tbl_compare_delta_parks|description|
|tbl_delta_structures|description|
|tbl_delta_structures_archive|description|
|tbl_doitt_structures|description|
|tbl_duplicate_review|description|
|tbl_geosupport_address|description|
|tbl_parks_structures|description|
|tbl_ref_audit_steps|description|