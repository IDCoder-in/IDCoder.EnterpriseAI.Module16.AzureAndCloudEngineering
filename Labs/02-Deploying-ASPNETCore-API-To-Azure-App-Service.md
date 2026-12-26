# Lab 02 – Deploying an ASP.NET Core API to Azure App Service

## 1. Context

Azure App Service hosts an ASP.NET Core API without managing virtual machines. The same `OrderApi` that returns `ORD-1001` locally can be published to App Service.

This lab builds the API, runs it locally, and deploys it to App Service.

## 2. Goal

Create a .NET 10 Web API named `OrderApi`.

When the API is running locally, `GET http://localhost:5602/api/orders/ORD-1001` must return total `32.08`.

When Azure is available, the published App Service URL must return the same order.

## 3. Prerequisites

- .NET 10 SDK
- Azure CLI and a subscription
- Resource group `rg-learnpath-northwind` from Lab 01, or create it in this lab
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
az account show
```

This lab is self-contained. App Service creates billable resources. Use the cleanup commands.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module16\Lab02
cd C:\LearnPath\Module16\Lab02
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
cd OrderApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi.http
```

### Step 2 – Create Controllers\OrdersController.cs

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

### Step 3 – Replace Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 4 – Build

```powershell
dotnet build
```

### Step 5 – Create App Service resources

```powershell
az group create --name rg-learnpath-northwind --location eastus
az appservice plan create --name plan-learnpath-northwind --resource-group rg-learnpath-northwind --sku F1 --is-linux
az webapp create --name app-learnpath-orders-$RANDOM --resource-group rg-learnpath-northwind --plan plan-learnpath-northwind --runtime "DOTNETCORE:10.0"
```

Use a globally unique web app name. Note the generated host name.

### Step 6 – Publish

```powershell
dotnet publish -c Release -o .\publish
Compress-Archive -Path .\publish\* -DestinationPath .\publish.zip -Force
az webapp deploy --resource-group rg-learnpath-northwind --name <app-name> --src-path .\publish.zip --type zip
```

## 5. Execution

Local:

```powershell
dotnet run --urls http://localhost:5602
```

In a second terminal:

```powershell
curl.exe http://localhost:5602/api/orders/ORD-1001
```

Azure:

```powershell
curl.exe https://<app-name>.azurewebsites.net/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","customer":"Northwind Retail","total":32.08}
```

## 7. Verification

1. Confirm the local GET returns `ORD-1001` and `32.08`.
2. If Azure is available, confirm the App Service GET returns the same total.
3. Delete the resource group when finished.

```powershell
az group delete --name rg-learnpath-northwind --yes --no-wait
```
