Connect to the postgres DB:

```
$ psql \
    --host=lsst-pg-prod1.ncsa.illinois.edu \
    --username=svclsstdbdbbbm \
    --dbname=lsstdb1
    
psql (13.2 (Debian 13.2-1.pgdg100+1), server 12.6)
SSL connection (protocol: TLSv1.2, cipher: ECDHE-RSA-AES256-GCM-SHA384, bits: 256, compression: off)
Type "help" for help.

lsstdb1=> select filename,size_bytes from nts_auxtel_files limit 3;
             filename              | size_bytes 
-----------------------------------+------------
 AT_O_20200325_000002--R00S00.fits |   75582720
 AT_O_20200325_000003--R00S00.fits |   75582720
 AT_O_20200325_000001--R00S00.fits |   75582720
(3 rows)

```

List the tables:

```
lsstdb1=> \dt 
                         List of relations
 Schema |              Name               | Type  |     Owner      
--------+---------------------------------+-------+----------------
 dbbbm  | nts_auxtel_files                | table | svclsstdbdbbbm
 dbbbm  | nts_auxtel_gen2_file_events     | table | svclsstdbdbbbm
 dbbbm  | nts_auxtel_gen3_file_events     | table | svclsstdbdbbbm
 dbbbm  | nts_comcam_files                | table | svclsstdbdbbbm
 dbbbm  | nts_comcam_gen2_file_events     | table | svclsstdbdbbbm
 dbbbm  | nts_comcam_gen3_file_events     | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_arc_files            | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_arc_gen2_file_events | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_arc_gen3_file_events | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_ccs_files            | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_ccs_gen2_file_events | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_ccs_gen3_file_events | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_arc_files            | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_arc_gen2_file_events | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_arc_gen3_file_events | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_ccs_files            | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_ccs_gen2_file_events | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_ccs_gen3_file_events | table | svclsstdbdbbbm
 dbbbm  | slac_bot_files                  | table | svclsstdbdbbbm
 dbbbm  | slac_bot_gen2_file_events       | table | svclsstdbdbbbm
 dbbbm  | slac_bot_gen3_file_events       | table | svclsstdbdbbbm
(21 rows)
```

Describe the schema of a table:
```
lsstdb1=> \d nts_comcam_files
                                       Table "dbbbm.nts_comcam_files"
   Column   |           Type           | Collation | Nullable |                   Default                    
------------+--------------------------+-----------+----------+----------------------------------------------
 id         | bigint                   |           | not null | nextval('nts_comcam_files_id_seq'::regclass)
 relpath    | character varying(255)   |           | not null | 
 filename   | character varying(255)   |           | not null | 
 checksum   | character varying(128)   |           | not null | 
 added_on   | timestamp with time zone |           | not null | 
 size_bytes | bigint                   |           | not null | '-1'::integer
Indexes:
    "nts_comcam_files_pkey" PRIMARY KEY, btree (id)
    "nts_comcam_files_checksum_filename_key" UNIQUE CONSTRAINT, btree (checksum, filename)
Referenced by:
    TABLE "nts_comcam_gen2_file_events" CONSTRAINT "nts_comcam_gen2_file_events_files_id_fkey" FOREIGN KEY (files_id) REFERENCES nts_comcam_files(id)
    TABLE "nts_comcam_gen3_file_events" CONSTRAINT "nts_comcam_gen3_file_events_files_id_fkey" FOREIGN KEY (files_id) REFERENCES nts_comcam_files(id)

```

Describe the schema of multiple tables:
```
lsstdb1=> SELECT 
   table_name, 
   column_name, 
   data_type 
FROM 
   information_schema.columns
WHERE 
   table_name LIKE 'nts_%_files';
    table_name    | column_name |        data_type         
------------------+-------------+--------------------------
 nts_auxtel_files | id          | bigint
 nts_auxtel_files | relpath     | character varying
 nts_auxtel_files | filename    | character varying
 nts_auxtel_files | checksum    | character varying
 nts_auxtel_files | added_on    | timestamp with time zone
 nts_auxtel_files | size_bytes  | bigint
 nts_comcam_files | id          | bigint
 nts_comcam_files | relpath     | character varying
 nts_comcam_files | filename    | character varying
 nts_comcam_files | checksum    | character varying
 nts_comcam_files | added_on    | timestamp with time zone
 nts_comcam_files | size_bytes  | bigint
```
