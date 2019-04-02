Each source topic or queue contains one or more consumers. When a message is received from the source then each consumer receives that message in the order that they are defined under:

For example:
```xml
    <topic topic="darwin.pushport-v16">
      <log label="record nre.darwin.pushport-v16"/>
      <graphite metric="feeds.nre.darwin.pushport-v16" metricNameInBody="true"/>
      <bridge routingKey="nre.darwin.pushport-v16" gzip="true"/>
    </topic>
```

here we have three consumers defined:
* log will write a message count to the console once a minute
* graphite will submit a message count to graphite/carbon once every 10 seconds
* bridge submits the message, with some processing, to a rabbitMQ exchange

For the main configuration see the [[Configuration]] page.

## bridge
This is obviously the most common consumer as it performs the actual bridge between ActiveMQ and RabbitMQ.

<table>
<tr><th>Attribute</th><th>Required</th><th>Default</th><th>Description</th></tr>
<tr><td>exchange</td><td>optional</td><td>amq.topic</td><td>The exchange to publish to</td></tr>
<tr><td>routingKey</td><td>yes</td><td></td><td>The routingKey to add to every message</td><tr>
<tr><td>gzip</td><td>optional</td><td>false</td><td>If true then all binary messages will be decompressed</td></tr>
</tr>
</table>
