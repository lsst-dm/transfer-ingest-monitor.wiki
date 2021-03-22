Log
==============================

2020/03/22
---------------------------------------

There is something wrong with the PersistentVolumes (PVs) that use NFS-mounted GPFS volumes. There is also some problem with PVCs upon recreation not rebinding to PVs to which they were previously bound. While this is being investigated and fixed, we are using an `emptyDir` volume to share the output of the monitor script with the NGINX webserver that is serving the results at `https://lsst-lsp-int.ncsa.illinois.edu/transfer-ingest-monitor/auxTel`.

2020/03/19
---------------------------------------

Basic functionality of the `observing_monitor.py` script has been demonstrated, with the output served as a webpage via an `nginx` deployment (see commit https://github.com/lsst-dm/transfer-ingest-monitor/commit/5a4a39424e0fc1b29f44e4c16790ccd7464de542). 

The lack of ingress available on the NTS prevents viewing this webpage outside the cluster, unfortunately, so the best we can do is a curl command as shown below.

Execute the test script in the monitor deployment pod:
```
worker@transfer-ingest-monitor-669bb5d486-rtkm7:~/transfer-ingest-monitor$ bash observing_monitor_test.sh 
+ python3 observing_monitor.py --input_dir /lsstdata/offline/teststand/auxTel/L1Archiver --output /home/worker/public_html/auxTel --first_day=202102015 --gen 3
Inserted or replaced 10647 into FILE_LIST_GEN3.
```

Then view the output webpage using `curl` instead of a web browser:
```
root@transfer-ingest-monitor-nginx-869f9597fc-mbnh2:/# curl http://transfer-ingest-monitor/auxTel/index_gen3.html
<html>
<head>
<style>
table, th, td {
border-collapse: collapse;
font-size: 20pt;
 }
p {font-size: 20pt;
 }
</style>
</head>
<body>
<h1>auxTel Transfer and Ingestion</h1><p>Last updated: 2021-03-19T15:55:36</p>
<h2>Description</h2>
<p>"Nite Obs" is the observing night (tied to UTC-12).<br>
"Last Update" is the most recent UTC time that Nite Obs was checked.<br>
...
```
