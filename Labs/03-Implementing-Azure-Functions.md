# Lab 03 – Implementing Azure Functions

## 1. Context

Azure Functions run a small HTTP handler without a full App Service plan. An isolated worker function can return the `ORD-1001` total.

This lab creates a .NET 10 isolated function and runs it locally. Azure deployment is optional.

## 2. Goal

Create a .NET 10 isolated Azure Functions project named `OrderFunctions`.

When the function host is running, `GET http://localhost:7071/api/orders/ORD-1001` must return total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- Azure Functions Core Tools
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
func --version
```

If `func` is missing:

```powershell
npm install -g azure-functions-core-tools@4 --unsafe-perm true
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module16\Lab03
cd C:\LearnPath\Module16\Lab03
dotnet new install Microsoft.Azure.Functions.Worker.ProjectTemplates
dotnet new func -n OrderFunctions --Framework net10.0 -o OrderFunctions
cd OrderFunctions
```

The current isolated-worker template writes files into the output folder. If `--Framework net10.0` is unavailable, create the project and set `<TargetFramework>net10.0</TargetFramework>` in the `.csproj` file.

If local storage is required, start Azurite first:

```powershell
docker start learnpath-azurite
```

### Step 2 – Replace the function class

Create or replace `OrderFunction.cs`:

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;

public class OrderFunction
{
    private readonly ILogger<OrderFunction> _logger;

    public OrderFunction(ILogger<OrderFunction> logger) => _logger = logger;

    [Function("GetOrder")]
    public async Task<HttpResponseData> Run(
        [HttpTrigger(AuthorizationLevel.Anonymous, "get", Route = "orders/{orderId}")] HttpRequestData req,
        string orderId)
    {
        _logger.LogInformation("Reading {OrderId}", orderId);
        HttpResponseData response = req.CreateResponse();
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            response.StatusCode = System.Net.HttpStatusCode.NotFound;
            return response;
        }

        await response.WriteAsJsonAsync(new { orderId = "ORD-1001", total = 32.08m });
        return response;
    }
}
```

### Step 3 – Confirm Program.cs

Keep the generated isolated worker host. A current template looks like this:

```csharp
using Azure.Monitor.OpenTelemetry.Exporter;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Builder;
using Microsoft.Azure.Functions.Worker.OpenTelemetry;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using OpenTelemetry;

var builder = FunctionsApplication.CreateBuilder(args);

builder.ConfigureFunctionsWebApplication();

if (!string.IsNullOrEmpty(Environment.GetEnvironmentVariable("APPLICATIONINSIGHTS_CONNECTION_STRING")))
{
    builder.Services.AddOpenTelemetry()
        .UseFunctionsWorkerDefaults()
        .UseAzureMonitorExporter();
}

builder.Build().Run();
```

Do not replace this file with the older `HostBuilder` pattern. The ASP.NET Core integration template requires `ConfigureFunctionsWebApplication`.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
func start
```

Wait until the host lists `GetOrder`, then in a second terminal:

```powershell
curl.exe http://localhost:7071/api/orders/ORD-1001
```

Optional Azure publish, after creating a Function App:

```powershell
func azure functionapp publish <function-app-name>
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","total":32.08}
```

## 7. Verification

1. Confirm the local function returns `ORD-1001`.
2. Confirm the total is `32.08`.
3. If you created Azure resources, delete the resource group.
