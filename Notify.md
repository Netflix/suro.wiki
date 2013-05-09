Notify is communication interface from and to sinks. For example, LocalFileSink can notify its file rotation to S3FileSink and S3FileSink can get notification from LocalFileSink and start uploading. After uploading is finished, S3FileSink can send the notification somewhere using Notify interface. Notify interface can be created with Json string with the ```type``` property. Notify interface is sending String message with send() method and receiving String message with recv() method.

### NoNotify: "type":"no"

It does not do anything about notification. It returns null on recv() method.

### QueueNotify: "type":"queue"

It uses BlockingQueue internally. send() method offers message into the queue and recv() method polls from the queue.

### SQSNotify: "type":"sqs"

It sends the message to AWS SQS. Its properties are the following:

| Key | Description | Default value |
| ------------- |-------------| -----|
| queues | the list of SQS queue names ||
| region | AWS region where SQS queues are ||
| connectionTimeout | SQS API client configuration connection timeout | 50000 |
| maxConnections | SQS API client configuration the number of connections | 50 |
| socketTimeout | SQS API client configuration socket timeout | 50000 |
| maxErrorRetry | SQS API client configuration the maximum number of retries | 3 |