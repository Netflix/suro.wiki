Sink configuration is also Json map string whose key is the id of the sink and the value is sink configuration.

### Example with two S3FileSinks

```
{
    "default": {
        "type": "s3",
        "localFileSink": {
            "type": "local",
            "outputDir": "/mnt/data/suroServer/fileSink1",
            "bucket": "fileSink1"
        }
    },
    "kafkaSink": {
        "type": "Kafka",
        "client.id": "suroserver-default",
        "metadata.broker.list": "kafkabroker-default.cloud.netflix.com:9092",
        "request.required.acks": 1,
        "kafka.metrics": {
            "kafka.metrics.reporters": "com.netflix.nfkafka.metrics.KafkaServoMetricsReporter"
        }
    },
    "anotherFileSink": {
        "type": "s3",
        "localFileSink": {
            "type": "local",
            "outputDir": "/mnt/data/suroServer/fileSink2",
            "bucket": "fileSink2"
        }
    }
}
```

There should be at least one sink with the 'default' as id. If there's no 'default' sink, suro server would not start with an error message saying "default sink should be defined". If the data source is not registered in the routing map, all messages with unregistered topic would be sent through 'default' sink.