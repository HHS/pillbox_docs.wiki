h2. Schema

h3. What actually is a pill?

Labels may contain more than one product, identified in Pillbox by the NDC9.  Products may contain different pills, as in the case of birth control pills.

h3. pillbox schema

`SETID` varchar(64) Uniquely identifies a group of SPL files (drug labels).
`author_type` varchar(32) 
`FILE_NAME` varchar(64) 
`LABEL_EFFECTIVE_TIME` varchar(16) 
`PRODUCT_CODE` varchar(16) 
`NDC9` varchar(9) 
`PART_NUM` smallint(6) 
`MEDICINE_NAME` varchar(255) 
`PART_MEDICINE_NAME` varchar(255) 
`author` varchar(128) 
`SPLIMPRINT` varchar(64) 
`SPLCOLOR` varchar(32) 
`SPLSCORE` int(2) 
`SPLSHAPE` varchar(16) 
`SPLSIZE` decimal(7,2) 
`DEA_SCHEDULE_CODE` varchar(32) 
`SPL_INACTIVE_ING` longtext,
`NO_RXCUI` int(1) 
`RXCUI` varchar(255) 
`RXTTY` varchar(8) 
`RXSTRING` varchar(512) 
`image_id` varchar(255) 
`HAS_IMAGE` int(1) 
`INGREDIENTS` varchar(2048) 
`FROM_SIS` int(1) 
`SPL_INGREDIENTS` varchar(2048) 
`PROD_MEDICINES_PRIKEY` int(10) unsigned 
`DOSAGE_FORM` varchar(10) 
`SPL_STRENGTH` varchar(2048) 
`RXNORM_SOURCE` varchar(10) 
`SPL_ID` int(8) 
`source` varchar(20) 
`document_type` varchar(64) 
`ACTIVE_MOEITY` varchar(1024) 
`MARKETING_ACT_CODE` varchar(16) 
`APPROVAL_CODE` varchar(16) 
`IMAGE_SOURCE` varchar(10)

h3. trade_dress_change_log schema

`SETID` varchar(64) 
`NDC9` varchar(9) 
`PART_NUM` smallint(6) 
`SPLIMPRINT_old` varchar(64) 
`SPLSHAPE_old` varchar(16) 
`SPLCOLOR_old` varchar(32) 
`SPLSIZE_old` decimal(7,2) 
`SPLSCORE_old` int(2) 
`SPLIMPRINT_new` varchar(64) 
`SPLSHAPE_new` varchar(16) 
`SPLCOLOR_new` varchar(32) 
`SPLSIZE_new` decimal(7,2) 
`SPLSCORE_new` int(2) 
`runid` int(11) 
`change_date` date 
`image_id` varchar(255) 
`new_id` varchar(9) 

h3. Color lookup schema

`color_number` int(2) 
`color` varchar(24) 
`SPL_code` varchar(6) 
`hex_value` varchar(6) 

h3. DEA schedule lookup

`DEA_SCHEDULE_CODE` varchar(6) 
`DEA_schedule` varchar(8) 

h3. Shape lookup schema

`shape_number` int(2) 
`shape_type` varchar(24) 
`SPL_code` varchar(6) 
