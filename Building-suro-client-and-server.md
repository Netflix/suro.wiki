### How to Build source code

With the following simple gradle wrapper command, you can build suro libraries.

```shell
./gradlew build
```

### Sample Suro Client

After setting the dependency `com.netflix.suro:suro-client:<latest version>`, you can create a Suro client as shown by the following sample code.

Only two properties are required: 
* client's load balancer type
* client's server information. 

All other properties have default values. 

```java
final Properties clientProperties = new Properties();
clientProperties.setProperty(ClientConfig.LB_TYPE, "static");
clientProperties.setProperty(ClientConfig.LB_SERVER, "localhost:7101");
    
SuroClient client = new SuroClient(clientProperties);
client.send(new Message("routingKey", "testMessage".getBytes()));
...
client.shutdown();
```

### Starting suro server

If you don't need to customize any sink plugins, you can use ```suro-server-<version number>.jar``` directly without any further packaging. There are six command line arguments.

* -p : Properties file path. Not required, if missing, all default server values would be used.
* -m : Routing map json file path. Required even though you set up this property at Archaius backend.
* -s : Sink configuration json file path. Required as routing map json file path.
* -c : control port number, optional, default value is 9090
* -a : AWS access key, optional
* -k : AWS secret key, optional

```shell
java -cp <library path> com.netflix.suro.SuroServer -m conf/routingmap.json -s conf/sink.json
```