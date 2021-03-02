# CLI configuration

The command line program is designed to work out-of-the-box but can be configured if needed.  
This configuration is done by using properties files.

A [properties file](https://en.wikipedia.org/wiki/.properties) is a list of key-value pairs in a text file.
For example:
```properties
# some comment
key1=value1
key2=value2
```

The command line uses a series of properties files named `sdmx-dl.properties` in different folders.  
These files are parsed in the following order:
1. installation folder (system)
2. user profile folder (global)
3. execution folder (local)

Each of these levels (system, global, local) overwrites properties in the previous level; for example, properties in execution folder overrides those in user profile folder. 

## Configure default options

The default values of [command options](./cli-options) can be overridden in two ways:

1. **Widely:** target any command by using the option name.  
```properties
# enable verbose mode on all commands
verbose=true
# use UNIX new-line type on all commands
new-line=UNIX
```
2. **Narrowly:** target a specific command by using the option name prefixed by the command full path.  
```properties
# enable verbose mode on status command
sdmx-dl.check.status.verbose=true
# use UNIX new-line type on status command
sdmx-dl.check.status.new-line=UNIX
```

## Configure execution properties

Any Java property can be modified.

Partial list of [networking properties](https://docs.oracle.com/javase/8/docs/api/java/net/doc-files/net-properties.html):

| Property key | Description |
| --- | --- |
| `https.proxyHost` | The hostname, or address, of the proxy server |
| `https.proxyPort` | The port number of the proxy server |
| `http.proxyHost` | The hostname, or address, of the proxy server |
| `http.proxyPort` | The port number of the proxy server |
| `http.nonProxyHosts` | Indicates the hosts that should be accessed without going through the proxy |

Partial list of [security properties](https://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/JSSERefGuide.html#InstallationAndCustomization):

| Property key | Description |
| --- | --- |
| `javax.net.ssl.trustStore` | Trust Store Path |
| `javax.net.ssl.trustStorePassword` | Trust Store Password |
| `javax.net.ssl.trustStoreType` | Trust Store Type |
| `javax.net.ssl.keyStore` | Key Store Path |
| `javax.net.ssl.keyStorePassword` | Key Store Password |
| `javax.net.ssl.keyStoreType` | Key Store Type |

Other properties:
| Property key | Description |
| --- | --- |
| `org.fusesource.jansi.Ansi.disable` | Disable ANSI colors on Windows (true, false) |
