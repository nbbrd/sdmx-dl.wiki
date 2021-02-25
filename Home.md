# About

SDMX is a standard for exchanging statistical data.  
**sdmx-dl** is a tool to download data from remote SDMX servers.

This project has two parts:
- [a Java library](./api-overview)
- [a command line program](./cli-overview)

## Why sdmx-dl?

SDMX is a standard but has the following issues:
- Slightly different interpretation from each providers
- Incomplete; doesn’t cover some technical details
- No native support in mainstream applications (Excel, RStudio, …)

## Goals & features
- Provides easy and reliable **data retrieval**
- Allows **data discovery** and **automation**
- Corrects deviations from the standard
- Takes care of technical difficulties
- Is designed to be integrated into other applications
