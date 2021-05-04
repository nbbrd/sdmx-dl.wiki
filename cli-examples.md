# Examples

The main command is `sdmx-dl`.

`fetch` examples:

1. Download monthly exchange rates of Swiss franc from ECB  
`sdmx-dl fetch data ECB EXR M.CHF.EUR.SP00.A`
2. Same as 1 with saving into a CSV file  
`sdmx-dl fetch data ECB EXR M.CHF.EUR.SP00.A -o C:\somewhere\file.csv`
3. Same as 1 with displaying as human-readable table (PowerShell example)  
`sdmx-dl fetch data ECB EXR M.CHF.EUR.SP00.A | ConvertFrom-Csv | Select -Last 10 | Format-Table`
4. Same as 1 with US dollar alongside Swiss franc  
`sdmx-dl fetch data ECB EXR M.CHF+USD.EUR.SP00.A`
5. Same as 1 for every available currencies  
`sdmx-dl fetch data ECB EXR M..EUR.SP00.A`
6. Download available series in a dataset  
`sdmx-dl fetch keys ECB EXR .CHF.EUR.SP00.A`

`list` examples:

6. List available datasets from a source (ECB)  
`sdmx-dl list flows ECB`
7. List dimensions of a dataset (EXR)  
`sdmx-dl list concepts ECB EXR`
8. List codes of a dimension (FREQ) of a dataset (EXR)  
`sdmx-dl list codes ECB EXR FREQ`
