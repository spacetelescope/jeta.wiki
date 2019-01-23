JWST Engineering Telemetry Archive
==================================

Overview
--------
jSka is the runtime environment which the jSka suite of anomaly analysis tools operate within. The environment also include a variety of ubiquitous Python Data Science Tools (numpy, Pandas, matplotlib ... etc.) and both jSka as well as the associated tools were created using Python 3. The jSka-specific package available in the 2018.1.0.0 version of the jSka environment is the JWST Engineering Telemetry Archive (JETA) package.

```jeta``` is responsible for ingesting Engineering Telemetry data into the archive. It is also the main interface for fetching data out of the archive or otherwise
interacting with archive.