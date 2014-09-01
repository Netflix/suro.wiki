### Behavior

ElasticSearchSink routes messages to ElasticSearch server v1.1.0 using ElasticSearch TransportClient included in java library. Routing key is index name and we can implement daily index rolling with IndexInfoBuilder configuration. Like KafkaSink, ElasticSearchSink has an assumption that data is json formatted. If you're using different serialization/deserialization except json, you should manually implement IndexInfoBuilder class.

### IndexInfoBuilder

ElasticSearch requires many information including the followings:

* index name
* type name
* the document to index in bytes form, which should be json formatted
* document id

DefaultIndexInfoBuilder can be configured with the following properties:

* indexTypeMap
* idFields
* timestamp
* indexSuffixFormatter

* DataConverter
* ObjectMapper

### Properties

The followings are common properties of ThreadPoolQueuedSink, which has a queue and thread pool.

* queue4Sink
* batchSize
* batchTimeout
* jobQueueSize
* corePoolSize
* maxPoolSize
* jobTimeout

The followings are ElasticSearch TransportClient specific properties.

* cluster.name
* client.transport.sniff
* client.transport.ping_timeout
* client.transport.nodes_sampler_interval
* addressList

| Properties | Description | type | Default |
| ------------- |----------| ------ | -------|
| queue4Sink | Which type of queue should be used | MessageQueue4Sink | Memory based queue with capacity of 10,000|
| batchSize | Same as queue.buffering.max.messages of Kafka Producer config | int | 200 |
| batchTimeout | Same as queue.buffering.max.ms of Kafka Producer config | int | 1000 (ms) |
| kafka.etc | We can set up extra properties on this, for example kafka.metrics.reporters. | Properties | |
| keyTopicMap | If this Map is not empty, KafkaSink will use field value as the key on KeyeydMessage | Map<String, String>, its key is topic and the value is field name.| |