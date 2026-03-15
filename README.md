# Kafka - Intro via mini Project

Kafka is a distributed event store and stream processing platform.
It allows for scalibility within a microservice architecture and building streaming data pipelines.

Three main parts of a kafka system - 
Producer - Anything that produces data.
Cluster - collection of servers(kafka brokers)
Consumers - end consumers of the data

Kafka developers redesigned Kafka to manage its own metadata and coordination internally using KRaft, and got rid of zookeeper.

Topic - is a logical bucket inside a kafka broker. Ex a topic for Order created, order shipped, order delivered etc.
A topic can contain multiple partitions within it. A partition in Apache Kafka is a sub-division of a topic that stores messages in an ordered log. Partitions allow Kafka to scale horizontally and process data in parallel.

# Stock market real time data pipeline using kafka

![alt text](image-4.png)



