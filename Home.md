# sdmx-dl - download SDMX data

[![Download](https://img.shields.io/github/release/nbbrd/sdmx-dl.svg)](https://github.com/nbbrd/sdmx-dl/releases/latest)  

![](./img/sdmx_logo.png)

_Note that sdmx-dl is still in heavy development and might change a lot between versions, so you shouldn't use it in production._

## What is sdmx-dl?

[SDMX](https://sdmx.org/?page_id=3425) is a standard for exchanging statistical data and [sdmx-dl](https://github.com/nbbrd/sdmx-dl) is a tool to download that data.

This project has two parts:
- [a command-line tool](./cli-overview) that allows to easily browse and download data
- [a Java library](./api-overview) that can be incorporated into other projects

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

## Acknowledgement & licence

This project is licenced as [EUPL-1.2](https://joinup.ec.europa.eu/page/eupl-text-11-12) and uses the following open-source libraries:
- https://github.com/amattioc/SDMX (EUPL-1.2)
- https://github.com/remkop/picocli (Apache-2.0)
- https://github.com/Hakky54/sslcontext-kickstart (Apache-2.0)
- https://github.com/EsotericSoftware/kryo (BSD-3-Clause)
- https://github.com/Tuupertunut/PowerShellLibJava (MIT)
