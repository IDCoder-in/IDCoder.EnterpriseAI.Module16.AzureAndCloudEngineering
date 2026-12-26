# Lab 04 – Deploying Applications Using Azure Container Apps

## 1. Context

Azure Container Apps runs a container without managing Kubernetes. The order API is packaged as a Linux container, tested locally, and then deployed.

## 2. Goal

Create a .NET 10 Web API named `OrderApi` and a `Dockerfile`.

When the container is running locally, `GET http://localhost:5604/api/orders/ORD-1001` must return total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- Azure CLI, for the optional cloud deploy
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
docker version
```

This lab is self-contained. Container Apps creates billable resources.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module16\Lab04
cd C:\LearnPath\Module16\Lab04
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

### Step 2 – Create Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "OrderApi.dll"]
```

### Step 3 – Build the image

```powershell
docker build -t learnpath-orderapi:lab04 .
```

### Step 4 – Optional Azure Container Apps deploy

```powershell
az group create --name rg-learnpath-northwind --location eastus
az containerapp env create --name env-learnpath --resource-group rg-learnpath-northwind --location eastus
az containerapp up --name orderapi-learnpath --resource-group rg-learnpath-northwind --environment env-learnpath --source .
```

## 5. Execution

```powershell
docker run --rm -p 5604:8080 learnpath-orderapi:lab04
```

In a second terminal:

```powershell
curl.exe http://localhost:5604/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","customer":"Northwind Retail","total":32.08}
```

## 7. Verification

1. Confirm the container returns `ORD-1001` and `32.08`.
2. Stop the container after the check.
3. If you deployed to Azure, delete the resource group.
