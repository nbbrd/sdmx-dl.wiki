# CLI usage

All `sdmx-dl` commands produce CSV output and have the following hierarchy:

![Commands mindmap](https://mermaid.ink/svg/eyJjb2RlIjoiZmxvd2NoYXJ0IFREXG4gICAgcm9vdHt7c2RteC1kbH19XG4gICAgZmV0Y2goW2ZldGNoXSlcbiAgICAgICAgZGF0YVxuICAgICAgICBtZXRhXG4gICAgICAgIGtleXNcbiAgICBsaXN0KFtsaXN0XSlcbiAgICAgICAgc2V0dXBcbiAgICAgICAgc291cmNlc1xuICAgICAgICBmbG93c1xuICAgICAgICBjb25jZXB0c1xuICAgICAgICBjb2Rlc1xuICAgICAgICBmZWF0dXJlc1xuICAgICAgICBkcml2ZXJzXG4gICAgcGluZ1xuICAgIHNldHVwKFtzZXR1cF0pXG4gICAgICAgIGNvbXBsZXRpb25cbiAgICAgICAgbGF1bmNoZXJcblxuICAgIHJvb3QgLS0tIGZldGNoXG4gICAgICAgIGZldGNoIC0tLSBkYXRhXG4gICAgICAgIGZldGNoIC0tLSBtZXRhXG4gICAgICAgIGZldGNoIC0tLSBrZXlzXG4gICAgcm9vdCAtLS0gbGlzdFxuICAgICAgICBsaXN0IC0tLSBzb3VyY2VzXG4gICAgICAgIGxpc3QgLS0tIGZsb3dzXG4gICAgICAgIGxpc3QgLS0tIGNvbmNlcHRzXG4gICAgICAgIGxpc3QgLS0tIGNvZGVzXG4gICAgICAgIGxpc3QgLS0tIGZlYXR1cmVzXG4gICAgICAgIGxpc3QgLS0tIGRyaXZlcnNcbiAgICByb290IC0tLSBzZXR1cFxuICAgICAgICBzZXR1cCAtLS0gY29tcGxldGlvblxuICAgICAgICBzZXR1cCAtLS0gbGF1bmNoZXJcbiAgICByb290IC0tLS0gcGluZ1xuXG4gICAgY2xhc3NEZWYgcm9vdFN0eWxlIHN0cm9rZTojOTNhMWExLGZpbGw6I2ZkZjZlMyxjb2xvcjojOTNhMWExXG4gICAgY2xhc3Mgcm9vdCxwaW5nIHJvb3RTdHlsZVxuXG4gICAgY2xhc3NEZWYgZmV0Y2hTdHlsZSBzdHJva2U6I2RjMzIyZixmaWxsOiNmZGY2ZTMsY29sb3I6IzkzYTFhMVxuICAgIGNsYXNzIGZldGNoLGRhdGEsbWV0YSxrZXlzIGZldGNoU3R5bGU7XG5cbiAgICBjbGFzc0RlZiBsaXN0U3R5bGUgc3Ryb2tlOiM4NTk5MDAsZmlsbDojZmRmNmUzLGNvbG9yOiM5M2ExYTFcbiAgICBjbGFzcyBsaXN0LHNvdXJjZXMsZmxvd3MsY29uY2VwdHMsY29kZXMsZmVhdHVyZXMsZHJpdmVycyBsaXN0U3R5bGU7XG5cbiAgICBjbGFzc0RlZiBzZXR1cFN0eWxlIHN0cm9rZTojMjY4YmQyLGZpbGw6I2ZkZjZlMyxjb2xvcjojOTNhMWExXG4gICAgY2xhc3Mgc2V0dXAsY29tcGxldGlvbixsYXVuY2hlciBzZXR1cFN0eWxlO1xuIiwibWVybWFpZCI6eyJmbG93Y2hhcnQiOnsibm9kZVNwYWNpbmciOjV9fSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)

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