# CLI usage

The commands follow the conventional Unix option syntaxes with short and long options (e.g. `-h` and `--help`).

A command-line help can be triggered by using the option `-h`.

By default, all commands print the result on the standard output. This behavior is useful for combining commands. PowerShell example: `sdmx-dl fetch data ECB EXR A.CHF.EUR.SP00.A | ConvertFrom-Csv | Format-Table`

All commands produce CSV output.

They have the following verb+noun hierarchy:

![Commands mindmap](https://mermaid.ink/svg/eyJjb2RlIjoiZmxvd2NoYXJ0IFREXG4lJXtpbml0OnsndGhlbWVWYXJpYWJsZXMnOiB7J3RleHRDb2xvcic6ICcjZmRmNmUzJywgJ2ZvbnRTaXplJzogJzEycHgnfSwnZmxvd2NoYXJ0Jzp7J25vZGVTcGFjaW5nJzogNSwgJ3JhbmtTcGFjaW5nJzogMzB9fX0lJVxuXG5ye3tzZG14LWRsfX1cbnIgLS0tIGYoW2ZldGNoXSkgLS0tIGRhdGEgJiBtZXRhICYga2V5c1xuciAtLS0gbChbbGlzdF0pIC0tLSBzb3VyY2VzICYgZmxvd3MgJiBjb25jZXB0cyAmIGNvZGVzICYgZmVhdHVyZXMgJiBkcml2ZXJzXG5yIC0tLSBzKFtzZXR1cF0pIC0tLSBjb21wbGV0aW9uICYgbGF1bmNoZXJcbnIgLS0tLSBwaW5nXG5cbmNsYXNzRGVmIGRlZmF1bHQgZmlsbDojOTNhMWExLHN0cm9rZS13aWR0aDowcHhcbmxpbmtTdHlsZSBkZWZhdWx0IHN0cm9rZTojOTNhMWExXG5cbmNsYXNzRGVmIGZ4IGZpbGw6I2RjMzIyZlxuY2xhc3MgZixkYXRhLG1ldGEsa2V5cyBmeDtcblxuY2xhc3NEZWYgbHggZmlsbDojODU5OTAwXG5jbGFzcyBsLHNvdXJjZXMsZmxvd3MsY29uY2VwdHMsY29kZXMsZmVhdHVyZXMsZHJpdmVycyBseDtcblxuY2xhc3NEZWYgc3ggZmlsbDojMjY4YmQyXG5jbGFzcyBzLGNvbXBsZXRpb24sbGF1bmNoZXIscGluZyBzeDsiLCJtZXJtYWlkIjp7fSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)

## Commands

<a id="fetch" href="#fetch">![fetch](https://img.shields.io/badge/fetch--dc322f?style=flat-square)</a>

Download time series.

<a id="fetch-data" href="#fetch-data">![fetch data](https://img.shields.io/badge/fetch-data-dc322f?style=flat-square)</a>

Download time series observations.

Example: `sdmx-dl fetch data ECB EXR M.USD+CHF.EUR.SP00.A`  

Parameters:
- [`source`](./cli-datatypes#source) - Data source name.
- [`flow`](./cli-datatypes#flow) - Data flow reference.
- [`key`](./cli-datatypes#key) - Data key.

Main options:  
- [`-s, --sources<file>`](./cli-options#sources) - File that provides data source definitions.
- [`-l, --languages<langs>`](./cli-options#languages) - Language priority list.

Other options: 
[`CSV`](./cli-options#csv),
[`Network`](./cli-options#network),
[`ObsFormat`](./cli-options#obs-format)

Output format:
[
    [`Series:key`](./cli-datatypes#key),
    [`ObsPeriod:datetime`](./cli-datatypes#datetime),
    [`ObsValue:number`](./cli-datatypes#number)
]

<a id="fetch-meta" href="#fetch-meta">![fetch meta](https://img.shields.io/badge/fetch-meta-dc322f?style=flat-square)</a>

Download time series metadata.  

Example: `sdmx-dl fetch meta ECB EXR M.USD+CHF.EUR.SP00.A`  

Parameters:
- [`source`](./cli-datatypes#source) - Data source name.
- [`flow`](./cli-datatypes#flow) - Data flow reference.
- [`key`](./cli-datatypes#key) - Data key.

Main options:  
- [`-s, --sources<file>`](./cli-options#sources) - File that provides data source definitions.
- [`-l, --languages<langs>`](./cli-options#languages) - Language priority list.
- [`--sort`](./cli-options#sort) - Sort output.

Other options: 
[`CSV`](./cli-options#csv),
[`Network`](./cli-options#network)

Output format: 
[
    [`Series:key`](./cli-datatypes#key),
    [`Concept:string`](./cli-datatypes#string),
    [`Value:string`](./cli-datatypes#string)
]

<a id="fetch-keys" href="#fetch-keys">![fetch keys](https://img.shields.io/badge/fetch-keys-dc322f?style=flat-square)</a>

Download time series keys.  

Example: `sdmx-dl fetch keys ECB EXR .USD+CHF.EUR.SP00.A`  

Parameters:
- [`source`](./cli-datatypes#source) - Data source name.
- [`flow`](./cli-datatypes#flow) - Data flow reference.
- [`key`](./cli-datatypes#key) - Data key.

Main options:  
- [`-s, --sources<file>`](./cli-options#sources) - File that provides data source definitions.
- [`-l, --languages<langs>`](./cli-options#languages) - Language priority list.
- [`--sort`](./cli-options#sort) - Sort output.

Other options: 
[`CSV`](./cli-options#csv),
[`Network`](./cli-options#network)

Output format: 
[
    [`Series:key`](./cli-datatypes#key)
]

<a id="list" href="#list">![list](https://img.shields.io/badge/list--859900?style=flat-square)</a>

List resources and structural metadata.

<a id="list-sources" href="#list-sources">![list sources](https://img.shields.io/badge/list-sources-859900?style=flat-square)</a>

List data source names and properties.  

Example: `sdmx-dl list sources`  

Main options:  
- [`-s, --sources<file>`](./cli-options#sources) - File that provides data source definitions.

Other options: 
[`CSV`](./cli-options#csv)

Output format: 
[
    [`Name:source`](./cli-datatypes#source),
    [`Description:string`](./cli-datatypes#string),
    [`Aliases:list`](./cli-datatypes#list),
    [`Driver:string`](./cli-datatypes#string),
    [`Dialect:string`](./cli-datatypes#string),
    [`Endpoint:url`](./cli-datatypes#url),
    [`Properties:list`](./cli-datatypes#list),
    [`Website:url`](./cli-datatypes#url)
]

<a id="list-flows" href="#list-flows">![list flows](https://img.shields.io/badge/list-flows-859900?style=flat-square)</a>

List data flows.  

Example: `sdmx-dl list flows ECB`  

Parameters:
- [`source`](./cli-datatypes#source) - Data source name.

Main options:  
- [`-s, --sources<file>`](./cli-options#sources) - File that provides data source definitions.
- [`-l, --languages<langs>`](./cli-options#languages) - Language priority list.
- [`--sort`](./cli-options#sort) - Sort output.

Other options: 
[`CSV`](./cli-options#csv),
[`Network`](./cli-options#network)

Output format: 
[
    [`Ref:flow`](./cli-datatypes#flow),
    [`Label:string`](./cli-datatypes#string)
]

<a id="list-concepts" href="#list-concepts">![list concepts](https://img.shields.io/badge/list-concepts-859900?style=flat-square)</a>

List data flow concepts.  

Example: `sdmx-dl list concepts ECB EXR`  

Parameters:
- [`source`](./cli-datatypes#source) - Data source name.
- [`flow`](./cli-datatypes#flow) - Data flow reference.

Main options:  
- [`-s, --sources<file>`](./cli-options#sources) - File that provides data source definitions.
- [`-l, --languages<langs>`](./cli-options#languages) - Language priority list.
- [`--sort`](./cli-options#sort) - Sort output.

Other options: 
[`CSV`](./cli-options#csv),
[`Network`](./cli-options#network)

Output format: 
[
    [`Concept:string`](./cli-datatypes#string),
    [`Label:string`](./cli-datatypes#string),
    [`Type:enum`](./cli-datatypes#enum),
    [`Coded:bool`](./cli-datatypes#bool),
    [`Position:int`](./cli-datatypes#int)
]

<a id="list-codes" href="#list-codes">![list codes](https://img.shields.io/badge/list-codes-859900?style=flat-square)</a>

List codes from data flow concept.  

Example: `sdmx-dl list codes ECB EXR FREQ`  

Parameters:
- [`source`](./cli-datatypes#source) - Data source name.
- [`flow`](./cli-datatypes#flow) - Data flow reference.
- [`concept`](./cli-datatypes#string) - Concept name.

Main options:  
- [`-s, --sources<file>`](./cli-options#sources) - File that provides data source definitions.
- [`-l, --languages<langs>`](./cli-options#languages) - Language priority list.
- [`--sort`](./cli-options#sort) - Sort output.

Other options: 
[`CSV`](./cli-options#csv),
[`Network`](./cli-options#network)

Output format: 
[
    [`Code:string`](./cli-datatypes#string),
    [`Label:string`](./cli-datatypes#string)
]

<a id="list-features" href="#list-features">![list features](https://img.shields.io/badge/list-features-859900?style=flat-square)</a>

List supported features of a data source.  

Example: `sdmx-dl list features ECB`  

Parameters:
- [`source`](./cli-datatypes#source) - Data source name.

Main options:  
- [`-s, --sources<file>`](./cli-options#sources) - File that provides data source definitions.
- [`-l, --languages<langs>`](./cli-options#languages) - Language priority list.
- [`--sort`](./cli-options#sort) - Sort output.

Other options: 
[`CSV`](./cli-options#csv),
[`Network`](./cli-options#network)

Output format: 
[
    [`SupportedFeature:enum`](./cli-datatypes#enum)
]

<a id="list-drivers" href="#list-drivers">![list drivers](https://img.shields.io/badge/list-drivers-859900?style=flat-square)</a>

List driver names and properties.  

Main options:  
- [`-s, --sources<file>`](./cli-options#sources) - File that provides data source 

Other options: 
[`CSV`](./cli-options#csv)

Output format: 
[
    [`SupportedFeature:enum`](./cli-datatypes#enum)
]

<a id="setup" href="#setup">![setup](https://img.shields.io/badge/setup--268bd2?style=flat-square)</a>

Setup sdmx-dl.

<a id="ping" href="#ping">![ping](https://img.shields.io/badge/ping--268bd2?style=flat-square)</a>

Check service availability.  

Example: `sdmx-dl ping ECB`  