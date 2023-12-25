Kafka Template:

Kafka Template is just like a jdbc template that is used to interact with Kafka Topics. In spring's website we can get the documentation of the Kafka Templates.

## Record journey:

The KafkaTemplate.send() goes through the journey of, first having a Serializer. It is important to define the key.serializer and value.serializer.
Then the record will go through the partitioner which will decide which partition the record will be taken to. Then the Record accumulator will first accumulate the record, before hitting the Kakfa cluster, this ensures that the kafka cluster is not getting bombarded with a lot of requests.
The record accumulator has record batch inside it, which are equal to the number of partitions in the topic.

### Configuring the Kafka Template: 
There are a few parameters for this.

Kafka Admin is a class that is part of the SpringKafka. This can be used to create the topics programmatically.
the steps involved in that:

1. Create a Kafka Admin bean. (This can be configured on the application.yml of the application)
2. Create a topic bean.

Once these two are created and the application is restarted, there will be a topic created by the application. We can initialise a consumer that can read from this topic and can get the values.
Consuming message from the topic can be done using the below command:
`docker exec --interactive --tty kafka1  \
kafka-console-consumer --bootstrap-server kafka1:19092 \
                       --topic test-topic \
                       --from-beginning`

## Sending messages to the Kafka topic.
Now to send messages to the Kafka topics, we can make use of the **Kafka Templates**. Kafka template can be thought of as a normal JDBC template which is being used to connect with the database.
Kafka template has got a number of methods that will allow us to send messages to the topic.
The send methods to the topic using the Kafka template are actually async calls, which means they are non blocking calls and they return completable future ( introduced in java 8) and they are non blocking feature.

However when the send method is used, the first time when the kafka template tries to connect with the topic, the first call is always a blocking call where it tries to get the metadata of the topic, once this call is established then the calls are async calls.

To make the call blocking, You can use .get().

Rather than using the (key, value, topic) in the send method. We can also explore the option of **ProducerRecord**. The producer record, can have headers also in it.










