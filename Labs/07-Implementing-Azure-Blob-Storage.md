# Lab 07 – Implementing Azure Blob Storage

## 1. Context

Packing notes for `ORD-1001` can be stored as blobs. Azure Blob Storage holds the file. Azurite can emulate Blob Storage locally with the same SDK.

## 2. Goal

Create a .NET 10 console application named `BlobPackingNotes`.

The application must upload a packing note and download text that contains `ORD-1001` and `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop, for Azurite, or an Azure Storage account
- PowerShell or another terminal

```powershell
dotnet --version
docker run -d --name learnpath-azurite -p 10000:10000 mcr.microsoft.com/azure-storage/azurite azurite-blob --blobHost 0.0.0.0
```

Azurite connection string:

```powershell
$env:AZURE_STORAGE_CONNECTION = "DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;"
```

That Azurite key is the public development key. For Azure Storage, use your account connection string and never commit it.

## 4. Step-by-Step Practice

### Step 1 – Optional Azure Storage create

```powershell
az group create --name rg-learnpath-northwind --location eastus
az storage account create --name <unique-storage-name> --resource-group rg-learnpath-northwind --sku Standard_LRS
az storage account show-connection-string --name <unique-storage-name> --resource-group rg-learnpath-northwind
```

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module16\Lab07
cd C:\LearnPath\Module16\Lab07
dotnet new console -n BlobPackingNotes -f net10.0
cd BlobPackingNotes
dotnet add package Azure.Storage.Blobs --version 12.30.2
```

### Step 3 – Replace Program.cs

```csharp
using Azure.Storage.Blobs;

string connection = Environment.GetEnvironmentVariable("AZURE_STORAGE_CONNECTION")
    ?? throw new InvalidOperationException("AZURE_STORAGE_CONNECTION is required.");

var service = new BlobServiceClient(connection);
var container = service.GetBlobContainerClient("packing-notes");
await container.CreateIfNotExistsAsync();

var blob = container.GetBlobClient("ORD-1001.txt");
await blob.UploadAsync(BinaryData.FromString("ORD-1001 Northwind Retail packing note. Total 32.08."), overwrite: true);

var download = await blob.DownloadContentAsync();
Console.WriteLine($"Blob: {blob.Name}");
Console.WriteLine(download.Value.Content.ToString());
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
Blob: ORD-1001.txt
ORD-1001 Northwind Retail packing note. Total 32.08.
```

## 7. Verification

1. Confirm the blob name is `ORD-1001.txt`.
2. Confirm the downloaded text contains `32.08`.
3. If you created an Azure storage account, delete the resource group.
