# AMQP
To stream telemetry for a specific device or a group of devices, you can use WebSockets. This procedure is for streaming all telemetry of an entire application instance to an external application for data processing. For cloud to cloud integrations.

## Live Telemetry Streaming

> Disable Live Telemetry Streaming when you are not using AMQP to consume live telemetry streaming in your application.

First you need to turn on this feature in the Moonstone Kronos Portal Configuration section.
Navigate to **CONFIGURATION** -> **Settings** -> **Provision Application**
 
1. Check "**Live Telemetry Streaming**"
1. Set how long the telemetry would stay in the queue waiting for retrieval. When data is expired without client retrieval, they would be removed from the queue.
The queue can be accessed via AMQP protocol (https://www.amqp.org ). You need the following connection information
* Host: your-vm-ip
* Port: 5672
* Username: \<GatewayHid\>
* Password: \<API key\>
* Virtual Host: /pegasus
* Queue: app.\<ApplicationHid\>
You can find a list of AMQP client libraries in various programming languages here (http://www.rabbitmq.com/devtools.html )

