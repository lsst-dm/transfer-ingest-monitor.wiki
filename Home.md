Transfer and Ingest Monitor
======================================

The Transfer and Ingest Monitor (TIM) provides a data transfer and ingest monitoring service for the Vera C. Rubin Observatory Legacy Survey of Space and Time (LSST).

Goals and issues
-----------------------------------

- Sources of truth
  - EFD (Engineering Facilities Database) should have a record of observations occurring and should now be replicated to NCSA with a low latency (reportedly it is seconds) it should be possible to use the EFD as a source of truth for observations being made.
  - DBBM

- Is the method of determining data ingestion sustainable/scalable?

- Time information is unreliable. What are the uncertainties on temporal metrics (data file creation times, transfer times, etc.)

- Data visualization
  - Each instrument creates different numbers and type of files for each data acquisition event. Viewing details about each requires a flexible rendering design on webpages.
  - Incorporate plots of metrics in addition to tables and text visualizations.

Links
-----------------------------------

* https://github.com/lsst-dm/observing_monitor
* https://confluence.lsstcorp.org/pages/viewpage.action?spaceKey=~emorganson&title=File+Transfer+and+Ingest+Pages
* https://confluence.lsstcorp.org/display/DM/Data+Transfer+to+the+LDF
* https://dmtn-154.lsst.io/
