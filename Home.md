Transfer and Ingest Monitor
======================================

The Transfer and Ingest Monitor (TIM) provides a data transfer and ingest monitoring service for the Vera C. Rubin Observatory Legacy Survey of Space and Time (LSST). The goal of the monitor is to provide simple, accessible, up to date feedback on file transfer and ingestion and spot problems as they happen. We plan to add new features as appropriate and also monitor new streams as desired, but we also recognize this is a simple tool that could be replaced before operations.

Sources of truth
---------------------------------

The Archiver (Arc) and Camera Control System (CCS) are two separate services that independently readout the data acquisition instruments (e.g. ComCam, AuxTel). Technically it is the Forwarder that does the actual readout for the Arc system. The EFD tables associated with each readout system are:
```
- CCS: `ATCamera`  , `CCCamera`
- Arc: `ATArchiver`, `CCArchiver`
```
where the assumed prefix is `"efd"."autogen"."lsst.sal.` The CCS reads the entire device without recording information about the  rafts and sensors involved, while the Arc records this information.

The source of truth for what image data has been acquired by an instrument depends on the readout service. The relevant EFD tables are:
```
- CCS: `logevent_endReadout`
- Arc: `logevent_imageRetrievalForArchiving`
```
Because the CCS does not record the raft/sensor information, there is no way to determine the associated filenames of the image data files. Instead, we can only determine the image name from the `imageName` column and its creation time from the `timestampEndOfReadout` column.

In constrast to the CCS, the Arc table provides enough information to construct the filename based on the naming convention `{obsid}-R{raft}S{sensor}.fits` where the `obsid` is the analog to `imageName` in the CCS table above, and `raft` and `sensor` are other columns in the Arc table. Unlike the CCS table, however, there is no direct recording of the creation time of the images; instead we can use the `private_rcvStamp` column as a close approximation of the actual data acquisition time.

In both cases - Arc and CCS - we do not have access to the transfer queue on the Handoff Manager side. This presents a significant challenge to monitoring the flow of data from acquisition at the source instrument to ingest into the Butler repo at the data facility, especially in the case of the CCS. In the CCS case, since we only know the image name (e.g. `CC_O_20210514_000009`), when the Consolidated DB query lists a transferred file with name like `CC_O_20210514_000009_R22_S20.fits`, we do not know if there are other FITS files from the same image but from different rafts/sensors that were not transferred. Conversely, if we see an image name like `CC_O_20210514_000009` from the CCS EFD table but see no transferred files with that base name, it is unknown whether any FITS files were even added to the transfer queue on the Handoff Manager side.

Architecture
---------------------------------

The monitor database and [website](https://lsst-sandbox.ncsa.illinois.edu/transfer-ingest-monitor) are updated by Kubernetes CronJobs. They contain both nightly totals of transferred and ingested files and lists of individual files. Timestamps of file creation, transfer, and ingest times are displayed to help diagnose which processes are broken.

The method for obtaining image data and file transfer and ingest information is as follows:

1. The EFD table relevant to the data source (see sources of truth above) is queried to obtain image metadata.
2. The consolidated database is queried for information about transferred files and their ingest status into both Gen2 and Gen3 Butler repo destinations. These listings are cross-matched with (2) to acquire the creation times where possible.

The configuration of each data source is specified [in the `values.yaml` file](https://github.com/lsst-dm/transfer-ingest-monitor/blob/master/charts/transfer-ingest-monitor/values.yaml) of the Helm chart defining the deployment. Read more about [Information Sources here](Information-Sources).

Sometimes, there are images listed in the EFD tables that do not appear in the consolidated database, and sometimes there are transferred files tracked by the consolidated database that do not appear in the EFD table. In these cases, the "missing files" are displayed in a separate table on the night-specific monitor pages.

Deployment
-----------------------------------

The TIM is deployed on multiple Kubernetes clusters. See [Kubernetes Deployment](Kubernetes-Deployment) for more details.

Issues and Tasks
-----------------------------------

Bugs and development tasks are captured in the GitHub repository issues: https://github.com/lsst-dm/transfer-ingest-monitor/issues

Links to additional documentation
-----------------------------------

- LSST Confluence:
  - [File Transfer and Ingest Pages](https://confluence.lsstcorp.org/pages/viewpage.action?spaceKey=~emorganson&title=File+Transfer+and+Ingest+Pages)
  - [Data Transfer to the LDF](https://confluence.lsstcorp.org/display/DM/Data+Transfer+to+the+LDF)
- [Production location for teststand data](https://community.lsst.org/t/production-location-for-teststand-data/3775)
- [DMTN-154: DBB Buffer Managers](https://dmtn-154.lsst.io/)
- [DMTN-167: Policies and Conventions for Organizing Gen3 Data Repositories](https://dmtn-167.lsst.io/v/DM-27147/index.html)
- [SQR-034: EFD Operations](https://sqr-034.lsst.io)
