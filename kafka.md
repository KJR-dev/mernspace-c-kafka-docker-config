### Create Kafka topic:

./kafka-topics.sh --create --topic product --bootstrap-server localhost:9092
./kafka-topics.sh --create --topic topping --bootstrap-server localhost:9092
./kafka-topics.sh --create --topic order --bootstrap-server localhost:9092

List Kafka topics:

./kafka-topics.sh --list --bootstrap-server localhost:9092

Get Topic details, partition counts etc.
./kafka-topics.sh --describe --bootstrap-server localhost:9092 --topic product
./kafka-topics.sh --describe --bootstrap-server localhost:9092 --topic topping
./kafka-topics.sh --describe --bootstrap-server localhost:9092 --topic order

Alter the topic, change partition:
./kafka-topics.sh --alter --bootstrap-server localhost:9092 --topic product --partitions 6
./kafka-topics.sh --alter --bootstrap-server localhost:9092 --topic topping --partitions 6
./kafka-topics.sh --alter --bootstrap-server localhost:9092 --topic order --partitions 6

Publish a message to Kafka topic

./kafka-console-producer.sh --bootstrap-server localhost:9092 --topic topping

Check messages in a topic
./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic product --from-beginning

./kafka-get-offsets.sh --bootstrap-server localhost:9092 --topic product
./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic order --from-beginning --partition 0

./kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic product \
  --from-beginning

./kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic order \
  --from-beginning

### Generate random CLUSTER_ID
node -e "console.log(require('crypto').randomUUID().replace(/-/g, ''))"