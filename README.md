# Kafka Cluster Setup

Apache Kafka clusters with 1, 3 or 6 brokers in KRaft mode (no ZooKeeper).
Run them with Docker or Podman (compose), with optional Kafka UI and Schema Registry.

## Choose your setup

Each setup has its own branch. Click a branch to open it. The `main` branch has no setup files.

| Setup | 1 broker | 3 brokers | 6 brokers |
| --- | --- | --- | --- |
| Broker only | [1-broker](../../tree/1-broker) | [3-broker](../../tree/3-broker) | [6-broker](../../tree/6-broker) |
| Broker + UI | [1-broker-ui](../../tree/1-broker-ui) | [3-broker-ui](../../tree/3-broker-ui) | [6-broker-ui](../../tree/6-broker-ui) |
| Broker + UI + Schema Registry | [1-broker-ui-sr](../../tree/1-broker-ui-sr) | [3-broker-ui-sr](../../tree/3-broker-ui-sr) | [6-broker-ui-sr](../../tree/6-broker-ui-sr) |

Branch names follow `<count>-broker[-ui][-sr]`, where `ui` is Kafka UI and `sr` is Schema Registry.

## Which one should I use?

- **1 broker:** local development and quick tests. No replication or failover.
- **3 brokers:** testing replication and what happens when a broker fails.
- **6 brokers:** testing larger clusters and how partitions spread across brokers.

## Prerequisites

Install ```Git``` and **one** of these:

| Option | You need |
| --- | --- |
| Docker | Docker Engine and Docker Compose |
| Podman | Podman and podman-compose |

Use the latest stable version of Docker and Docker Compose, or Podman and podman-compose.

Check your installation:

```bash
# Docker
docker --version
docker compose version

# Podman
podman --version
podman-compose --version
```

### Disk space

Approximate free space needed:

| Setup | 1 broker | 3 brokers | 6 brokers |
| --- | --- | --- | --- |
| Broker only | 2 GB | 4 GB | 7 GB |
| Broker + UI | 3 GB | 5 GB | 8 GB |
| Broker + UI + Schema Registry | 4 GB | 6 GB | 9 GB |

This covers the container images plus 1 GB of Kafka data per broker, rounded up. All brokers share one Kafka image, so extra brokers only add data. Allow more space if you store more messages.

## Quick start

**1. Clone the branch you want.** This example uses `3-broker-ui`:

```bash
git clone -b 3-broker-ui --single-branch https://github.com/suwe-dev/kafka-cluster-setup.git
cd kafka-cluster-setup
```

**2. Start it:**

```bash
# Docker
docker compose -f kafka-cluster.yml up -d

# Podman
podman-compose -f kafka-cluster.yml up -d
```

**3. Open Kafka UI** (`-ui` and `-ui-sr` branches only): http://localhost:9000

**4. Stop it:**

```bash
# Docker
docker compose -f kafka-cluster.yml down

# Podman
podman-compose -f kafka-cluster.yml down
```

To also delete all Kafka data, add `-v` at the end, after `down`.

See the README in your chosen branch for the detailed steps.

> Run one setup at a time. They use the same ports.

## Cluster layout

| Cluster size | Controller + broker | Broker only |
| --- | --- | --- |
| 1 broker | Node 1 | None |
| 3 brokers | Nodes 1-3 | None |
| 6 brokers | Nodes 1-3 | Nodes 4-6 |

Controllers manage the cluster. Brokers store and serve messages.

## Default ports

| Service | Address | Available in |
| --- | --- | --- |
| Broker 1 | `localhost:29092` | All setups |
| Broker 2 | `localhost:29094` | 3 and 6 brokers |
| Broker 3 | `localhost:29096` | 3 and 6 brokers |
| Broker 4 | `localhost:29098` | 6 brokers |
| Broker 5 | `localhost:29100` | 6 brokers |
| Broker 6 | `localhost:29102` | 6 brokers |
| Kafka UI | http://localhost:9000 | `-ui` and `-ui-sr` branches |
| Schema Registry | http://localhost:9090 | `-ui-sr` branches |

## Connect your app

Use the bootstrap servers for your cluster size:

| Cluster size | Bootstrap servers |
| --- | --- |
| 1 broker | `localhost:29092` |
| 3 brokers | `localhost:29092,localhost:29094,localhost:29096` |
| 6 brokers | `localhost:29092,localhost:29094,localhost:29096,localhost:29098,localhost:29100,localhost:29102` |

`NOTE:` For 6 brokers, three addresses are enough. The client finds the other brokers by itself.

These examples use 3 brokers. For another size, change the server list.

**Java** (`org.apache.kafka:kafka-clients`)

```java
props.put("bootstrap.servers", "localhost:29092,localhost:29094,localhost:29096");
```

**Python** (`confluent-kafka`)

```python
config = {"bootstrap.servers": "localhost:29092,localhost:29094,localhost:29096"}
```

**TypeScript** (`@confluentinc/kafka-javascript`)

```typescript
const kafka = new KafkaJS.Kafka({ kafkaJS: { brokers: ["localhost:29092", "localhost:29094", "localhost:29096"] } });
```

**Go** (`github.com/confluentinc/confluent-kafka-go/v2/kafka`)

```go
config := &kafka.ConfigMap{"bootstrap.servers": "localhost:29092,localhost:29094,localhost:29096"}
```

> These addresses work for apps running on your machine. An app running in a container on the same network should use the broker's container name and internal port, such as `kafka-broker-1:9092`.

## License

[MIT](LICENSE)