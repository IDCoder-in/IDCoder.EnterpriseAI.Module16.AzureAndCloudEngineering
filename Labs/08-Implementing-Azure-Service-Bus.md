# Lab 08 – Implementing Azure Service Bus

## 1. Context

When `ORD-1001` completes, the order API can publish a Service Bus message. A worker receives the message and prints the total.

## 2. Goal

Create a .NET 10 console application named `ServiceBusOrders`.

When `SERVICEBUS_CONNECTION` is set, the application must send and receive a message for `ORD-1001` with total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- An Azure Service Bus namespace and queue named `orders`
- PowerShell or another terminal

```powershell
dotnet --version
$env:SERVICEBUS_CONNECTION = "<your-service-bus-connection-string>"
```

Never commit the connection string. This lab is self-contained apart from the Service Bus namespace.

## 4. Step-by-Step Practice

### Step 1 – Create the namespace and queue

```powershell
az group create --name rg-learnpath-northwind --location eastus
az servicebus namespace create --name <unique-bus-name> --resource-group rg-learnpath-northwind --sku Basic
az servicebus queue create --namespace-name <unique-bus-name> --resource-group rg-learnpath-northwind --name orders
az servicebus namespace authorization-rule keys list --resource-group rg-learnpath-northwind --namespace-name <unique-bus-name> --name RootManageSharedAccessKey --query primaryConnectionString -o tsv
```

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module16\Lab08
cd C:\LearnPath\Module16\Lab08
dotnet new console -n ServiceBusOrders -f net10.0
cd ServiceBusOrders
dotnet add package Azure.Messaging.ServiceBus --version 7.21.0
```

### Step 3 – Replace Program.cs

```csharp
using Azure.Messaging.ServiceBus;

string connection = Environment.GetEnvironmentVariable("SERVICEBUS_CONNECTION")
    ?? throw new InvalidOperationException("SERVICEBUS_CONNECTION is required.");

await using var client = new ServiceBusClient(connection);
await using ServiceBusSender sender = client.CreateSender("orders");
await sender.SendMessageAsync(new ServiceBusMessage("ORD-1001 32.08"));
Console.WriteLine("Sent: ORD-1001 32.08");

await using ServiceBusReceiver receiver = client.CreateReceiver("orders");
ServiceBusReceivedMessage? message = await receiver.ReceiveMessageAsync(TimeSpan.FromSeconds(15));
if (message is null)
{
    throw new InvalidOperationException("No Service Bus message was received.");
}

Console.WriteLine($"Received: {message.Body}");
await receiver.CompleteMessageAsync(message);
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Sent: ORD-1001 32.08
Received: ORD-1001 32.08
```

## 7. Verification

1. Confirm the sent line contains `32.08`.
2. Confirm the received line contains `ORD-1001`.
3. Delete the resource group when finished.
