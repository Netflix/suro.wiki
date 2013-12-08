```Notice``` is communication interface from and to sinks. For example, LocalFileSink can notify its file rotation to S3FileSink and S3FileSink can get notification from LocalFileSink and start uploading. After uploading is finished, S3FileSink can send the notification somewhere using Notice interface. Notice interface can be created with Json string with the ```type``` property. Notice interface is sending String message with send() method and receiving String message with recv() method.

### NoNotice: ```"type":"no"```

It does not do anything about notification. It returns null on recv() method.

### QueueNotice: ```"type":"queue"```

It uses BlockingQueue internally. send() method offers message into the queue and recv() method polls from the queue. Its properties are the following:

| Key | Description | type | Default value |
| ------------- |-------------| -----|----|
| length | capacity of of the queue  | int | 100 |
| recvTimeout | time out value in milliseconds on polling the queue | int | 1000 |

### SQSNotice: ```"type":"sqs"```

It sends the message to AWS SQS. Its properties are the following:

| Key | Description | type | Default value |
| ------------- |-------------| -----|----|
| queues | the list of SQS queue names | List<String> |
| region | AWS region where SQS queues are | String|
| connectionTimeout | SQS API client configuration connection timeout in milliseconds | long | 50000 |
| maxConnections | SQS API client configuration the number of connections | int | 50 |
| socketTimeout | SQS API client configuration socket timeout in milliseconds | long | 50000 |
| maxErrorRetry | SQS API client configuration the maximum number of retries | int | 3 |