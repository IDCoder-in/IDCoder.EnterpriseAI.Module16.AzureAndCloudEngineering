# Lab 13 – Implementing Managed Identities and Key Vault

## 1. Context

The order API should read secrets from Azure Key Vault. In Azure, a managed identity can read the vault without a client secret. Locally, `DefaultAzureCredential` can use Azure CLI login.

## 2. Goal

Create a .NET 10 console application named `KeyVaultOrders`.

When `KEYVAULT_URI` is set and the identity can read secret `OrderTotal`, the application must print `32.08`.

When `KEYVAULT_URI` is missing, the application must stop with a named error.

## 3. Prerequisites

- .NET 10 SDK
- Azure CLI login, or a managed identity in Azure
- A Key Vault with secret `OrderTotal` set to `32.08`
- PowerShell or another terminal

```powershell
dotnet --version
az login
$env:KEYVAULT_URI = "https://<vault-name>.vault.azure.net/"
```

## 4. Step-by-Step Practice

### Step 1 – Create the vault and secret

```powershell
az group create --name rg-learnpath-northwind --location eastus
az keyvault create --name <unique-vault-name> --resource-group rg-learnpath-northwind --location eastus
az keyvault secret set --vault-name <unique-vault-name> --name OrderTotal --value 32.08
```

Grant your signed-in user permission to read secrets.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module16\Lab13
cd C:\LearnPath\Module16\Lab13
dotnet new console -n KeyVaultOrders -f net10.0
cd KeyVaultOrders
dotnet add package Azure.Identity --version 1.21.0
dotnet add package Azure.Security.KeyVault.Secrets --version 4.12.0
```

### Step 3 – Replace Program.cs

```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

string vaultUri = Environment.GetEnvironmentVariable("KEYVAULT_URI")
    ?? throw new InvalidOperationException("KEYVAULT_URI is required.");

var client = new SecretClient(new Uri(vaultUri), new DefaultAzureCredential());
KeyVaultSecret secret = await client.GetSecretAsync("OrderTotal");
Console.WriteLine($"SecretName: {secret.Name}");
Console.WriteLine($"OrderTotal: {secret.Value}");
Console.WriteLine("Credential: DefaultAzureCredential");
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
SecretName: OrderTotal
OrderTotal: 32.08
Credential: DefaultAzureCredential
```

## 7. Verification

1. Confirm a missing `KEYVAULT_URI` produces a named error.
2. When the vault is available, confirm the secret value is `32.08`.
3. Delete the resource group when finished.
