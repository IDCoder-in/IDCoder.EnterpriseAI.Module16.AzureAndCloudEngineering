# Lab 14 – Implementing Azure API Management

## 1. Context

Azure API Management publishes the order API behind one gateway URL, with a subscription key and a product. Clients call APIM, and APIM forwards the request to the backend.

This lab builds the backend API and includes the APIM commands.

## 2. Goal

Create a .NET 10 Web API named `OrderApi`.

When the API is running locally, `GET http://localhost:5614/api/orders/ORD-1001` must return total `32.08`.

When APIM is configured, the gateway URL must return the same order.

## 3. Prerequisites

- .NET 10 SDK
- Azure CLI, for the optional APIM deploy
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
```

APIM creates billable resources. Use the cleanup commands.

## 4. Step-by-Step Practice

### Step 1 – Create the backend API

```powershell
mkdir C:\LearnPath\Module16\Lab14
cd C:\LearnPath\Module16\Lab14
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
cd OrderApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi.http
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace OrderApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public IActionResult GetById(string orderId) =>
        orderId == "ORD-1001"
            ? Ok(new { orderId, customer = "Northwind Retail", total = 32.08m })
            : NotFound();
}
```

Replace `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 2 – Build

```powershell
dotnet build
```

### Step 3 – Optional APIM publish

Deploy the API to App Service first, then:

```powershell
az group create --name rg-learnpath-northwind --location eastus
az apim create --name <unique-apim-name> --resource-group rg-learnpath-northwind --publisher-email learnpath@example.com --publisher-name LearnPath --sku-name Consumption
az apim api import --resource-group rg-learnpath-northwind --service-name <unique-apim-name> --path orders --specification-format OpenApi --specification-url https://<app-name>.azurewebsites.net/openapi/v1.json
```

If the API does not expose OpenAPI, create the operation `GET /api/orders/{orderId}` in APIM and set the backend to the App Service URL.

## 5. Execution

```powershell
dotnet run --urls http://localhost:5614
```

In a second terminal:

```powershell
curl.exe http://localhost:5614/api/orders/ORD-1001
```

Azure:

```powershell
curl.exe -H "Ocp-Apim-Subscription-Key: <key>" https://<unique-apim-name>.azure-api.net/orders/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","customer":"Northwind Retail","total":32.08}
```

## 7. Verification

1. Confirm the local API returns `32.08`.
2. If APIM is available, confirm the gateway returns the same total.
3. Delete the resource group when finished.
