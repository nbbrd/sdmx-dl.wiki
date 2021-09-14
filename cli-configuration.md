# Configuration

sdmx-dl command-line is designed to work out-of-the-box but [default command options](#configure-default-command-options) and [execution properties](#configure-execution-properties) can be configured if needed by using several [properties files](#properties-files).

These properties files are all named `sdmx-dl.properties` and are located in different folders. These folders are parsed in the following order:
1. installation folder (`system`)
2. user profile folder (`global`)
3. execution folder (`local`)

Each of these levels (`system`, `global`, `local`) overwrites properties in the previous level; for example, properties in execution folder overrides those in user profile folder. 

## Configure default command options

The default values of [command options](./cli-options) can be overridden in two ways:

- **Widely** by targeting any command using their option names.  
```properties
# enable verbose mode on all commands
verbose=true
# use UNIX new-line type on all commands
new-line=UNIX
```
- **Narrowly** by targeting a specific command using their option names prefixed by the command full path.  
```properties
# enable verbose mode on status command
sdmx-dl.check.status.verbose=true
# use UNIX new-line type on status command
sdmx-dl.check.status.new-line=UNIX
```

## Configure execution properties

Any [Java system property](https://docs.oracle.com/javase/tutorial/essential/environment/sysprop.html) can be modified.

<details>
<summary>Networking examples: <i>(click to expand)</i></summary>

| Property | Description |
| --- | --- |
| `https.proxyHost` | The hostname, or address, of the proxy server |
| `https.proxyPort` | The port number of the proxy server |
| `http.proxyHost` | The hostname, or address, of the proxy server |
| `http.proxyPort` | The port number of the proxy server |
| `http.nonProxyHosts` | Indicates the hosts that should be accessed without going through the proxy |

More on https://docs.oracle.com/javase/8/docs/api/java/net/doc-files/net-properties.html
</details>
<br/>

<details>
<summary>Security examples: <i>(click to expand)</i></summary>

| Property | Description |
| --- | --- |
| `javax.net.ssl.trustStore` | Trust Store Path |
| `javax.net.ssl.trustStorePassword` | Trust Store Password |
| `javax.net.ssl.trustStoreType` | Trust Store Type |
| `javax.net.ssl.keyStore` | Key Store Path |
| `javax.net.ssl.keyStorePassword` | Key Store Password |
| `javax.net.ssl.keyStoreType` | Key Store Type |

More on https://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/JSSERefGuide.html#InstallationAndCustomization
</details>
<br/>

## Properties files

A [properties file](https://en.wikipedia.org/wiki/.properties) is a list of key-value pairs in a text file.
For example:
```properties
# some comment
key1=value1
key2=value2
```
