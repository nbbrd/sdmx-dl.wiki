# CLI options

## Common

| Names | Parameter | Description |
| --- | --- | --- |
| <a id="verbose" href="#verbose">`-v, --verbose`</a> | - | Enable verbose mode. |
| <a id="help" href="#help">`-h, --help`</a> | - | Show this help message and exit. |
| <a id="version" href="#version">`-V, --version`</a> | - | Print version information and exit. |
| <a id="no-parallel" href="#no-parallel">`--no-parallel`</a> | - | Disable parallel queries. |
| <a id="sort" href="#sort">`--sort`</a> | - | Sort output. |

## SDMX

| Names | Parameter | Description |
| --- | --- | --- |
| <a id="sources" href="#sources">`-s, --sources`</a> | [&lt;file&gt;](./cli-datatypes#file) | File that provides data source definitions. |
| <a id="languages" href="#languages">`-l, --languages`</a> | [&lt;langs&gt;](./cli-datatypes#langs) | Language priority list. |

## CSV

| Names | Parameter | Description |
| --- | --- | --- |
| <a id="output" href="#output">`-o, --output`</a> | [&lt;file&gt;](./cli-datatypes#file) | Output to a file instead of stdout. |
| <a id="gzipped" href="#gzipped">`-z, --gzipped`</a> | - | Compress the output file with gzip. |
| <a id="append" href="#append">`--append`</a> | - | Append to the end of the output file. |
| <a id="encoding" href="#encoding">`-e, --encoding`</a> | [&lt;encoding&gt;](./cli-datatypes#encoding) | Charset used to encode text. |
| <a id="delimiter" href="#delimiter">`-d, --delimiter`</a> | [&lt;char&gt;](./cli-datatypes#char) | Delimiting character. |
| <a id="new-line" href="#new-line">`-n, --new-line`</a> | [&lt;NewLine&gt;](./cli-datatypes#enum) | NewLine type (WINDOWS, UNIX, MACINTOSH). |
| <a id="quote" href="#quote">`-q, --quote`</a> | [&lt;char&gt;](./cli-datatypes#char) | Quoting character. |

## Network

| Names | Parameter | Description |
| --- | --- | --- |
| <a id="no-cache" href="#no-cache">`--no-cache`</a> | - | Disable caching. |
| <a id="no-system-proxy" href="#no-system-proxy">`--no-system-proxy`</a> | - | Disable system dynamic proxy. |
| <a id="no-default-ssl" href="#no-default-ssl">`--no-default-ssl`</a> | - | Disable default truststore. |
| <a id="no-system-ssl" href="#no-system-ssl">`--no-system-ssl`</a> | - | Disable system truststore. |
| <a id="no-system-auth" href="#no-system-auth">`--no-system-auth`</a> | - | Disable system authentication. |
| <a id="user" href="#user">`--user`</a> | [&lt;user:password&gt;](./cli-datatypes#user) | Specify the user and password to use for server authentication. |

## Obs format

| Names | Parameter | Description |
| --- | --- | --- |
| <a id="locale" href="#locale">`-L, --locale`</a> | [&lt;locale&gt;](./cli-datatypes#locale) | Locale used to format dates, times and numbers. |
| <a id="date" href="#date">`-D, --date`</a> | [&lt;pattern&gt;](./cli-datatypes#string) | Pattern used to format dates. |
| <a id="datetime" href="#datetime">`-S, --datetime`</a> | [&lt;pattern&gt;](./cli-datatypes#string) | Pattern used to format dates and times. |
| <a id="number" href="#number">`-N, --number`</a> | [&lt;pattern&gt;](./cli-datatypes#string) | Pattern used to format numbers. |
| <a id="no-grouping" href="#no-grouping">`--no-grouping`</a> | - | Ignore number grouping. |
| <a id="relax-time-period" href="#relax-time-period">`--relax-time-period`</a> | - | Use date pattern if time is not necessary. |
