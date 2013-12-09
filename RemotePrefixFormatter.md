When a remote file sink such as [[S3FileSink]] uploads a file from the local file system, it may need to add some prefix such as directory name. We can configure this prefix with RemotePrefixFormatter.

###StaticPrefixFormatter: ```"type":"static"```
This adds the static prefix string specified by the property "prefix". For example, with the following configuration, [[S3FileSink]] will upload a file after attaching the ```suroServer1-``` at the beginning of the file name.

```
{
    "type": "S3FileSink",
    ...
    "prefixFormatter": {
        "type": "static",
        "prefix": "suroServer1-"
    }
}
```

###SimpleDateFormatter: ```"type":"date"```
This adds current date formatted by the property "date".

###DateRegionStackFormatter: ```"type":"DateRegionStack"```
This adds ```<current date>/<region>/<stack>``` as the prefix of the file name. Current date will be formatted by the property "date". Region and stack can be injected or specified through JSON.