# CLI data types

## `source`

A source is a string that identifies of a data source.  

Format: nothing specific but usually short and uppercase.  

Examples:

| source | description |
| --- | --- |
| `ABS` | Australian Bureau of Statistics |
| `ECB` | European Central Bank |
| `NBB` | National Bank of Belgium |

## `flow`

A flow is a string that identifies a multi dimensional dataset.  

Format: _TODO_

Examples:

| flow | description |
| --- | --- |
| `EXR` | Exchange Rates |
| `ABS_REGIONAL_ASGS` | Regional Statistics, ASGS 2011, 2011-2016 |

## `key`

A key is a string that identifies a data subset of a dataset
(_In a cube, it would be a slice identifier_).
A key can identify single or multiple time series.

Format: either an ordered list of dimension values separated by a dot (`.`) or the special keyword `all`.  

Examples:

| key | type | description |
| --- | --- | --- |
| `M.CHF.EUR.SP00.A` | single | Monthly; Swiss franc; … |
| `M+D.CHF.EUR.SP00.A` | multiple | Monthly + Daily; Swiss franc; … |
| `M.CHF+USD.EUR.SP00.A` | multiple | Monthly; Swiss franc + US dollar; … |
| `M..EUR.SP00.A` | multiple | Monthly; all currencies; … |
| `all` | multiple | everything |
