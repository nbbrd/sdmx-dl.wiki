# CLI usage

All `sdmx-dl` commands produce CSV output and have the following hierarchy:

![Commands mindmap](./img/commands-mindmap.png)

## `fetch` command
Download data.

### `data` command
Download observations.  
Example: `sdmx-dl fetch data ECB EXR M.USD+CHF.EUR.SP00.A`  
Output: `Key`(string),`TimePeriod`(datetime),`Value`(number)

### `meta` command
Download metadata.  
Example: `sdmx-dl fetch meta ECB EXR M.USD+CHF.EUR.SP00.A`  
Output: `Key`(string),`Concept`(string),`Value`(string)

### `keys` command
Download series keys.  
Example: `sdmx-dl fetch keys ECB EXR .USD+CHF.EUR.SP00.A`  
Output: `Key`(string)

## `list` command
List structural metadata and resources.

### `sources` command
List data sources.  
Example: `sdmx-dl list sources`  

### `flows` command
List data flows.  
Example: `sdmx-dl list flows ECB`  

### `concepts` command
List data flow concepts.  
Example: `sdmx-dl list concepts ECB EXR`  

### `codes` command
List codes from data flow concept.  
Example: `sdmx-dl list codes ECB EXR FREQ`  

### `features` command
List supported features of a data source.  
Example: `sdmx-dl list features ECB`  

### `drivers` command
List drivers properties.  

## `setup` command
Setup sdmx-dl.

### `ping` command
Check service availability.  
Example: `sdmx-dl ping ECB`  