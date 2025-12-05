# SQL Centraliser

SQL Centraliser is a lightweight, firewall-friendly data ingestion system built to synchronise multiple on-premise SQL Server databases into a single consolidated analytical store. Each site runs a small Sync Agent service that pushes data outbound over HTTPS to a central API. No inbound connectivity or VPNs are required.

SQL Centraliser is ideal for environments where many isolated SQL databases must be centrally analysed, monitored, or reported on, without complex integration work.

---

## Features (v1)

### Multi-database synchronisation
Each site installs a Sync Agent that extracts data from its local SQL Server instance and securely uploads it to the central service.

### Outbound-only communication
Agents communicate over HTTPS using outbound requests only. No firewall changes are required.

### Lightweight Sync Agent
A cross-platform .NET service that:

- Connects to the local SQL Server database  
- Reads and transfers data in batches  
- Authenticates using an Agent ID + API key  
- Runs on a schedule defined centrally  
- Logs local activity for diagnostics  

### Central API and Admin UI
A unified ASP.NET Core application that provides:

- A protected admin portal secured with ASP.NET Identity  
- Agent creation and API key management  
- Sync policy configuration per agent  
- Table selection configuration per agent  
- Visibility into sync history, last seen timestamps, and logs  

### Secure agent authentication
Agents authenticate using:

- **AgentId**  
- **API Key** (hashed centrally, stored in plaintext only on the agent machine)  

Local SQL database credentials never leave the agent server.

### Central metadata storage
A PostgreSQL database stores:

- Identity tables (users, roles)  
- Agents and API keys  
- Sync policies  
- Table selection per agent  
- Sync run history and logs  

The central metadata layer never stores connection strings or passwords.

### Minimal infrastructure requirements
No queues, event buses, or distributed processing layers are needed for v1. All ingestion is handled directly by the Central API.

---

## Sync Policy (When the agent syncs)

Each agent has a centrally defined sync policy that determines *when* it should run.

Fields include:

- **IsEnabled**  
  Enables or disables syncing for the agent.

- **SyncMode**  
  One of:  
  - `"Manual"` – agent runs only when explicitly triggered  
  - `"Interval"` – agent runs every N minutes  
  - `"Daily"` – agent runs once per day at a scheduled UTC time  

- **IntervalMinutes**  
  Used when `SyncMode == "Interval"`.

- **DailyTimeUtc**  
  Used when `SyncMode == "Daily"`.

The agent downloads its policy via the `/api/agent/config` endpoint and enforces it locally.

---

## Table Selection (What the agent syncs)

The central UI allows defining which tables each agent should sync.

For each agent, the metadata includes:

- Schema name (e.g. `dbo`)  
- Table name (e.g. `Assets`)  
- Sync mode (`Full` for v1)  
- Enabled/disabled flag  

Agents only extract and upload data from tables explicitly selected for them.

This allows:

- Different agents to sync different sets of tables  
- A centralised and controlled ingestion model  
- Incremental introduction of new tables  

---

## Agent Configuration (Local)

Each agent stores only its *local* database connection details and credentials.  
These do not leave the machine.

Example `config.json`:

    {
      "agentId": "YOUR_AGENT_ID",
      "apiKey": "YOUR_AGENT_API_KEY",
      "database": {
        "server": "SQL01",
        "name": "EquipProd",
        "authenticationMode": "SqlAuth",
        "user": "syncuser",
        "password": "secret",
        "encrypt": true,
        "trustServerCertificate": false
      }
    }

The Sync Agent builds its own SQL connection string from these structured fields.  
The central system never stores or receives database passwords.

---

## Component Overview

### Sync Agent
A lightweight .NET background service that:

- Loads local configuration  
- Pulls sync policy and table selections from central  
- Extracts data from SQL Server  
- Sends data batches over HTTPS  
- Reports sync status and health  

### Central API & Admin UI
An ASP.NET Core application providing:

- Authenticated admin interface via ASP.NET Identity  
- Endpoints for receiving batches, registering agents, and serving config  
- Management of sync policies and table selections  
- Logging and sync history tracking  

### Metadata Database
Stores:

- Agents  
- API keys (hashed)  
- Sync policies  
- Table selections  
- Sync run history  
- Identity tables for admin authentication  

---

## License

SQL Centraliser is open source and available under the **MIT License**.
