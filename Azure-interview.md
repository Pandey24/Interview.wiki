### Types of Azure Functions
Azure Functions can be classified based on triggers (HTTP, Timer, Blob, Queue, Service Bus, Cosmos DB, Event Hub, Event Grid), based on hosting plans (Consumption, Premium, Dedicated), and also whether they are stateless or durable (stateful).

1. By Trigger Type (how they get executed)

* HTTP Trigger → Runs when an HTTP request hits (like APIs, webhooks).

* Timer Trigger → Runs on a schedule (like CRON jobs).

* Blob Trigger → Runs when a file is uploaded/changed in Blob Storage.

* Queue Trigger → Runs when a new message appears in a Storage Queue.

* Service Bus Trigger → Runs when a message arrives in Service Bus Queue/Topic.

* Cosmos DB Trigger → Runs when data changes in a Cosmos DB collection.

2. By Hosting Plan (how they scale & cost)

Consumption Plan → Auto-scale, pay per execution.

Premium Plan → Dedicated, VNet support, high perf.

Dedicated (App Service) Plan → Fixed resources, runs alongside App Services.

3. By State

Stateless Functions → Default, each run is independent.

Durable Functions → Stateful, used for workflows/orchestration.

***

Durable Function

An extension of Azure Functions.

Lets you write stateful workflows in a serverless environment.

Provides orchestration features:

Chaining (functions run in sequence).

Fan-out/Fan-in (parallel execution, then aggregate results).

Async HTTP APIs (long-running operations).

Human interaction (wait for approval).

State is maintained by Durable Task Framework, using Azure Storage behind the scenes.

Execution can last minutes, hours, or even days.

Example use case:

Order processing workflow (validate order → charge payment → send invoice → notify shipping).

Long-running approval process (waiting for manager approval).

Data aggregation from multiple sources before returning a result.


<html>
<body>

Feature | Azure Function | Durable Function
-- | -- | --
Nature | Stateless | Stateful (via Durable Task Framework)
Execution Time | Short-lived (seconds/minutes) | Long-running (days, weeks)
Orchestration | No | Yes (chaining, fan-out/fan-in, etc.)
State Handling | Must use external storage manually | Built-in state management
Best For | Event-driven, independent tasks | Complex workflows, stateful orchestration


</body>
</html>


***
### Azure API Management (APIM)

👉 Azure API Management (APIM) is a fully managed service that helps organizations publish, secure, monitor, and analyze APIs.

Key Features

API Gateway

Acts as a front door for APIs.

Handles routing, rate limiting, caching, and protocol transformation (e.g., SOAP → REST).

Security

Supports JWT validation, OAuth2, API keys, IP filtering.

Protects APIs from unauthorized access and DDoS attacks.

Developer Portal

Provides a self-service portal for developers.

Allows them to discover, test, and subscribe to APIs.

Analytics & Monitoring

Built-in dashboards for API usage, performance, and errors.

Helps identify bottlenecks and consumer patterns.

Policies

XML-based configuration to control API behavior.

Examples:

Rate limiting → prevent abuse.

Transformation → modify request/response (e.g., mask PII).

Caching → improve performance.

### Why use APIM?

Centralized API management for internal & external users.

Protect backend services from direct exposure.

Enable multi-tenant SaaS scenarios (different clients, same backend).

Helps in governance, scalability, and security of APIs.

***
### CI/CD pipe line
Best Practices to Manage Connection Strings Across Environments
2. Variable Groups (Azure DevOps)

In Azure DevOps, you can create Variable Groups for Dev, QA, Prod.

Example:

DevGroup → contains DevConnectionString.

ProdGroup → contains ProdConnectionString.

Link the right group to the pipeline based on environment.

3. Secrets in Key Vault

Instead of keeping secrets in pipeline, store them in Azure Key Vault.

Pipeline fetches secrets at runtime.

### Azure Storage types?

Blob (unstructured data, files).

Table (NoSQL key-value).

Queue (simple messaging).

File (SMB file shares).

***

###Difference between 

* VNet and Subnet

VNet → Overall network boundary.

Subnet → Slice of VNet for grouping resources..

* Horizontal vs Vertical Scaling

Horizontal → Add more instances (scale-out).

Vertical → Increase capacity of existing instance (scale-up).

***
### Cosmus DB

. Cosmos DB: Partition Key & RU/s

Partition Key → Splits data for scaling.
db=> collection= > partitionKey=>doctment= >json

RU/s → Request Units/sec = throughput capacity.

8. Cosmos DB Consistency Levels

Strong → Most consistent, lowest performance.

Eventual → High perf, eventual sync.

Session → Per-user/session balance.

9. Cosmos DB: Multi-region replication

Globally distributed, multi-master or single-write.

Provides low-latency and high availability.

10. When choose Cosmos DB over SQL?

Cosmos DB → Global apps, low latency, schema-less.

SQL → Structured relational apps, strong ACID.

***

### Azure Pricing Models Grouped
🔹 Basic / Standard / Premium (Tier-Based Plans)

App Service → Free, Shared, Basic, Standard, Premium (charged per instance/hour).

API Management (APIM) → Developer, Basic, Standard, Premium (charged per unit/hour).

Service Bus → Basic, Standard, Premium (Premium = dedicated, fixed per Messaging Unit).

Key Vault → Standard & Premium (Premium uses HSM-backed keys).

🔹 Consumption-Based (Pay per Use)

Azure Functions → Consumption Plan (pay per execution, execution time, memory).

Storage (Blob, File, Queue, Table) → Pay per GB stored + per transaction + per GB data transfer.

Cosmos DB (Serverless mode) → Pay per request unit (RU) consumed + storage.

🔹 Provisioned / Reserved Capacity

Virtual Machines (VMs) → Pay per second/hour based on VM size. (Can use Reserved Instances for discounts).

Azure SQL Database →

DTU model (bundled compute + storage).

vCore model (pay per vCore/hour + storage).

Cosmos DB (Provisioned) → Pay for provisioned RU/s throughput + storage + multi-region replication.

Functions Premium Plan → Fixed per instance/hour + execution cost.

🔹 Per GB / Storage Based

Azure Storage → Pay per GB/month (Hot, Cool, Archive tiers).

Managed Disks → Fixed cost per disk size (Standard HDD, Standard SSD, Premium SSD, Ultra SSD).

Backups / Snapshots → Charged per GB stored.

🔹 Per User / License Based

Azure Active Directory (Entra ID) → Free, Premium P1, Premium P2 (per user/month).

Microsoft SaaS offerings (Office 365, Dynamics 365, Power BI) → Per user/month.

<img width="1259" height="655" alt="image" src="https://github.com/user-attachments/assets/9a040e81-576e-47b7-a321-dd9aa9f2d9f1" />

📌 Quick Interview One-Liner

👉 “Some Azure services use tier-based pricing (App Service, APIM, Service Bus, Key Vault), some are consumption-based (Functions, Storage, Cosmos DB serverless), others are provisioned per vCore/hour or reserved capacity (VMs, SQL, Cosmos DB provisioned), while identity-related services like Azure AD are per-user licensed.”