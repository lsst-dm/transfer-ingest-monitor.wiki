Transfer and Ingest Monitor
======================================

The Transfer and Ingest Monitor (TIM) provides a data transfer and ingest monitoring service for the Vera C. Rubin Observatory Legacy Survey of Space and Time (LSST).

Goals and issues
-----------------------------------

- Sources of truth
  - [NCSA Stable EFD (Engineering Facilities Database)](https://sqr-034.lsst.io/#ncsa-stable-efd) at `lsst-influxdb-efd.ncsa.illinois.edu`
  - DBB Endpoint Manager DB (part of the Consolidated Database)

- Is the method of determining data ingestion sustainable/scalable?

- Time information is unreliable. What are the uncertainties on temporal metrics (data file creation times, transfer times, etc.)

- Data visualization
  - Each instrument creates different numbers and type of files for each data acquisition event. Viewing details about each requires a flexible rendering design on webpages.
  - Incorporate plots of metrics in addition to tables and text visualizations.

- Display transfers that have started and are in progress but have not yet completed.

Links
-----------------------------------

* https://github.com/lsst-dm/observing_monitor
* https://confluence.lsstcorp.org/pages/viewpage.action?spaceKey=~emorganson&title=File+Transfer+and+Ingest+Pages
* https://confluence.lsstcorp.org/display/DM/Data+Transfer+to+the+LDF
* https://dmtn-154.lsst.io/
