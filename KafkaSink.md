### Behavior

KafkaSink routes messages to Kafka 0.8 broker though its producer library. RoutingKey is the topic name in Kafka broker and internally, it's sequentially increasing message id as the key of KeyedMessage. Because Suro message payload is binary, KafkaSink does not support configurable Encoder in Kafka. Since KafkaSink is also asynchronous sink which embeds internal queue, it needs to be specified with MessageQueue4Sink as its argument and it's using Kafka 0.8 synchronous client.

### properties

For Kafka specific properties, please go to [Kafka 0.8 producer config](http://kafka.apache.org/documentation.html#producerconfigs)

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
| queue4Sink | Which queue would be used | MessageQueue4Sink | Memory based queue with capacity of 10,000|
| batchSize | Same as queue.buffering.max.messages of Kafka Producer config | int | 200 |
| batchTimeout | Same as queue.buffering.max.ms of Kafka Producer config | int | 1000 (ms) |
| kafka.metrics | We can set up extra properties on this, for example kafka.metrics.reporters. | Properties | |