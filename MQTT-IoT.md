## MQTT 

The Standard for IoT MessagingMQTT (MQ Telemetry Transport) is a messaging protocol for communication between devices (M2M networks).

The protocol operates with a server-client topology.
What does it consist of?
In MQTT we have 3 basic elements, the broker, the publishers and the subscribers.

MQTT Broker : Essentially it is the server of the messaging system. It is the one that receives and manages the information. Well-known brokers are Mosquitto, HiveMQ, VernerMQ and others.
MQTT Publisher: It is the one that sends information to the server. It can be a sensor or a program, even a webpage.
MQTT Subscriber: It is the one that connects to the server and receives information.