# Configuration

**sdmx-dl CLI** is designed to work out-of-the-box but can be configured if needed by using several [properties files](#properties-files).

- [Properties files](#properties-files)
- [Configure default command options](#configure-default-command-options)
- [Configure execution properties](#configure-execution-properties)
- [Troubleshooting](#troubleshooting)

## Properties files

The [properties files](https://en.wikipedia.org/wiki/.properties) are text files that contains a list of key-value pairs, are all named `sdmx-dl.properties` and are located in 3 different folders. These folders are parsed in the following order:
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

Execution properties can be customized using [Java system property](https://docs.oracle.com/javase/tutorial/essential/environment/sysprop.html).  
There are several types of system properties: some are defined by the platform, others by the libraries.

<details>
<summary><b>sdmx-dl</b> properties: <i>(click to expand)</i></summary>
<br/>

| Property | Description |
| --- | --- |
| `sdmxdl.ri.web.backend` | Backend used to perform web requests |
| `sdmxdl.ri.web.dump.folder` | Folder used to dump body of web responses |

</details>

<details>
<summary><b>Command-line</b> properties: <i>(click to expand)</i></summary>
<br/>

| Property | Description |
| --- | --- |
| `picocli.ansi` | Disables ANSI colors on output |
| `org.fusesource.jansi.Ansi.disable` | Disables ANSI support of Windows |

</details>

<details>
<summary><b>Networking</b> properties: <i>(click to expand)</i></summary>
<br/>

| Property | Description |
| --- | --- |
| `https.proxyHost` | The hostname, or address, of the proxy server |
| `https.proxyPort` | The port number of the proxy server |
| `http.proxyHost` | The hostname, or address, of the proxy server |
| `http.proxyPort` | The port number of the proxy server |
| `http.nonProxyHosts` | Indicates the hosts that should be accessed without going through the proxy |

More on https://docs.oracle.com/javase/8/docs/api/java/net/doc-files/net-properties.html
</details>

<details>
<summary><b>Security</b> properties: <i>(click to expand)</i></summary>
<br/>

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

## Troubleshooting

Using properties files is usually error prone. Fortunatly, sdmx-dl includes a command to pinpoint the problems.

To list all the properties loaded by the CLI, type in: `sdmx-dl check properties`

Here is a sample output of this command:
| Scope | PropertyKey | PropertyValue | Type | 
| --- | --- | --- | --- | 
| `SYSTEM` | `sources` | `C:\temp\some-sources.xml` | `WIDE_OPTION` | 
| `SYSTEM` | `org.fusesource.jansi.Ansi.disable` | `true` | `OTHER` | 
| `GLOBAL` | `sources` | `C:\Users\ABC\other-sources.xml` | `WIDE_OPTION` | 
| `LOCAL` | `sdmx-dl.check.status.verbose` | `true` | `NARROW_OPTION` | 
