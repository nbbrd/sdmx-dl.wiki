# Examples

<a id="fetch" href="#fetch">![fetch](https://img.shields.io/badge/fetch-examples-dc322f?style=flat-square)</a>

1. Download monthly (`M`) exchange rates (`EXR`) of Swiss franc (`CHF`) from the European Central Bank (`ECB`)  
`sdmx-dl fetch data ECB EXR M.CHF.EUR.SP00.A`
2. Same as 1 with saving into a CSV file  
`sdmx-dl fetch data ECB EXR M.CHF.EUR.SP00.A -o C:\somewhere\file.csv`
3. Same as 1 with displaying as human-readable table (PowerShell example)  
`sdmx-dl fetch data ECB EXR M.CHF.EUR.SP00.A | ConvertFrom-Csv | Select -Last 10 | Format-Table`
4. Same as 1 with US dollar (`USD`) alongside Swiss franc  
`sdmx-dl fetch data ECB EXR M.CHF+USD.EUR.SP00.A`
5. Same as 1 for every available currencies  
`sdmx-dl fetch data ECB EXR M..EUR.SP00.A`
6. Download available series in a dataset  
`sdmx-dl fetch keys ECB EXR .CHF.EUR.SP00.A`

<a id="list" href="#list">![list](https://img.shields.io/badge/list-examples-859900?style=flat-square)</a>

1. List available datasets from the European Central Bank (`ECB`)  
`sdmx-dl list flows ECB`
2. List dimensions of the exchange rates (`EXR`)  
`sdmx-dl list concepts ECB EXR`
3. List codes of the frequency dimension (`FREQ`)  
`sdmx-dl list codes ECB EXR FREQ`
