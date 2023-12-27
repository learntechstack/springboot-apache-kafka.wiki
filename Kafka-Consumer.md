## Kafka Consumer and its working

Kafka Consumer can poll from multiple topics based on the settings.

There are 2 ways for the consumer.

MessageListenerContainer : which is an interface.
            There are 2 implementations to it.   KafkaMessageListenerContainer and ConcurrentMessageListenerContainer.

2. We can use the @KafkaListener Annotation:
     Uses ConcurrentMessageListenerContainer behind the scene.

The listener that is configured in the Kafka Consumer will poll the Kafka topic. If the implemented class is KafkaMessageListenerContainer, then the polling is single threaded. However using the Concurrent approach we can have multiple listener using multiple threads and polling the topic.

The @KafkaListener Annotation is the best way to leverage the concurrent polling feature.




