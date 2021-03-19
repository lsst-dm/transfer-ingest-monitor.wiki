Meeting Notes
====================================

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