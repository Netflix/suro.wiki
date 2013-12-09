A routing map defines where to send the message according to its routing key and filtering criteria. "Where" means which sinks a message should go to. Its format is JSON map with the routing key as the key and the routing information as the value including the following:

* where: list of sink ids
* filter: When the filter is applied to a message and its return value is true, the message will be routed to the specified sinks. Currently, three kinds of filters are supported: 
    * A regex filter that is applied on the string representation of messages
    * A XPath-based filter that can be applied to any Javabean-like object as well Java collection objects. It can be customized to support arbitrary payload encoding. Suro by default supports JSON encoded payload.
    * A routing key filter that applies regex patterns on routing key only 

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
        "where": [{
            "sink" : "sink2",
            "filter" : {
                 "type" : "xpath",
                 "filter" : "xpath(\"//customerInfo/country\") =~ \"(?i)^US\"",
                 "converter" : {
                      "type" : "jsonmap"
                 }
            }
        }, 
        {
            "sink" : "sink3",
            "filter" : {
                 "type" : "xpath",
                 "filter" : "xpath(\"//responseInfo/status\") >= 400",
                 "converter" : {
                      "type" : "jsonmap"
                 }
            }
        }]
    }
}
```

Messages with routing_key1 will be routed to sink1 and sink2. Before routing, if the message body does not have "prefix", it would be dropped. Similarly, messages with routing_key2 will be delivered to sink2 and sink3. For routing_key2, all messages will be sent to sink2 and sink3 because it doesn't have any filter.

# Unregistered routing key

For unregistered routing keys, all of them would be sent to 'default' sink in sink configuration.