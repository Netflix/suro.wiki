Suro client is communicating with Suro server using Apache Thrift(version 0.7). Suro message payload is binary  formatted and supporting customizable SerDe and compression.

Message header will contain the following information:
* RoutingKey:
* tag list: Extra information of the client, By default the following tags are included:
** hostname: the name of machine
** app: the name of application which the machine is running
* SerDe: to reduce the size of header, instead of SerDe class name, this field is indicating the id of SerDe class. So, customizable SerDe class should not conflict with existing ids.
* Compression: 0 means no compression, 1 means LZF compression, which is default.

Message body is byte array where the Java object is serialized using SerDe and Compression.

Tag list, SerDe, Compression can be common information for a set of messages. In this case, Suro client can send MessageSet to the server, which is actual communication payload between client and server. MessageSet consists of same header of Message, and its body is compressed byte array of the list of message payloads.

You can create Message/MessageSet payload directly using MessgaeSetBuilder class.