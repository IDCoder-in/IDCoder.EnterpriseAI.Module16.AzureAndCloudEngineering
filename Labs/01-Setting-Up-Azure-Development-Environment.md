# Lab 01 – Setting Up an Azure Development Environment

## 1. Context

Azure labs need a signed-in CLI, a subscription, and a resource group. A resource group holds the App Service, storage, and other resources created later. Cleanup deletes the group so the trial is not charged after the lab.

This lab checks the local Azure tools and prints the Northwind resource-group plan.

## 2. Goal

Create a .NET 10 console application named `AzureSetupLab`.

The application must print the Azure CLI requirement, the planned resource group `rg-learnpath-northwind`, and the sample order `ORD-1001`.

When Azure CLI is installed, `az version` must succeed.

## 3. Prerequisites

- .NET 10 SDK
- Azure CLI
- An Azure subscription
- PowerShell or another terminal

```powershell
dotnet --version
az version
az login
az account show
```

This lab is self-contained. Do not commit subscription IDs or keys.

## 4. Step-by-Step Practice

### Step 1 – Sign in and select a subscription

```powershell
az login
az account list --output table
az account set --subscription "<subscription-name-or-id>"
```

### Step 2 – Create the resource group

```powershell
az group create --name rg-learnpath-northwind --location eastus
az group show --name rg-learnpath-northwind --output table
```

### Step 3 – Create the project

```powershell
mkdir C:\LearnPath\Module16\Lab01
cd C:\LearnPath\Module16\Lab01
dotnet new console -n AzureSetupLab -f net10.0
cd AzureSetupLab
```

### Step 4 – Replace Program.cs

```csharp
Console.WriteLine("Tool: Azure CLI");
Console.WriteLine("ResourceGroup: rg-learnpath-northwind");
Console.WriteLine("Location: eastus");
Console.WriteLine("Sample: ORD-1001 32.08");
Console.WriteLine("Cleanup: az group delete --name rg-learnpath-northwind --yes");
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
az group show --name rg-learnpath-northwind --query name -o tsv
```

## 6. Expected Output

```text
Tool: Azure CLI
ResourceGroup: rg-learnpath-northwind
Location: eastus
Sample: ORD-1001 32.08
Cleanup: az group delete --name rg-learnpath-northwind --yes
```

`az group show` prints `rg-learnpath-northwind` after the group is created.

## 7. Verification

1. Confirm `az version` succeeds.
2. Confirm the application prints `rg-learnpath-northwind`.
3. Confirm the sample line contains `32.08`.
4. Delete the resource group when later Azure labs are finished.

```powershell
az group delete --name rg-learnpath-northwind --yes --no-wait
```
