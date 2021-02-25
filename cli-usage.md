# CLI usage

All `sdmx-dl` commands produce CSV output and have the following hierarchy:

![Commands mindmap](./img/commands-mindmap.svg)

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