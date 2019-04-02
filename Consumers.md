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

## graphite
graphite will keep a count of the messages received over a period of time and submits them to graphite over the same RabbitMQ connection.

Note:

1. This requires that you have an instance of carbon configured to connect to the same RabbitMQ broker.
1. If carbon.conf has AMQP_METRIC_NAME_IN_BODY set to true then this also needs to be set to true
so that the metric name is included in the message body, e.g. "metric value timestamp".
If this is set to false then the body is just "value timestamp".
In either case, the metric name is in the routing key.

The default period for submitting to graphite/carbon is 10 seconds.

<table>
<tr><th>Attribute</th><th>Required</th><th>Default</th><th>Description</th></tr>
<tr><td>metric</td><td>yes</td><td></td><td>the metric name within Graphite/Carbon</td></tr>
<tr><td>exchange</td><td>optional</td><td>graphite</td><td>the exchange to publish to</td></tr>
<tr><td>metricNameInBody</td><td>optional</td><td>false</td><td>See notes above</td></tr>
<tr><td>period</td><td>optional</td><td>10</td><td>The period in seconds between each count being submitted</td></tr>
<tr><td>initialDelay</td><td>optional</td><td>period</td><td>The initial period in seconds before the first count is submitted.</td></tr>
</tr>
</table>

## log
log will keep a count of the messages received over a period of time and write those values to the console.
The default period for writing to the log is 60 seconds.

This was originally used to submit metrics to Amazon Cloud Watch as that can extract metrics from an application's logs.

<table>
<tr><th>Attribute</th><th>Required</th><th>Default</th><th>Description</th></tr>
<tr><td>label</td><td>yes</td><td></td><td>Text to prefix the message count in the log</td></tr>
<tr><td>min</td><td>optional</td><td>1</td><td>
              The minimum value this monitor will log events.
              The default is 1 so we don't spam the logs.
</td><tr>
<tr><td>period</td><td>optional</td><td>60</td><td>The period in seconds between each count being logged</td></tr>
<tr><td>initialDelay</td><td>optional</td><td>period</td><td>The initial period in seconds before the first count is logged.</td></tr>
</tr>
</table>
