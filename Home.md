Transfer and Ingest Monitor
======================================

The Transfer and Ingest Monitor (TIM) provides a data transfer and ingest monitoring service for the Vera C. Rubin Observatory Legacy Survey of Space and Time (LSST). The goal of the monitor is to provide simple, accessible, up to date feedback on file transfer and ingestion and spot problems as they happen. We plan to add new features as appropriate and also monitor new streams as desired, but we also recognize this is a simple tool that could be replaced before operations.

Architecture
---------------------------------

The monitor database and [website](https://lsst-sandbox.ncsa.illinois.edu/transfer-ingest-monitor) are updated by Kubernetes CronJobs on the same cadence as file transfer and ingestion occurs (every 5 minutes). They contain both nightly totals of transferred and ingested files and lists of individual files. Timestamps of file creation, transfer, and ingest times are displayed to help diagnose which processes are broken.

The method for obtaining image data and file transfer and ingest information is as follows:

1. The EFD "camera" table associated with the data source (e.g. `lsst.sal.ATCamera.logevent_endReadout`) is queried for image names.
2. The EFD "archiver" table associated with the data source (e.g. `lsst.sal.ATArchiver.logevent_imageRetrievalForArchiving`) is queried and cross-matched with (1) to get the raft/sensor information necessary to construct the file names based on convention.
3. The consolidated database is queried for information about transferred files and their ingest status into both Gen2 and Gen3 Butler repo destinations. These listings are cross-matched with (2) to acquire the creation times where possible.

The configuration of each data source is specified [in the `values.yaml` file](https://github.com/lsst-dm/transfer-ingest-monitor/blob/master/charts/transfer-ingest-monitor/values.yaml) of the Helm chart defining the deployment. Read more about [Information Sources here](Information-Sources).

Sometimes, there are images listed in the EFD "camera" table that do not appear in the EFD "archiver" table as expected. And sometimes there are transferred files tracked by the consolidated database that do not appear in the EFD "archiver" table as expected. In these cases, the "missing files" are displayed in a separate table on the night-specific monitor pages.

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
