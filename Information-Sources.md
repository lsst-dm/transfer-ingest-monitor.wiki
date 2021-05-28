Sources of information
====================================================

- Original file creation times
  - AuxTel, ComCam:
    - NCSA Stable EFD
      `https://lsst-influxdb-efd.ncsa.illinois.edu`
  - others:
    - UNKNOWN

- Transfer times and durations from Handoff Manager to Endpoint Manager
  - AuxTel:
    - Handoff Manager DB: `atarchiver.cp.lsst.org`
  - ComCam:
    - Handoff Manager DB: `comcam-arctl01.cp.lsst.org`
  - others:
    - Not applicable
    
- File ingest times and durations
  - all:
    - Consolidated database:`lsst-pg-prod1.ncsa.illinois.edu`

DBB Handoff Manager DB
====================================================

For efficiency reasons, the handoff manager transfers file in batches. Here's how the table for capturing various batch metrics looks like:
```
                         Table "auxtel.transfer_batches"
       Column        |           Type           | Collation | Nullable | Default 
---------------------+--------------------------+-----------+----------+---------
 id                  | integer                  |           | not null | 
 pre_start_time      | timestamp with time zone |           | not null | 
 pre_duration        | timestamp with time zone |           | not null | 
 trans_start_time    | timestamp with time zone |           |          | 
 trans_duration      | timestamp with time zone |           |          | 
 post_start_time     | timestamp with time zone |           |          | 
 post_duration       | timestamp with time zone |           |          | 
 size_bytes          | integer                  |           |          | 
 rate_mbytes_per_sec | numeric                  |           |          | 
 status              | integer                  |           | not null | 
 err_msg             | text                     |           |          | 
```

Batches vary in size, but you can easily find out how many files was transferred in a given batch.
- `pre_` columns show beginning and duration of any actions that needed to be performed on the remote/endpoint site prior to transfer itself (e.g. creation of the required subdirectory)
- `trans_` columns show the beginning and duration of transfer.
- `post_` columns show the beginning and duration of any action that needed to be performed after a batch was transferred (e.g. moving files from the staging area to the storage area).
- `size_bytes` is the size of the batch
- `rate_` is the transfer rate in MB/s
- `status` is the exist status of the last command executed on the remote/endpoint site (0 if everything went fine, non-zero otherwise)
- `err_msg` is the error (if any) of the last command executed on the remote/endpoint site.

DBB Endpoint Manager DB
====================================================

Database connection and basics
------------------------------------------------

Connect to the postgres DB:

```
$ psql \
    --host=lsst-pg-prod1.ncsa.illinois.edu \
    --username=svclsstdb1ro \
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

You may need to first set the path to `dbbbm` before seeing tables:

```
lsstdb1=> SET search_path TO dbbbm;
SET
```

List the tables:

```
lsstdb1=> \dt?
                          List of relations
 Schema |               Name                | Type  |     Owner      
--------+-----------------------------------+-------+----------------
 dbbbm  | nts_auxtel_files                  | table | svclsstdbdbbbm
 dbbbm  | nts_auxtel_gen2_file_events       | table | svclsstdbdbbbm
 dbbbm  | nts_auxtel_gen3_file_events       | table | svclsstdbdbbbm
 dbbbm  | nts_comcam_files                  | table | svclsstdbdbbbm
 dbbbm  | nts_comcam_gen2_file_events       | table | svclsstdbdbbbm
 dbbbm  | nts_comcam_gen3_file_events       | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_arc_files              | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_arc_gen2_file_events   | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_arc_gen3_file_events   | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_ccs_files              | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_ccs_gen2_file_events   | table | svclsstdbdbbbm
 dbbbm  | obs_auxtel_ccs_gen3_file_events   | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_arc_files              | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_arc_gen2_file_events   | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_arc_gen3_file_events   | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_ccs_files              | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_ccs_gen2_file_events   | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_ccs_o_gen3_file_events | table | svclsstdbdbbbm
 dbbbm  | obs_comcam_ccs_c_gen3_file_events | table | svclsstdbdbbbm
 dbbbm  | obs_latiss_arc_gen3_file_events   | table | svclsstdbdbbbm
 dbbbm  | slac_bot_files                    | table | svclsstdbdbbbm
 dbbbm  | slac_bot_gen2_file_events         | table | svclsstdbdbbbm
 dbbbm  | slac_bot_gen3_file_events         | table | svclsstdbdbbbm
