Routing map simply defines where to send the message according to its routing key. "Where" means which sink. Its format is Json map with the routing key as the key and the routing information as the value including the following:

* where: list of sink ids
* filter: When the filter is applied to the message and its return value is true, the message will be routed. Otherwise, it will be dropped. Currently, regular expression filter is only supported.

The following is the example of routing map:
```
{
    "routing_key1": {
        "where": [
            "sink1",
            "sink2"
        ],
        "filter": {
            "type": "regex",
            "regex": "^prefix*"
        }
    },
    "routing_key2": {
        "where": [
            "sink2",
            "sink3"
        ]
    }
}
```

Messages with routing_key1 will be routed to sink1 and sink2. Before routing, if the message body does not have "prefix", it would be dropped. Similarly, messages with routing_key2 will be delivered to sink2 and sink3. For routing_key2, all messages will be sent to sink2 and sink3 because it doesn't have any filter.

# Unregistered routing key

For unregistered routing keys, all of them would be sent to 'default' sink in sink configuration.