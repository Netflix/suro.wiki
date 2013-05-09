### Behavior

S3FileSink is embedding local file sink. It writes messages through local file sink and when its local file sink rotates the file, it tries to upload to S3. S3FileSink can be alerted the file rotation from local file sink through local file sink's Notify interface.

### Properties
