docker compose up -d

docker compose restart trino

docker exec kafka sh -c 'cat > /tmp/kafka-client.properties <<EOF
security.protocol=SASL_PLAINTEXT
sasl.mechanism=SCRAM-SHA-512
sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="kafkaclient1" password="kafkaclient1-secret";
EOF'

docker exec kafka kafka-topics.sh \
  --bootstrap-server kafka:9093 \
  --command-config /tmp/kafka-client.properties \
  --create --if-not-exists --topic query_create --partitions 1 --replication-factor 1

docker exec kafka kafka-topics.sh \
  --bootstrap-server kafka:9093 \
  --command-config /tmp/kafka-client.properties \
  --create --if-not-exists --topic query_complete --partitions 1 --replication-factor 1

docker exec kafka kafka-topics.sh \
  --bootstrap-server kafka:9093 \
  --command-config /tmp/kafka-client.properties \
  --list

docker exec trino trino --execute "select 1"

docker exec kafka kafka-console-consumer.sh \
  --bootstrap-server kafka:9093 \
  --consumer.config /tmp/kafka-client.properties \
  --topic query_complete \
  --from-beginning \
  --max-messages 10 \
  --timeout-ms 5000
