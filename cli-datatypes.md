# CLI data types

## `source`

A source is a string that identify of a data source.  
It has no specific format but is usually short and uppercase.  
For example:

| source | description |
| --- | --- |
| `ABS` | Australian Bureau of Statistics |
| `ECB` | European Central Bank |
| `NBB` | National Bank of Belgium |

## `flow`

A flow is a string that identifies a multi dimensional dataset.  
Examples:

| flow | description |
| --- | --- |
| `EXR` | Exchange Rates |
| `ABS_REGIONAL_ASGS` | Regional Statistics, ASGS 2011, 2011-2016 |

## `key`

A key is a string that identify a data subset of a dataset.
(_In a cube, it would be a slice identifier_)

The key format is either an ordered list of dimension values separated by a dot or the special keyword `all`.  
For example:

| key | dimensions |
| --- | --- |
| `CHF.M` | currency; frequency |
| `M.CHF.EUR.SP00.A` | frequency; currency; currency denominator; exchange rate type; series variation |
| `all` | every dimensions available in the current flow |

A key identifies single or multiple time series.  
For example:

| key | type | description |
| --- | --- | --- |
| `M.CHF.EUR.SP00.A` | single | Monthly; Swiss franc; … |
| `M+D.CHF.EUR.SP00.A` | multiple | Monthly + Daily; Swiss franc; … |
| `M.CHF+USD.EUR.SP00.A` | multiple | Monthly; Swiss franc + US dollar; … |
| `M..EUR.SP00.A` | multiple | Monthly; all currencies; … |
| `all` | multiple | everything |