(23 rows)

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

Examples of AuxTel table records:

```

lsstdb1=> select * from obs_auxtel_ccs_files order by added_on desc limit 2;
-[ RECORD 1 ]--------------------------------------------------------------------------------------------------------------------------------
id         | 5259
relpath    | mcm/20191119
filename   | AT_O_20191119_000001.fits
checksum   | 7f133d7d4854eb9547965d68bbb53ec06f39b8cb9514393ccfb898946a4bde0cedb2f2a25fdbb893a8d2765991453f07dd503c4838ae9435efcc6f1747e922fb
added_on   | 2021-03-22 13:21:58.173252-05
size_bytes | 75677760
-[ RECORD 2 ]--------------------------------------------------------------------------------------------------------------------------------
id         | 5258
relpath    | mcm/20190309
filename   | AT_O_20190309_000003.fits
checksum   | bbb21ba433e4023ac2b07ebf0c2d64c0dba3506bc8a2143f75c4bea31e365e2f07cd4b1b5d2de2aae789814f7112558ca8cf079cbc265571e64440b471c5a4bc
added_on   | 2021-03-22 13:21:57.852902-05
size_bytes | 75677760


lsstdb1=> select * from obs_auxtel_ccs_gen3_file_events limit 2;
-[ RECORD 1 ]---------------------------
ingest_ver  | 
start_time  | 2021-03-22 13:48:12.965-05
duration    | 
err_message | 
status      | DEFERRED
files_id    | 1
-[ RECORD 2 ]---------------------------
ingest_ver  | 
start_time  | 2021-03-22 13:48:12.965-05
duration    | 
err_message | 
status      | DEFERRED
files_id    | 2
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

Schema description:

- `id` is a unique integer file number (starting at 1 or 0 for the first file),
- `relpath` is the path relative to the storage directory (generally a directory in date format like 2021-03-12)
- `filename` is the filename
- `checksum` is the checksum from the file transfer
- `added_on` is a time point when the manager created the database record for a given file; a "discovery time" if you will. Generally, it may have little in common with any of the file timestamps.
- `size_bytes` is file size
- `ingest_ver` is a software version
- `start_time` is the time point when an event started. Usually, there are three events for each file:
    1. file was added to the "waiting list", status UNTRIED;
    2. file was selected for ingestion, status: PENDING;
    3. ingest attempt was made, status can be either SUCCESS, FAILURE, or UNKNOWN.
    Each event is timed individually.
- `status` is the result of ingest attempt (we want SUCCESS)
- `duration` is how long the ingestion took (usually negligible)
- `err_message` only exists for failures
- `files_id` matches the id from the previous


NCSA Stable EFD
====================================================

We can query the [production/stable EFD InfuxDB API](https://lsst-influxdb-efd.ncsa.illinois.edu) using the [EFD Python client](https://efd-client.lsst.io/). Examples of how to use this Python package are [found in the lsst-sqre/notebook-demo repo](https://github.com/lsst-sqre/notebook-demo/tree/master/efd_examples).

We can use the [Chronograf web interface](https://lsst-chronograf-efd.ncsa.illinois.edu) to browse the data in the EFD as we develop the queries necessary for the monitoring system. The [Hearbeats](https://lsst-chronograf-efd.ncsa.illinois.edu/sources/1/dashboards/52?refresh=Paused&lower=now%28%29%20-%2015m) dashboard displays what subsystems data are being transferred.
