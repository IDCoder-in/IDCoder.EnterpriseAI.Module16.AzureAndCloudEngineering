# Lab 05 – Deploying Containers to Azure Kubernetes Service

## 1. Context

Azure Kubernetes Service runs the same order API container with a Deployment and a Service. AKS is heavier than Container Apps and is used when the platform needs Kubernetes control.

This lab builds the container, runs it locally, and includes the AKS commands.

## 2. Goal

Create a .NET 10 Web API named `OrderApi`, a `Dockerfile`, and Kubernetes manifests.

When the container is running locally, `GET http://localhost:5605/api/orders/ORD-1001` must return total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- Azure CLI and `kubectl`, for the optional AKS deploy
- PowerShell or another terminal
- `curl.exe`

```powershell
dotnet --version
docker version
```

This lab is self-contained. AKS creates billable resources. Delete the cluster after the lab.

## 4. Step-by-Step Practice

### Step 1 – Create the API and Dockerfile

```powershell
mkdir C:\LearnPath\Module16\Lab05
cd C:\LearnPath\Module16\Lab05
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

Create `Dockerfile`:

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

### Step 2 – Create k8s.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orderapi
spec:
  replicas: 2
  selector:
    matchLabels:
      app: orderapi
  template:
    metadata:
      labels:
        app: orderapi
    spec:
      containers:
        - name: orderapi
          image: learnpath-orderapi:lab05
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: orderapi
spec:
  type: LoadBalancer
  selector:
    app: orderapi
  ports:
    - port: 80
      targetPort: 8080
```

### Step 3 – Build the image

```powershell
docker build -t learnpath-orderapi:lab05 .
```

### Step 4 – Optional AKS deploy

```powershell
az group create --name rg-learnpath-aks --location eastus
az aks create --resource-group rg-learnpath-aks --name aks-learnpath --node-count 1 --generate-ssh-keys
az aks get-credentials --resource-group rg-learnpath-aks --name aks-learnpath
az acr create --resource-group rg-learnpath-aks --name <unique-acr-name> --sku Basic
az acr login --name <unique-acr-name>
docker tag learnpath-orderapi:lab05 <unique-acr-name>.azurecr.io/orderapi:lab05
docker push <unique-acr-name>.azurecr.io/orderapi:lab05
```

Update the image name in `k8s.yaml`, then:

```powershell
kubectl apply -f k8s.yaml
kubectl get service orderapi
```

## 5. Execution

```powershell
docker run --rm -p 5605:8080 learnpath-orderapi:lab05
```

In a second terminal:

```powershell
curl.exe http://localhost:5605/api/orders/ORD-1001
```

## 6. Expected Output

```json
{"orderId":"ORD-1001","customer":"Northwind Retail","total":32.08}
```

## 7. Verification

1. Confirm the local container returns `32.08`.
2. Confirm `k8s.yaml` defines two replicas.
3. If you created AKS, delete `rg-learnpath-aks`.
