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