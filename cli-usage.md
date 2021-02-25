# CLI usage

All `sdmx-dl` commands produce CSV output and have the following hierarchy:

![Commands mindmap](https://mermaid.ink/svg/eyJjb2RlIjoiZmxvd2NoYXJ0IFREXG4lJXtpbml0OnsnZmxvd2NoYXJ0Jzp7J25vZGVTcGFjaW5nJzogNSwgJ3JhbmtTcGFjaW5nJzogMzAsICdkaWFncmFtUGFkZGluZyc6IDF9fX0lJVxuXG5ye3tzZG14LWRsfX1cbnIgLS0tIGYoW2ZldGNoXSkgLS0tIGRhdGEgJiBtZXRhICYga2V5c1xuciAtLS0gbChbbGlzdF0pIC0tLSBzb3VyY2VzICYgZmxvd3MgJiBjb25jZXB0cyAmIGNvZGVzICYgZmVhdHVyZXMgJiBkcml2ZXJzXG5yIC0tLSBzKFtzZXR1cF0pIC0tLSBjb21wbGV0aW9uICYgbGF1bmNoZXJcbnIgLS0tLSBwaW5nXG5cbmNsYXNzRGVmIGRlZmF1bHQgZmlsbDojZmRmNmUzLGNvbG9yOiM5M2ExYTEsc3Ryb2tlOiM5M2ExYTFcbmxpbmtTdHlsZSBkZWZhdWx0IHN0cm9rZTojOTNhMWExXG5cbmNsYXNzRGVmIGZ4IHN0cm9rZTojZGMzMjJmXG5jbGFzcyBmLGRhdGEsbWV0YSxrZXlzIGZ4O1xuXG5jbGFzc0RlZiBseCBzdHJva2U6Izg1OTkwMFxuY2xhc3MgbCxzb3VyY2VzLGZsb3dzLGNvbmNlcHRzLGNvZGVzLGZlYXR1cmVzLGRyaXZlcnMgbHg7XG5cbmNsYXNzRGVmIHN4IHN0cm9rZTojMjY4YmQyXG5jbGFzcyBzLGNvbXBsZXRpb24sbGF1bmNoZXIscGluZyBzeDtcbiIsIm1lcm1haWQiOnt9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

<a id="fetch"/>![fetch](https://img.shields.io/badge/fetch--dc322f?style=flat-square)

Download data.

<a id="fetch-data"/>![fetch data](https://img.shields.io/badge/fetch-data-dc322f?style=flat-square)

Download observations.  
Example: `sdmx-dl fetch data ECB EXR M.USD+CHF.EUR.SP00.A`  

Output: 
[ 
    [`Key`](./cli-datatypes#key),
    [`TimePeriod`](./cli-datatypes#datetime),
    [`Value`](./cli-datatypes#number)
]

<a id="fetch-meta"/>![fetch meta](https://img.shields.io/badge/fetch-meta-dc322f?style=flat-square)

Download metadata.  
Example: `sdmx-dl fetch meta ECB EXR M.USD+CHF.EUR.SP00.A`  

Output: 
[ 
    [`Key`](./cli-datatypes#key),
    [`Concept`](./cli-datatypes#string),
    [`Value`](./cli-datatypes#string)
]

<a id="fetch-keys"/>![fetch keys](https://img.shields.io/badge/fetch-keys-dc322f?style=flat-square)

Download series keys.  
Example: `sdmx-dl fetch keys ECB EXR .USD+CHF.EUR.SP00.A`  

Output: 
[ 
    [`Key`](./cli-datatypes#key)
]

<a id="list"/>![list](https://img.shields.io/badge/list--859900?style=flat-square)

List structural metadata and resources.

<a id="list-sources"/>![list sources](https://img.shields.io/badge/list-sources-859900?style=flat-square)

List data sources.  
Example: `sdmx-dl list sources`  

<a id="list-flows"/>![list flows](https://img.shields.io/badge/list-flows-859900?style=flat-square)

List data flows.  
Example: `sdmx-dl list flows ECB`  

<a id="list-concepts"/>![list concepts](https://img.shields.io/badge/list-concepts-859900?style=flat-square)

List data flow concepts.  
Example: `sdmx-dl list concepts ECB EXR`  

<a id="list-codes"/>![list codes](https://img.shields.io/badge/list-codes-859900?style=flat-square)

List codes from data flow concept.  
Example: `sdmx-dl list codes ECB EXR FREQ`  

<a id="list-features"/>![list features](https://img.shields.io/badge/list-features-859900?style=flat-square)

List supported features of a data source.  
Example: `sdmx-dl list features ECB`  

<a id="list-drivers"/>![list drivers](https://img.shields.io/badge/list-drivers-859900?style=flat-square)

List drivers properties.  

<a id="setup"/>![setup](https://img.shields.io/badge/setup--268bd2?style=flat-square)

Setup sdmx-dl.

<a id="ping"/>![ping](https://img.shields.io/badge/ping--268bd2?style=flat-square)

Check service availability.  
Example: `sdmx-dl ping ECB`  