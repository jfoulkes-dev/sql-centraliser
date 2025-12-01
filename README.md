# SQL Centraliser

SQL Centraliser is a lightweight data-ingestion system for synchronising multiple on-premise SQL Server databases into a single consolidated analytical store. It is designed for environments where many isolated SQL databases must be aggregated securely and efficiently using outbound-only HTTP communication.

---

## Features

- **Multi-database synchronisation**  
  Collects data from numerous SQL Server instances and consolidates it into one central location.

- **Schema-aware ingestion**  
  Detects schema changes using hashing and versioning, applying schema updates only when required.

- **Chunk-based data transfer**  
  Sends compressed data batches over HTTPS for efficient and resilient transfer from on-prem environments.

- **Decoupled processing pipeline**  
  Utilises a message queue to separate data reception from ingestion, enabling reliability, retry handling, and horizontal scalability.

- **Modular architecture**  
  Separates concerns between the agent, central API, worker service, domain logic, and infrastructure.

- **Flexible storage options**  
  Supports writing into a central SQL database or a modern lakehouse storage layer.

- **Firewall-friendly design**  
  Requires only outbound communication from each on-premise location.

---

## Components

### Sync Agent
A lightweight .NET service installed alongside each source SQL Server database.

The agent:
- Discovers table schemas using SQL metadata
- Computes schema hashes to detect changes
- Sends new or updated schema definitions to the central API
- Extracts table data in batches
- Compresses each batch into a chunk
- Uploads chunks to the central API via HTTPS

---

### Central API
A secure HTTP endpoint that receives schema definitions and data chunks from agents.

The API:
- Registers and versions table schemas
- Stores incoming chunk files
- Publishes messages to the processing queue for downstream ingestion

---

### Message Queue
A pluggable queue layer (RabbitMQ, Azure Service Bus, etc.) used to decouple ingestion.

The queue:
- Provides durable message delivery
- Enables retry handling
- Allows ingestion to scale out across multiple workers

---

### Ingestion Worker
A background service that processes data chunks pulled from the message queue.

The worker:
- Fetches and decompresses chunk files
- Validates schema versions
- Applies schema changes to the central storage layer when necessary
- Loads incoming data into the consolidated analytical store

---

## License

SQL Centraliser is open-source and available under the MIT License.
