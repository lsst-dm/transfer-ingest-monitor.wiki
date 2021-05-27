Transfer and Ingest Monitor
======================================

The Transfer and Ingest Monitor (TIM) provides a data transfer and ingest monitoring service for the Vera C. Rubin Observatory Legacy Survey of Space and Time (LSST). The goal of the monitor is to provide simple, accessible, up to date feedback on file transfer and ingestion and spot problems as they happen. We plan to add new features as appropriate and also monitor new streams as desired, but we also recognize this is a simple tool that could be replaced before operations.

The monitor database and [website](https://lsst-sandbox.ncsa.illinois.edu/transfer-ingest-monitor) are updated by Kubernetes CronJobs on the same cadence as file transfer and ingestion occurs (every 5 minutes). They contain both nightly totals of transferred and ingested files and lists of individual files. Timestamps of file creation, transfer, and ingest times are displayed to help diagnose which processes are broken.

There are two methods employed to gather information referred to as gen2 and gen3 (**TODO**: add details of information gathering technique.)

- Sources of truth
  - [NCSA Stable EFD (Engineering Facilities Database)](https://sqr-034.lsst.io/#ncsa-stable-efd) at `lsst-influxdb-efd.ncsa.illinois.edu`
  - DBB Endpoint Manager DB (part of the Consolidated Database)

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
