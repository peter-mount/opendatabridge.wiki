The following is an example config.xml to connect to Network Rail's [NROD](https://wiki.openraildata.com/index.php?title=About_the_Network_Rail_feeds) realtime feeds and submit them to RabbitMQ.

All you need to do is fill in the blanks:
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

  <activemq hostname="datafeeds.networkrail.co.uk" port="61619">
    <credentials>
      <username>myemail@example.com</username>
      <password>mypassword</password>
    </credentials>

    <topic topic="TD_ALL_SIG_AREA">
      <bridge routingKey="nr.td.all"/>
    </topic>

    <topic topic="TRAIN_MVT_ALL_TOC">
      <bridge routingKey="nr.trust.mvtall"/>
    </topic>

    <topic topic="RTPPM_ALL">
      <bridge routingKey="nr.rtppm"/>
    </topic>

  </activemq>

</config>
```

Here we define the RabbitMQ instance and then the remote ActiveMQ instance with the relevant credentials. In this example the clientId is your username. If you want to set an alternate clientId then you can set your own by adding the `clientId="myId"` attribute to the activemq element.

Inside the activemq element there are three topic's declared, one for the TD, TRUST and RTPPM feeds and here we define the bridge which sends the messages to rabbit with specific routing key when submitting them to RabbitMQ.

See the [[Configuration]] page for the full config available.