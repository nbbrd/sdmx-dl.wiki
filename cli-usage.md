# CLI usage

All `sdmx-dl` commands produce CSV output and have the following hierarchy:

![Commands mindmap](https://mermaid.ink/svg/eyJjb2RlIjoiZmxvd2NoYXJ0IFREXG4lJXtpbml0OnsnZmxvd2NoYXJ0Jzp7J25vZGVTcGFjaW5nJzogNSwgJ3JhbmtTcGFjaW5nJzogMzAsICdkaWFncmFtUGFkZGluZyc6IDF9fX0lJVxuXG5ye3tzZG14LWRsfX1cbnIgLS0tIGYoW2ZldGNoXSkgLS0tIGRhdGEgJiBtZXRhICYga2V5c1xuciAtLS0gbChbbGlzdF0pIC0tLSBzb3VyY2VzICYgZmxvd3MgJiBjb25jZXB0cyAmIGNvZGVzICYgZmVhdHVyZXMgJiBkcml2ZXJzXG5yIC0tLSBzKFtzZXR1cF0pIC0tLSBjb21wbGV0aW9uICYgbGF1bmNoZXJcbnIgLS0tLSBwaW5nXG5cbmNsYXNzRGVmIGRlZmF1bHQgZmlsbDojZmRmNmUzLGNvbG9yOiM5M2ExYTEsc3Ryb2tlOiM5M2ExYTFcbmxpbmtTdHlsZSBkZWZhdWx0IHN0cm9rZTojOTNhMWExXG5cbmNsYXNzRGVmIGZ4IHN0cm9rZTojZGMzMjJmXG5jbGFzcyBmZXRjaCxkYXRhLG1ldGEsa2V5cyBmeDtcblxuY2xhc3NEZWYgbHggc3Ryb2tlOiM4NTk5MDBcbmNsYXNzIGwsc291cmNlcyxmbG93cyxjb25jZXB0cyxjb2RlcyxmZWF0dXJlcyxkcml2ZXJzIGx4O1xuXG5jbGFzc0RlZiBzeCBzdHJva2U6IzI2OGJkMlxuY2xhc3Mgc2V0dXAsY29tcGxldGlvbixsYXVuY2hlciBzeDtcbiIsIm1lcm1haWQiOnt9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

## `fetch`
Download data.

### `fetch data`
Download observations.  
Example: `sdmx-dl fetch data ECB EXR M.USD+CHF.EUR.SP00.A`  

Output: 
[ 
    [`Key`](./cli-datatypes#key),
    [`TimePeriod`](./cli-datatypes#datetime),
    [`Value`](./cli-datatypes#number)
]

### `fetch meta`
Download metadata.  
Example: `sdmx-dl fetch meta ECB EXR M.USD+CHF.EUR.SP00.A`  

Output: 
[ 
    [`Key`](./cli-datatypes#key),
    [`Concept`](./cli-datatypes#string),
    [`Value`](./cli-datatypes#string)
]

### `fetch keys`
Download series keys.  
Example: `sdmx-dl fetch keys ECB EXR .USD+CHF.EUR.SP00.A`  

Output: 
[ 
    [`Key`](./cli-datatypes#key)
]

## `list`
List structural metadata and resources.

### `list sources`
List data sources.  
Example: `sdmx-dl list sources`  

### `list flows`
List data flows.  
Example: `sdmx-dl list flows ECB`  

### `list concepts`
List data flow concepts.  
Example: `sdmx-dl list concepts ECB EXR`  

### `list codes`
List codes from data flow concept.  
Example: `sdmx-dl list codes ECB EXR FREQ`  

### `list features`
List supported features of a data source.  
Example: `sdmx-dl list features ECB`  

### `list drivers`
List drivers properties.  

## `setup`
Setup sdmx-dl.

### `ping`
Check service availability.  
Example: `sdmx-dl ping ECB`  