# Real-Time Stock Market Data Pipeline with Apache Kafka

This project demonstrates how to build a real-time data streaming pipeline using Apache Kafka and AWS analytics services. 

## 📖 Introduction to Kafka

Apache Kafka is a distributed event store and stream processing platform. It allows for scalability within a microservice architecture and is the backbone for building robust streaming data pipelines.

**Three main components of a Kafka system:**
* **Producer:** Anything that produces and sends data to the cluster.
* **Cluster:** A collection of servers (Kafka brokers) that store and manage the data.
* **Consumers:** The end applications or services that read and process the data.

*Note: Kafka developers recently redesigned the architecture to manage its own metadata and coordination internally using **KRaft**, officially removing the dependency on Zookeeper.*

### Key Concepts
* **Topic:** A logical bucket inside a Kafka broker. For example, you might have separate topics for `order_created`, `order_shipped`, and `order_delivered`. A topic can contain multiple partitions.
* **Partition:** A sub-division of a topic that stores messages in an ordered log. Partitions are what allow Kafka to scale horizontally and process data in parallel across multiple brokers.

---

## 🏗️ Architecture: Stock Market Real-Time Pipeline

![Architecture Diagram](image-4.png)

This project simulates a real-time stock market feed and processes the data through the following pipeline:

1.  **Data Source:** A static dataset containing historical stock market data.
2.  **Data Producer:** A Python script reads the dataset and pushes it to Kafka, simulating real-time data streaming.
3.  **Message Broker:** Apache Kafka (hosted on an Amazon EC2 instance) receives and temporarily stores the streaming data.
4.  **Data Storage:** The data is consumed from Kafka and loaded into an **Amazon S3 Bucket** for scalable data lake storage.
5.  **Data Cataloging:** **AWS Glue Crawlers** automatically scan the S3 bucket to infer the data schema and populate the **AWS Glue Data Catalog**.
6.  **Analytics:** **Amazon Athena** is used to run standard SQL queries directly against the streaming data stored in S3.

---

## 🚀 Starting Kafka in Ec2

We are running the Kafka broker on an Amazon EC2 instance using Docker and KRaft (bypassing the need for Zookeeper).

### Starting the Kafka Environment

**1. Spin up the cluster**
Create a `docker-compose.yml` file on your EC2 instance with the following configuration. This setup defines two listeners: an internal one for Docker/EC2 and an external one allowing outside applications to produce and consume messages.

```yaml
services:
  kafka:
    image: bitnamilegacy/kafka:3.9.0-debian-12-r0
    ports:
      - "9092:9092"
      - "9094:9094"
    volumes:
      - "kafka_data:/bitnami"
    environment:
      # KRaft settings
      - KAFKA_CFG_NODE_ID=0
      - KAFKA_CFG_PROCESS_ROLES=controller,broker
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@localhost:9093

      # Listeners - INTERNAL for the EC2/Docker, EXTERNAL for remote access
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093,EXTERNAL://:9094
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092,EXTERNAL://<EC2_publicip>:9094
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,EXTERNAL:PLAINTEXT

      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER
      - KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT
      - ALLOW_PLAINTEXT_LISTENER=yes
volumes:
  kafka_data:
    driver: local
```
Run the following command in the same directory as the file to start Kafka in the background:
```bash
docker-compose up -d
```

Using port 9092 to access kafka instace from the EC2 machine itself and 9094 to access it from my laptop

Create a topic by executing the following command 
```bash
docker exec -it <container_id> /opt/bitnami/kafka/bin/kafka-topics.sh \
--create \
--bootstrap-server localhost:9092 \
--topic <topic_name> \
--partitions 3 \
--replication-factor 1
```
*(Note: You can find kafka container ID by running `docker ps`)*

**2. Start the Producer** Open a terminal and run the following command to start the interactive console producer:
```bash
docker exec -it <container_id> /opt/bitnami/kafka/bin/kafka-console-producer.sh \
--bootstrap-server localhost:9092 \
--topic <topic_name>
```

**3. Start the Consumer** Open a terminal and run the following command to start the interactive console consumer:
```bash
docker exec -it <container_id> /opt/bitnami/kafka/bin/kafka-console-consumer.sh \
--bootstrap-server localhost:9092 \
--topic <topic_name> \
--from-beginning
```


## 📤 Output in AWS Athena

![Output](output.png)