### Topic
Topics live with the Broker.
### Producer
Produces the messages based on the name of the Topic.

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
1. Zookeeper - This keeps metadata 
2. Kafka Broker.






