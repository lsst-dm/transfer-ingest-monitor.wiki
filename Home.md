Transfer and Ingest Monitor
======================================

The Transfer and Ingest Monitor (TIM) provides a data transfer and ingest monitoring service for the Vera C. Rubin Observatory Legacy Survey of Space and Time (LSST).

The goal of the monitor is to provide simple, accessible, up to date feedback on file transfer and ingestion and spot problems as they happen. We plan to add new features (e.g. file creation at summit and file processing at NCSA) as appropriate and also monitor new streams as desired. But we also recognize this is a simple tool that could be replaced before operations.

The monitor webpages are updated by Kubernetes CronJobs on the same cadence as file transfer and ingestion occurs (every 5 minutes). They contain both nightly totals of transferred and ingested files and lists of individual files. Timestamps of file creation, transfer, and ingest times are displayed to help diagnose which processes are broken.

There are two methods employed to gather information referred to as gen2 and gen3 (**TODO**: add details of information gathering technique.)

- Sources of truth
  - [NCSA Stable EFD (Engineering Facilities Database)](https://sqr-034.lsst.io/#ncsa-stable-efd) at `lsst-influxdb-efd.ncsa.illinois.edu`
  - DBB Endpoint Manager DB (part of the Consolidated Database)

Issues and Tasks
-----------------------------------

Bugs and development tasks are captured in the GitHub repository issues: https://github.com/lsst-dm/transfer-ingest-monitor/issues

Links
-----------------------------------

* https://confluence.lsstcorp.org/pages/viewpage.action?spaceKey=~emorganson&title=File+Transfer+and+Ingest+Pages
* https://confluence.lsstcorp.org/display/DM/Data+Transfer+to+the+LDF
* https://dmtn-154.lsst.io/
