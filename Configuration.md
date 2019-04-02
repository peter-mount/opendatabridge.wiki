The bridge is configured using a single xml file.

# config.xml
The file starts with a single rabbitmq element declaring the destination message broker:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- test configuration -->
<config xmlns="http://area51.dev/xsd/amqrabbitbridge/v1">

  <rabbitmq hostname="rabbit.example.com">
    <credentials>
      <username>guest</username>
      <password>guest</password>
    </credentials>
  </rabbitmq>

</config>
```

After the rabbitmq definition we then need to define one or more activemq elements which will be used as the source message broker(s).

Each one of these will also contain one or more topic or queue definitions which will be the remote sources on that broker. Within each topic or queue we then declare one or more consumers. When a message is received from the source, each consumer will receive that message.

```xml
  <activemq hostname="datafeeds.networkrail.co.uk" port="61619">
    <credentials>
      <username>remote user</username>
      <password>remote password</password>
    </credentials>

    <topic topic="TD_ALL_SIG_AREA">
      <log label="record nr.td"/>
      <graphite metric="feeds.nr.td" metricNameInBody="true"/>
      <bridge routingKey="nr.td.all"/>
    </topic>

  </activemq>
```

# Schema documentation

The primary documentation for this file is in the [config.xsd](https://github.com/peter-mount/opendatabridge/blob/master/src/main/xsd/config.xsd) schema but this page makes that easier to read.

The following show the available attributes for the main elements within the configuration.
The consumers for topic's and queue's are defined separately on the [[Consumers]] page.

## activemq
Defines a source ActiveMQ instance

<table>
<tr><th>Attribute</th><th>Required</th><th>Default</th><th>Description</th></tr>
<tr><td>hostname</td><td>yes</td><td></td><td>The remote hostname</td></tr>
<tr><td>port</td><td>optional</td><td>61616</td><td>The port ActiveMQ is listening on</td><tr>
<tr><td>clientId</td><td>optional</td><td>the username</td><td>clientId for durable subscribers</td></tr>
<tr><td>disabled</td><td>optional</td><td>false</td><td>If true then this broker definition will be ignored</td></tr>
</table>
Contains:

* credentials element holding the username/password
* one or more topic or queue elements defining the source topic or queue to receive messages

## credentials
The credentials that a message broker (activemq or rabbitmq) needs to authenticate. It consists of two child elements:
* username - the remote username
* password - the remote password

## rabbitmq
Defines the destination RabbitMQ instance

<table>
<tr><th>Attribute</th><th>Required</th><th>Default</th><th>Description</th></tr>
<tr><td>hostname</td><td>yes</td><td></td><td>The remote hostname</td></tr>
<tr><td>port</td><td>optional</td><td>5672</td><td>The port RabbitMQ is listening on</td><tr>
<tr><td>vhost</td><td>optional</td><td>/</td><td>The vhost</td></tr>
</table>
Contains:

* credentials element holding the username/password

# queue
Defines a remote queue in ActiveMQ that we want to subscribe to

<table>
<tr><th>Attribute</th><th>Required</th><th>Default</th><th>Description</th></tr>
<tr><td>queue</td><td>yes</td><td></td><td>The remote queue name</td></tr>
</table>
Contains one or more consumer definitions

# topic
Defines a remote topic in ActiveMQ that we want to subscribe to

<table>
<tr><th>Attribute</th><th>Required</th><th>Default</th><th>Description</th></tr>
<tr><td>topic</td><td>yes</td><td></td><td>The remote topic name</td></tr>
</table>
Contains one or more consumer definitions
