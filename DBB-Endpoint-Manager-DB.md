DBB Endpoint Manager DB
====================================================

Database connection and basics
------------------------------------------------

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

AuxTel
---------------------------------------------

```
lsstdb1=> \d obs_auxtel_arc_files
                                       Table "dbbbm.obs_auxtel_arc_files"
   Column   |           Type           | Collation | Nullable |                     Default                      
------------+--------------------------+-----------+----------+--------------------------------------------------
 id         | bigint                   |           | not null | nextval('obs_auxtel_arc_files_id_seq'::regclass)
 relpath    | character varying(255)   |           | not null | 
 filename   | character varying(255)   |           | not null | 
 checksum   | character varying(128)   |           | not null | 
 added_on   | timestamp with time zone |           | not null | 
 size_bytes | bigint                   |           | not null | '-1'::integer
Indexes:
    "obs_auxtel_arc_files_pkey" PRIMARY KEY, btree (id)
    "obs_auxtel_arc_files_checksum_filename_key" UNIQUE CONSTRAINT, btree (checksum, filename)
Referenced by:
    TABLE "obs_auxtel_arc_gen2_file_events" CONSTRAINT "obs_auxtel_arc_gen2_file_events_files_id_fkey" FOREIGN KEY (files_id) REFERENCES obs_auxtel_arc_files(id)
    TABLE "obs_auxtel_arc_gen3_file_events" CONSTRAINT "obs_auxtel_arc_gen3_file_events_files_id_fkey" FOREIGN KEY (files_id) REFERENCES obs_auxtel_arc_files(id)
    TABLE "obs_latiss_arc_gen3_file_events" CONSTRAINT "obs_lattis_arc_gen3_file_events_files_id_fkey" FOREIGN KEY (files_id) REFERENCES obs_auxtel_arc_files(id)

lsstdb1=> \d obs_auxtel_arc_gen3_file_events
              Table "dbbbm.obs_auxtel_arc_gen3_file_events"
   Column    |           Type           | Collation | Nullable | Default 
-------------+--------------------------+-----------+----------+---------
 ingest_ver  | character varying(32)    |           |          | 
 start_time  | timestamp with time zone |           | not null | 
 duration    | interval                 |           |          | 
 err_message | text                     |           |          | 
 status      | event                    |           |          | 
 files_id    | bigint                   |           | not null | 
Indexes:
    "obs_auxtel_arc_gen3_file_events_pkey" PRIMARY KEY, btree (files_id, start_time)
Foreign-key constraints:
    "obs_auxtel_arc_gen3_file_events_files_id_fkey" FOREIGN KEY (files_id) REFERENCES obs_auxtel_arc_files(id)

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

Extract file information from multiple tables:
```
lsstdb1=> select relpath,filename,added_on from obs_auxtel_arc_files limit 5;
  relpath   |             filename             |           added_on            
------------+----------------------------------+-------------------------------
 2021-02-02 | AT_O_20210202_000011-R00S00.fits | 2021-02-02 06:05:39.532085-06
 2021-02-02 | AT_O_20210202_000012-R00S00.fits | 2021-02-02 06:06:09.757012-06
 2021-02-02 | AT_O_20210202_000013-R00S00.fits | 2021-02-02 06:06:44.983658-06
 2021-02-02 | AT_O_20210202_000014-R00S00.fits | 2021-02-02 06:07:19.215105-06
 2021-02-02 | AT_O_20210202_000015-R00S00.fits | 2021-02-02 06:07:58.442813-06
(5 rows)

lsstdb1=> select start_time,duration,status from obs_auxtel_arc_gen3_file_events limit 5;
          start_time           | duration | status  
-------------------------------+----------+---------
 2021-01-14 19:40:47.190426-06 |          | UNTRIED
 2021-01-14 19:40:47.191476-06 |          | UNTRIED
 2021-01-14 19:40:47.191507-06 |          | UNTRIED
 2021-01-14 19:40:47.202524-06 |          | PENDING
 2021-01-14 19:40:47.202599-06 |          | PENDING
(5 rows)

lsstdb1=> select f.relpath,f.filename,f.added_on,e.start_time,e.status from obs_auxtel_arc_files f left join obs_auxtel_arc_gen3_file_events e on f.id = e.files_id limit 5;
  relpath   |             filename              |           added_on            |          start_time           | status  
------------+-----------------------------------+-------------------------------+-------------------------------+---------
 2020-10-30 | AT_O_20201030_000004--R00S00.fits | 2021-01-12 11:08:24.6836-06   | 2021-01-14 19:40:47.190426-06 | UNTRIED
 2020-10-30 | AT_O_20201030_000004--R00S00.fits | 2021-01-12 11:08:24.6836-06   | 2021-01-14 19:40:47.202634-06 | PENDING
 2020-10-30 | AT_O_20201030_000004--R00S00.fits | 2021-01-12 11:08:24.6836-06   | 2021-01-14 19:40:54.645013-06 | SUCCESS
 2020-10-30 | AT_O_20201030_000006--R00S00.fits | 2021-01-12 11:08:24.840463-06 | 2021-01-14 19:40:47.191476-06 | UNTRIED
 2020-10-30 | AT_O_20201030_000006--R00S00.fits | 2021-01-12 11:08:24.840463-06 | 2021-01-14 19:40:47.202599-06 | PENDING
(5 rows)
```