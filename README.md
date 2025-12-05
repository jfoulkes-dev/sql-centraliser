# SQL Centraliser

SQL Centraliser is a lightweight, on-premise–friendly data ingestion system designed to synchronise multiple SQL Server databases into a single consolidated analytical store. It provides a secure and simple architecture where each customer/site runs a local Sync Agent that pushes data outbound only, allowing safe deployment behind firewalls with no inbound connectivity.

SQL Centraliser is ideal for organisations with many isolated SQL databases that need to be centrally analysed, reported on, or monitored without complex integration overhead.

---

## Features (v1)

### ✔ Multi-database synchronisation
Each site installs a small Sync Agent that extracts data from its local SQL Server database and securely uploads it to the central service.

### ✔ Outbound-only communication
No ports need to be opened. Agents communicate with the central API using outbound HTTPS only.

### ✔ Lightweight Sync Agent
A cross-platform .NET service that:
- Connects to the local SQL Server database
- Reads and sends data in batches
- Authenticates using Agent ID + API Key
- Respects local configuration
- Runs on a schedule or continuously

### ✔ Central API with Admin UI
A single ASP.NET Core application providing:
- Public endpoints for agents to upload sync batches
- Secure admin-only UI (protected with ASP.NET Identity)
- Management of agents (create, enable/disable, rotate keys)
- Visibility into sync status and history
- Storage of sync metadata in a central PostgreSQL database

### ✔ Secure agent authentication
Agents authenticate using:
- **AgentId**
- **API Key (hashed centrally, plain only stored locally)**  
No database credentials ever leave the local machine.

### ✔ Simple, extensible metadata store
The central database stores:
- Agents  
- API key hashes  
- Sync run history  
- Upload logs  
- Basic configuration for how each agent should sync  

(Local SQL Server connection strings remain on the agent machine only.)

### ✔ Minimal infrastructure requirements
No message queues, event buses, or distributed compute required for v1.  
Designed to run on a single VM or container.

---


**Agent Responsibilities**
- Reads local config (`AgentId`, `ApiKey`, connection string)
- Connects to local SQL Server
- Extracts data in batches
- Sends batches over HTTPS to central API
- Logs local activity

**Central API Responsibilities**
- Validates agent authentication
- Receives sync batches
- Writes metadata into central store
- Provides web UI for admins
- Handles agent registration and key management

---

## Components

### 🔹 Sync Agent
A lightweight background service installed alongside each source database.

The agent:
- Loads its config from a local JSON file
- Connects to SQL Server using the local connection string
- Pulls data incrementally (v1: simple batch extraction)
- Uploads batches to the central API
- Runs on an interval or continuous loop
- Stores no secrets beyond its local DB credentials

### 🔹 Central API & Admin UI
A unified ASP.NET Core application providing:
- Identity-protected admin interface
- REST API endpoints for agent communication
- CRUD operations for agents
- Secure API key generation and hashing
- Sync logging and status dashboards

The admin UI uses ASP.NET Identity and ships with a seeded default admin account.

### 🔹 Central Metadata Database
Stores:
- Identity tables (users, roles)
- Agent definitions
- API key hashes
- Sync run history
- Upload metadata
- Configuration objects

Does **not** store:
- Local SQL connection strings  
- Local credentials  
- Server/database names (v1)

---

