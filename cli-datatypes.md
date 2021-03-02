# CLI data types

## Common

### `file`
### `encoding`
### `char`
### `string`
### `locale`
### `datetime`
### `number`
### `url`
### `bool`
### `int`

## SDMX

### `source`

A source is a string that identifies of a data source.  

**Format:** nothing specific but usually short and uppercase.  

<details>
<summary>Examples: <i>(click to expand)</i></summary>

| source | description |
| --- | --- |
| `ABS` | Australian Bureau of Statistics |
| `ECB` | European Central Bank |
| `NBB` | National Bank of Belgium |
</details>
<br/>

### `flow`

A flow is a string that identifies a multi-dimensional dataset.  

**Format:** _TODO_

<details>
<summary>Examples: <i>(click to expand)</i></summary>

| flow | description |
| --- | --- |
| `EXR` | Exchange Rates |
| `ABS_REGIONAL_ASGS` | Regional Statistics, ASGS 2011, 2011-2016 |
</details>
<br/>

### `key`

A key is a string that identifies a data subset of a dataset
(_In a cube, it would be a slice identifier_).  
A key can identify single or multiple time series.

**Format:** either an ordered list of dimension values separated by a dot (`.`) or the special keyword `all`.  

<details>
<summary>Examples: <i>(click to expand)</i></summary>

| key | type | description |
| --- | --- | --- |
| `M.CHF.EUR.SP00.A` | single | Monthly; Swiss franc; … |
| `M+D.CHF.EUR.SP00.A` | multiple | Monthly + Daily; Swiss franc; … |
| `M.CHF+USD.EUR.SP00.A` | multiple | Monthly; Swiss franc + US dollar; … |
| `M..EUR.SP00.A` | multiple | Monthly; all currencies; … |
| `all` | multiple | everything |
</details>
<br/>

### `langs`

