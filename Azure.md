### Azure Functions scale

“Azure Functions scale differently depending on the hosting plan. In the Consumption plan, scaling is automatic and event-driven — instances are added or removed based on demand, and scale to zero when idle. In the Premium plan, you get auto-scaling with pre-warmed instances for better performance and VNet support. In the Dedicated plan, scaling works like App Service scaling, where you configure scaling rules or scale manually.”

### What is horizontal and vertical scaling? 
<html>
<body>

Feature | Horizontal Scaling (Out/In) | Vertical Scaling (Up/Down)
-- | -- | --
Method | Add/remove more instances | Increase/decrease size of one instance
Example in Azure | App Service scale-out, VM Scale Sets | Upgrade App Service Plan, Azure SQL tier
Fault Tolerance | High (multiple instances) | Low (single instance)
Limitations | Requires load balancing, app must support statelessness | Limited by max hardware size
Use Case | Large distributed apps, web APIs, microservices | Monolithic apps, legacy workloads

</body>
</html>

### Azure Service Bus Communication Models
Azure Service Bus supports two main messaging models:

**Queue (Point-to-Point)**

One sender → One receiver

Messages are stored in a queue until processed by a single consumer.

Once consumed, the message is deleted.

Ensures First-In, First-Out (FIFO) delivery.

Useful for decoupling applications where producer and consumer don’t run at the same time.

Example Use Case:

An order processing system where orders are placed in a queue and processed by a background worker one at a time.

**Topic & Subscriptions (Publish-Subscribe)**

One sender → Multiple receivers

Sender publishes a message to a Topic.

Subscribers to that topic each get a copy of the message.

You can add filters to subscriptions so each subscriber only gets specific messages.

Example Use Case:

An e-commerce platform where an "Order Created" event is published.

Billing service subscription handles payments.

Inventory service subscription updates stock.

Notification service subscription sends emails.
<html>
<body>

Model/Type | Purpose | Use Case
-- | -- | --
Queue (Point-to-Point) | One sender → One receiver | Order processing, job scheduling
Topic/Subscription (Pub-Sub) | One sender → Many receivers | Event-driven apps, microservices communication
Basic Tier | Simple queueing | Small apps, testing
Standard Tier | Queues + Topics | Medium apps needing pub-sub
Premium Tier | High performance, enterprise | Mission-critical workloads


</body>
</html>

### VNet vs Subnet
<html>
<body>

Feature | VNet 🌐 | Subnet 📦
-- | -- | --
Definition | Top-level private network in Azure | Division of a VNet into smaller networks
Scope | Encloses the entire network space | Exists inside a VNet
Purpose | Provides overall isolation & connectivity | Organizes resources, applies security rules (NSG, UDR)
Analogy | A house boundary | Rooms inside the house
Addressing | Has an overall IP address space (CIDR, e.g., 10.0.0.0/16) | Gets a portion of VNet’s IP range (e.g., 10.0.1.0/24)


</body>
</html>

### What’s the difference between IaaS, PaaS, and SaaS?
<html>
<body>

Feature | IaaS | PaaS | SaaS
-- | -- | -- | --
What you manage | OS, middleware, runtime, app | Only app & data | Nothing (just use the app)
Provider manages | Hardware, networking | Hardware, OS, runtime | Everything
Flexibility | High (full control) | Medium (focus on code) | Low (just use service)
Example (Azure) | VM, VNet, Storage | App Service, Azure SQL, Functions | Office 365, Teams, DevOps
Best for | Migration, custom apps | Developers building apps quickly | End users, business solutions


</body>
</html>
## How does Azure pricing/subscription model work for different services?
<html>
<body>

Service | Pricing Basis
-- | --
VMs | vCPU + RAM + Storage + Network (pay per sec)
App Service | App Service Plan (CPU/RAM/Instances)
Functions | Per execution + execution time (Consumption) / Fixed plan (Premium/Dedicated)
Key Vault | Per operation (key/secret fetch)
Service Bus | Per message operation + tier (Basic/Standard/Premium)
API Gateway | API calls/month + tier + capacity units
SQL DB | DTUs or vCores + storage + backup + replication
Azure AD | Per user/month (Free, P1, P2)


</body>
</html>

### Resource, Resource Groups
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a082250c-0a37-485b-930d-eac55937dc8e" />

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/39fa0881-cf42-4716-8dd9-c02d0769a78c" />
