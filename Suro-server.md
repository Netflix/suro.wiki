Suro server consists of four parts: ThriftServer, MessageQueue, MessageRouter, Sink.

### ThriftServer

Suro server is THsHaServer server with TNonblockingServerTransport. ThriftServer is receiving MessageSet from Suro client and put in MessageQueue.

### MessageQueue

As Suro asynchronous client has two types of internal message queue, Suro server also has the same types of MessageQueue including memory and file backed queue. We can take advantage of file queue's persistence when Suro server ends unexpectedly, we can keep data not consumed to sinks.

### Sink

Sink is the destination of the data. It can be local file(LocalFileSink), remote file(RemoteFileSink such as S3FileSink), other data pipeline such as Kafka, Elasticsearch, Cassandra. Currently, the following sinks are provided:

* [[LocalFileSink]]: text file or Hadoop sequence file is supported.
* [[S3FileSink]]: It embeds LocalFileSink and upload the file to AWS S3.
* [[KafkaSink]]: Sends messages to Kafka 0.8 broker.

### MessageRouter

MessageRouter is dispatching messages to sinks according to their routing key. User can define message routing map as Json string.