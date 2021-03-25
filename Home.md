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

Links
-----------------------------------

* https://github.com/lsst-dm/observing_monitor
* https://confluence.lsstcorp.org/pages/viewpage.action?spaceKey=~emorganson&title=File+Transfer+and+Ingest+Pages
* https://confluence.lsstcorp.org/display/DM/Data+Transfer+to+the+LDF
* https://dmtn-154.lsst.io/

Sources of information
-----------------------------------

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
    - Consolidated database
      `lsst-pg-prod1.ncsa.illinois.edu`