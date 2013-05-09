### Behavior

S3FileSink is embedding local file sink. It writes messages through local file sink and when its local file sink rotates the file, it tries to upload to S3. S3FileSink can be alerted the file rotation from local file sink through local file sink's Notify interface.

### Properties

If the default value is not specified, it's required.

| Property | Description | Type | Default value |
| ------------- |-------------| --- | --- |
| localFileSink | local file sink configuration | String ||
| bucket | S3 bucket name | String ||
| s3Endpoint | S3 bucket end point | s3.amazonaws.com |
| maxPartSize | S3 multiple upload max partition size | long | 20971520 |
| concurrentUpload | number of uploading threads | int | 5 |
| notify | It describes Notify interface for how to notify its progress.| [[Notify]] | QueueNotify |
| prefixFormatter| It describes RemotePrefixFormatter for how to create a file name. | [[RemotePrefixFormatter]] | SimpleDateFormatter |