### Behavior

KafkaSink routes messages to Kafka 0.8 broker using Kafka's synchronous producer client. RoutingKey will be used as topic name. The sequentially increased message id will be used as the key for KeyedMessage. Because Suro's message payload is binary, KafkaSink does not support configurable Encoder in Kafka. Since KafkaSink is also asynchronous sink that uses an internal queue, it needs an MessageQueue4Sink. 

### Properties

For Kafka specific properties, go to [Kafka 0.8 producer config](http://kafka.apache.org/documentation.html#producerconfigs)

* client.id
* metadata.broker.list
* compression.codec
* send.buffer.bytes
* request.timeout.ms
* request.required.acks
* message.send.max.retries
* retry.backoff.ms
* retryBackoff

| Properties | Description | type | Default |
| ------------- |----------| ------ | -------|
| queue4Sink | Which type of queue should be used | MessageQueue4Sink | Memory based queue with capacity of 10,000|
| batchSize | Same as queue.buffering.max.messages of Kafka Producer config | int | 200 |
| batchTimeout | Same as queue.buffering.max.ms of Kafka Producer config | int | 1000 (ms) |
| kafka.metrics | We can set up extra properties on this, for example kafka.metrics.reporters. | Properties | |