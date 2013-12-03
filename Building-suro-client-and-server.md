### Sample suro client

After setting the dependency `com.netflix.suro:suro-client:<latest version>`, you can create the suro client as the following sample code.

Required properties are only client's load balancer type and its server information. For other properties, check the default values.

```
final Properties clientProperties = new Properties();
clientProperties.setProperty(ClientConfig.LB_TYPE, "static");
clientProperties.setProperty(ClientConfig.LB_SERVER, "localhost:7101");
    
SuroClient client = new SuroClient(clientProperties);
client.send(new Message("routingKey", "testMessage".getBytes()));
...
client.shutdown();
```

### Starting suro server