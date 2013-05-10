Sink configuration is also Json map string whose key is the id of the sink and the value is sink configuration.

### Example with two S3FileSinks

```
{
    "fileSink1": {
        "type": "S3FileSink",
        "localFileSink": {
            "type": "LocalFileSink",
            "outputDir": "/mnt/data/suroServer/fileSink1",
            "bucket": "fileSink1"
        }
    },
   "fileSink2": {
        "type": "S3FileSink",
        "localFileSink": {
            "type": "LocalFileSink",
            "outputDir": "/mnt/data/suroServer/fileSink2",
            "bucket": "fileSink2"
        }
    }
}
```