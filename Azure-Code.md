### how you’d configure Azure App Service (Web API) to use:

* Service Bus

* Blob Storage

* Key Vault

```
dotnet add package Azure.Messaging.ServiceBus
dotnet add package Azure.Storage.Blobs
dotnet add package Azure.Identity
dotnet add package Microsoft.Extensions.Azure

```

```
using Azure.Identity;
using Azure.Messaging.ServiceBus;
using Azure.Storage.Blobs;
using Microsoft.Extensions.Azure;

var builder = WebApplication.CreateBuilder(args);

// ---------------------------
// Configure Azure Clients
// ---------------------------
builder.Services.AddAzureClients(clientBuilder =>
{
    // Use Managed Identity to connect securely
    var credential = new DefaultAzureCredential();

    // Key Vault (for secrets)
    clientBuilder.AddSecretClient(
        new Uri(builder.Configuration["KeyVaultUrl"]));

    // Blob Storage
    clientBuilder.AddBlobServiceClient(
        new Uri(builder.Configuration["BlobServiceUrl"]));

    // Service Bus
    clientBuilder.AddServiceBusClient(
        builder.Configuration["ServiceBusNamespace"]);
});

// ---------------------------
// Example: Register custom service for Order queue
// ---------------------------
builder.Services.AddSingleton<IOrderService, OrderService>();

builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();


// ---------------------------
// Example Service (send message to Service Bus)
// ---------------------------
public interface IOrderService
{
    Task SendOrderMessageAsync(string queueName, string message);
}

public class OrderService : IOrderService
{
    private readonly ServiceBusClient _busClient;

    public OrderService(ServiceBusClient busClient)
    {
        _busClient = busClient;
    }

    public async Task SendOrderMessageAsync(string queueName, string message)
    {
        var sender = _busClient.CreateSender(queueName);
        await sender.SendMessageAsync(new ServiceBusMessage(message));
    }
}

```
***
## Cloud Comparison 

 AWS | Azure | GCP | Oracle 

<img width="100%"  alt="CloudComparison" src="https://github.com/user-attachments/assets/0f0d8b29-9c5e-4365-b0ab-02b311b34e97" />
