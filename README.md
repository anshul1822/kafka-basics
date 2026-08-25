# Kafka Basics - Event-Driven Messaging System

A practical implementation of **Apache Kafka producer-consumer patterns** with Python, demonstrating event-driven architecture concepts with Docker Compose deployment.

---

## Architecture

```text
Producer (Python)  --->  Kafka Broker (Docker)  --->  Consumer/Tracker (Python)
                              |
                              v
                         Zookeeper (Docker)
```

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3 |
| Messaging | Apache Kafka |
| Orchestration | Docker Compose |
| Patterns | Producer-Consumer, Event-Driven |

---

## What This Demonstrates

### Distributed Systems Concepts
- **Producer-Consumer pattern** - Decoupled message production and consumption
- **Event-driven architecture** - Components communicate via events, not direct calls
- **Asynchronous processing** - Producer doesn't wait for consumer to process
- **Message durability** - Kafka persists messages to disk for reliability
- **Horizontal scalability** - Add more consumers to increase throughput

### Kafka Fundamentals
- Topic creation and configuration
- Message serialization/deserialization
- Consumer group management
- Offset tracking and replay capability

---

## Setup and Run

```bash
# Start Kafka and Zookeeper
docker-compose up -d

# Run producer (sends messages)
python producer.py

# Run tracker/consumer (processes messages)
python tracker.py
```

## Docker Compose Services

| Service | Port | Description |
|---------|------|-------------|
| Zookeeper | 2181 | Kafka coordination |
| Kafka Broker | 9092 | Message broker |

---

## Use Cases

This pattern is used in production for:
- Real-time event streaming (user activity, logs)
- Microservice communication (order placed -> inventory update -> notification)
- Data pipeline ingestion (ETL from multiple sources)
- Async task processing (email sending, report generation)

---

## Related Concepts
- Message Queues (RabbitMQ comparison)
- Event Sourcing
- CQRS (Command Query Responsibility Segregation)
- Stream Processing (Kafka Streams, Flink)

---

## License
MIT
