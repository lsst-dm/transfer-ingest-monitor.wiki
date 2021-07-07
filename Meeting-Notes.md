Meeting Notes
====================================

2021/07/07 Meeting
------------------------------------

Steve provided lots of useful information about what information we should use from the EFD tables, as well as clear explanations of the differences between the CCS and Archiver readout systems.


2021/06/21 Meeting
------------------------------------

- Info gathering algorithm: Instead of using the `imageInOODS` table, use at the additional description and status code columns in `logevent_imageRetrievalForArchiving` 
- Although we have the potential option to periodically copy a snapshot of the handoff manager SQLite database file, it is not trivial work to set up, and so for now we will use the sources at our disposal.
- Since we do not have as much source information about the CCS data sources, separate these from Archiver sources on the monitor webpage and ensure it is understood that the CCS information is less complete. Consider dropping CCS source reporting entirely. This also bypasses for now the C-controller and O-controller related issues.

2020/03/22 Meeting
------------------------------------

Instrument data sources (ordered by descending priority):

* AuxTel (summit)
  * Archiver
* ComCam (base)
  * CCS
  * Archiver
* BOT (SLAC)
* AuxTel_NCSA (test stand)
* ComCam_NCSA (test stand)

- Desired metrics:
  - [ ] Data file creation time (at originating instrument)
  - [ ] Transfer start
  - [x] Transfer complete
  - [x] Transfer recorded/ingested

The highest priority data sources for which we want all pieces of information are the four AuxTel and ComCam sources. The file creation times and transfer start times should be supplied by the EFD and the DBB Handoff Manager, respectively.

We do not necessarily need transfer time metrics for BOT.

Action items:

- **Andrew**: The website served from the Integration cluster (https://lsst-lsp-int.ncsa.illinois.edu) is not accessible outside NCSAnet. Investigate alternative k8s clusters.
- **Eric**: Investigate options for obtaining the remaining metrics. Use the EFD Python client as described below in the **2020/03/19 Meeting** notes.


2020/03/19 Meeting
------------------------------------

Angelo was very helpful in providing information about how to access the EFD. His recommendation is to deploy TIM on the [NCSA Integration k8s cluster](https://sqr-034.lsst.io/#ncsa-integration-efd), from which we can query the [production/stable EFD InfuxDB API](https://lsst-influxdb-efd.ncsa.illinois.edu) using the [EFD Python client](https://efd-client.lsst.io/). Examples of how to use this Python package are [found in the lsst-sqre/notebook-demo repo](https://github.com/lsst-sqre/notebook-demo/tree/master/efd_examples).

We can use the [Chronograf web interface](https://lsst-chronograf-efd.ncsa.illinois.edu) to browse the data in the EFD as we develop the queries necessary for the monitoring system. The [Hearbeats](https://lsst-chronograf-efd.ncsa.illinois.edu/sources/1/dashboards/52?refresh=Paused&lower=now%28%29%20-%2015m) dashboard displays what subsystems data are being transferred.

Action items:

- Get access to the NCSA Integration cluster and migrate the TIM deployment there. 

2020/03/18 Meeting
------------------------------------

The information sources required for the data monitor are:

  - Primary source: 
    - DBB Endpoint Manager DB (ingestion information and file details)
  - Additional sources:
    - Copy of EFD at NCSA 
    - DBB Handoff Manager DB (has some file transfer info)

More questions to answer:

  - Does the EFD have information about file transfers to NCSA/USDF?
  - What is the fidelity/lag of the EFD copy? 
  - How do you query the EFD?
  
Action items:

  - Find a k8s cluster with network access to the DBB Endpoint Manager DB and deploy the data monitor to demonstrate existing functionality.

2020/03/16 Meeting
------------------------------------

The information sources required for the data monitor are:

  - Copy of EFD at NCSA
  - DBBM (postgres db)
  - Currently there are some LSST GPFS volumes that are read, but this info can be added to the DBBM and queried there instead.

We want to move the system to Kubernetes for continued development. The Rubin Science Platform k8s cluster is a candidate. Questions to answer:

  - Can the DBBM and EFD@NCSA be accessed from the RSP?
  - Can webpages deployed on RSP be publicly visible?
  - What GPFS volumes need to be accessed and are they mountable on RSP deployments?
