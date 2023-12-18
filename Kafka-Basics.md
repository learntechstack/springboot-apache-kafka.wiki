### Topic
Topics live with the Broker.
### Producer
Produces the messages based on the name of the Topic.
Producer also has a layer called Partitioner, that determines which partition will be chosen for the outgoing message.

### Consumer:
The consumer will continuously keep on polling the topics for new messages.

### Message retention time:
Even if the message is consumed by the consumer, the message still resides in Kafka topics as per the defined message retention time.

### Topics and Partitions:
1. As we know a message is a record. The messages/record will actually reside in a partition. The topic can be divided into a number of partitions.
2. Each partition has it's own offset means that each partition will start from 0 and keep on growing as messages come to that particular partition.
3. Ordering is guaranteed only at the partition level.
4. All the records/messages that are coming to Kafka are persisted in a commit log file, like we have in databases, however here the commit log file is a distributed file.

## Setting up Kafka in Local
There are 2 major components with Kafka : 
1. Zookeeper - This keeps metadata of the Kafka Brokers and the client i.e. the Kafka consumers.
2. Kafka Broker- this is the server where the Kafka topics will actually reside, and in turn we know that the real message lives in the Kafka topics and persisted in the commit log file of the filesystem where the Kafka is installed.

Commands to follow for running the SETUP IN LOCAL:
`docker-compose up`

`docker exec -it kafka1 bash`

`kafka-topics --bootstrap-server kafka1:19092 \
             --create \
             --topic test-topic \
             --replication-factor 1 --partitions 1`

`docker exec --interactive --tty kafka1  \
kafka-console-producer --bootstrap-server kafka1:19092 \
                       --topic test-topic`

`docker exec --interactive --tty kafka1  \
kafka-console-consumer --bootstrap-server kafka1:19092 \
                       --topic test-topic \
                       --from-beginning`

#### Kafka producer with a key in the message.
The kafka message has 2 parts, Key:value. Key is optional part and value is mandatory.
Before the message is put into the partition of the topic, there is a partitioner in between that reads the message, if the message has got the key, it will apply some hashing technique and the related messages will end up in the same partition, this will guarantee the ordering of the messages if this is required by the consumer. Otherwise the partitioner follows the round robin approach and will push the messages one by one into the different partitions.

Commands to publish the messages with key and value.
`docker exec --interactive --tty kafka1  \
kafka-console-producer --bootstrap-server kafka1:19092 \
                       --topic test-topic \
                       --property "key.separator=-" --property "parse.key=true"`

`docker exec --interactive --tty kafka1  \
kafka-console-consumer --bootstrap-server kafka1:19092 \
                       --topic test-topic \
                       --from-beginning \
                       --property "key.separator= - " --property "print.key=true"`

Consumer messages using the consumer group:
`docker exec --interactive --tty kafka1  \
kafka-console-consumer --bootstrap-server kafka1:19092 \
                       --topic test-topic --group console-consumer-41911\
                       --property "key.separator= - " --property "print.key=true"`

Consume Messages with Headers:
`sudo docker exec --interactive --tty kafka1  kafka-console-consumer --bootstrap-serve
r kafka1:19092 --topic test-topic   --from-beginning --property "print.headers=true" --property "print.timestamp=true" --property "print.key=true" `


### Consumer Offsets:

The consumer should have a group.id associated with it.
There are 3 ways in which a consumer can consume the messages:
1. From beginning
2. Latest: which means only the messages that are produced after the consumer is spun up.
3. specific offset: This option is available only programatically.

Once the consumer consumes the messages to a specific offset, it commits the offset value in the **_consumer_offsets** topic, this is an internal topic.

## Consumer Groups:
The consumer groups are responsible for scalable message consumption. Keeping the same group id, we can spin up different instances of the consumer and divide the partitions, so now all consumers of the consumer group will simultaneously consume messages from the partition.
The poller thread in consumer is always a single threaded application, so regardless of how many partitions of the topic, a single consumer will always poll using a single thread.
The various applications who are consuming from the same Kafka topic should have different consumer group id, so that the process the messages accordingly.
Kafka broker is the one who manages the consumer groups.


### General Kafka Commands:
**To list all the topics in the broker:**

`docker exec --interactive --tty kafka1  \
kafka-topics --bootstrap-server kafka1:19092 --list
`
**List the consumer groups:**

`docker exec --interactive --tty kafka1  \
kafka-consumer-groups --bootstrap-server kafka1:19092 --list`

**Consumer Groups and their offset**

`docker exec --interactive --tty kafka1  \
kafka-consumer-groups --bootstrap-server kafka1:19092 \
--describe --group console-consumer-41911`

**Describe all Kafka topics:**

`docker exec --interactive --tty kafka1  \
kafka-topics --bootstrap-server kafka1:19092 --describe`

**Command to describe specific Kafka topics**

`docker exec --interactive --tty kafka1  \
kafka-topics --bootstrap-server kafka1:19092 --describe \
--topic test-topic`

**Command to alter topic partitions**
`docker exec --interactive --tty kafka1  \
kafka-topics --bootstrap-server kafka1:19092 \
--alter --topic test-topic --partitions 40`

## Commit Log and Retention policy:

The messages that are written to the topic in the partition are persisted in the commit log files that are present in the file system of the kafka broker. The number of log files created is equal to the number of partitions.
The consumer can see the message only after the message is committed to the log file.
All of the properties lie in a file called server.properties, that is present in the file system where the kafka broker is installed.

### Retention policy:
The value can be configured using the log.retention.hours property in the server.properties file.
The default retention time is 168 hours.

## Kafka as Distributed Streaming system:
A Kafka cluster is a combination of more than one broker.
When client has to persist some message, it will always invoke the leader of the partition. Who is the leader in the cluster is someone who joins the cluster initially.
When the consumer starts consuming, the poll will go to all the partitions of the topic.

### Consumers with group-id
If there are more than one instances of the same consumer with similar group-id, then the message consumption can be scaled, because now the different instances of the same group id will consume the messages from different partitions.


### Data loss handling:

Replication factor: The number of copies of the message, 3 means 1 origin and 2 other copies.
The messages will be stored in different brokers of the cluster. When the cluster is formed, one of the broker will be the controller or the leader node. In case of failure, that node determines which other broker node will become the leader of the partition and where will the replica reside.

### In Sync Replica
The number of nodes that are in sync in real time.
The recommended value is more than 1 and the Ideal condition should be ISR= Replication factor.

If a topic is set up with the In sync replica property set to a value greater than 1, then the producer will not be able to produce messages if the minimum required brokers are not up.
While publishing the message, the producer will receive an error, because Kakfa is not able to guarantee the minimum replication required.







 
























