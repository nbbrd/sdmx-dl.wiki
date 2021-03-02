# CLI options

An option has the following caracteristics:
- it has a name prefixed with two hyphens (e.g. `--version`).
- it may have a shortcut prefixed with one hyphen (e.g. `--help` and `-h`).
- it is case-sensitive
- it is always optional!

Shortcuts can be grouped behind one hyphen (e.g. `-vh` is equivalent to `--verbose --help`).

The options default values are not system-dependent.

## Common

General-purpose options used by various commands.

| Name | Shortcut | Parameter | Description |
| --- | --- | --- | --- |
| <a id="verbose" href="#verbose">`--verbose`</a> | `-v` | - | Enable verbose mode. |
| <a id="help" href="#help">`--help`</a> | `-h` | - | Show this help message and exit. |
| <a id="version" href="#version">`--version`</a> | `-V` | - | Print version information and exit. |
| <a id="no-parallel" href="#no-parallel">`--no-parallel`</a> | - | - | Disable parallel queries. |
| <a id="sort" href="#sort">`--sort`</a> | - | - | Sort output. |

## SDMX

SDMX-specific options.

| Name | Shortcut | Parameter | Description |
| --- | --- | --- | --- |
| <a id="sources" href="#sources">`--sources`</a> | `-s` | [`<file>`](./cli-datatypes#file) | File that provides data source definitions. |
| <a id="languages" href="#languages">`--languages`</a> | `-l` | [`<langs>`](./cli-datatypes#langs) | Language priority list. |

## CSV

CSV options used to format content.  
The default format is [RFC4180](https://tools.ietf.org/html/rfc4180).

_Note that delimiter, newLine and quote must use different characters_.

| Name | Shortcut | Parameter | Description |
| --- | --- | --- | --- |
| <a id="output" href="#output">`--output`</a> | `-o` | [`<file>`](./cli-datatypes#file) | Output to a file instead of stdout. |
| <a id="gzipped" href="#gzipped">`--gzipped`</a> | `-z` | - | Compress the output file with gzip. |
| <a id="append" href="#append">`--append`</a> | - | - | Append to the end of the output file. |
| <a id="encoding" href="#encoding">`--encoding`</a> | `-e` | [`<encoding>`](./cli-datatypes#encoding) | Charset used to encode text. |
| <a id="delimiter" href="#delimiter">`--delimiter`</a> | `-d` | [`<char>`](./cli-datatypes#char) | Delimiting character. |
| <a id="new-line" href="#new-line">`--new-line`</a> | `-n` | [`<NewLine>`](./cli-datatypes#enum) | NewLine type (WINDOWS, UNIX, MACINTOSH). |
| <a id="quote" href="#quote">`--quote`</a> | `-q` | [`<char>`](./cli-datatypes#char) | Quoting character. |

## Network

Network-related options used to deal with performance, proxies, security and authentication.

| Name | Shortcut | Parameter | Description |
| --- | --- | --- | --- |
| <a id="no-cache" href="#no-cache">`--no-cache`</a> | - | - | Disable caching. |
| <a id="no-system-proxy" href="#no-system-proxy">`--no-system-proxy`</a> | - | - | Disable system dynamic proxy. |
| <a id="no-default-ssl" href="#no-default-ssl">`--no-default-ssl`</a> | - | - | Disable default truststore. |
| <a id="no-system-ssl" href="#no-system-ssl">`--no-system-ssl`</a> | - | - | Disable system truststore. |
| <a id="no-system-auth" href="#no-system-auth">`--no-system-auth`</a> | - | - | Disable system authentication. |
| <a id="user" href="#user">`--user`</a> | - | [`<user:password>`](./cli-datatypes#user) | Specify the user and password to use for server authentication. |

## Obs format

Observation options used to format dates, times and numbers.  
The default date-time format is [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601).

| Name | Shortcut | Parameter | Description |
| --- | --- | --- | --- |
| <a id="locale" href="#locale">`--locale`</a> | `-L` | [`<locale>`](./cli-datatypes#locale) | Locale used to format dates, times and numbers. |
| <a id="date" href="#date">`--date`</a> | `-D` | [`<pattern>`](./cli-datatypes#string) | Pattern used to format dates. |
| <a id="datetime" href="#datetime">`--datetime`</a> | `-S` | [`<pattern>`](./cli-datatypes#string) | Pattern used to format dates and times. |
| <a id="number" href="#number">`--number`</a> | `-N` | [`<pattern>`](./cli-datatypes#string) | Pattern used to format numbers. |
| <a id="no-grouping" href="#no-grouping">`--no-grouping`</a> | -  | - | Ignore number grouping. |
| <a id="relax-time-period" href="#relax-time-period">`--relax-time-period`</a> | - | - | Use date pattern if time is not necessary. |
