# Lab 09 – Implementing Azure AI Search

## 1. Context

Azure AI Search indexes Northwind product text and returns the nearest SKU for a query such as `hot drink`. The application needs an endpoint, admin key, and index name.

## 2. Goal

Create a .NET 10 console application named `AzureProductSearch`.

When the Azure Search variables are set, the application must print a nearest SKU for `hot drink`.

When a required variable is missing, the application must stop with an error that names the missing variable.

## 3. Prerequisites

- .NET 10 SDK
- An Azure AI Search service
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
$env:AZURE_SEARCH_ENDPOINT = "https://<service>.search.windows.net"
$env:AZURE_SEARCH_KEY = "<your-admin-key>"
$env:AZURE_SEARCH_INDEX = "northwind-products"
docker start learnpath-ollama
```

Never commit the key.

## 4. Step-by-Step Practice

### Step 1 – Optional Azure AI Search create

```powershell
az group create --name rg-learnpath-northwind --location eastus
az search service create --name <unique-search-name> --resource-group rg-learnpath-northwind --sku free --location eastus
az search admin-key show --service-name <unique-search-name> --resource-group rg-learnpath-northwind
```

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module16\Lab09
cd C:\LearnPath\Module16\Lab09
dotnet new console -n AzureProductSearch -f net10.0
cd AzureProductSearch
dotnet add package Azure.Search.Documents --version 12.1.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 3 – Replace Program.cs

```csharp
using System.ClientModel;
using Azure;
using Azure.Search.Documents;
using Azure.Search.Documents.Indexes;
using Azure.Search.Documents.Indexes.Models;
using Azure.Search.Documents.Models;
using Microsoft.Extensions.AI;
using OpenAI;

string endpoint = Environment.GetEnvironmentVariable("AZURE_SEARCH_ENDPOINT")
    ?? throw new InvalidOperationException("AZURE_SEARCH_ENDPOINT is required.");
string key = Environment.GetEnvironmentVariable("AZURE_SEARCH_KEY")
    ?? throw new InvalidOperationException("AZURE_SEARCH_KEY is required.");
string indexName = Environment.GetEnvironmentVariable("AZURE_SEARCH_INDEX")
    ?? throw new InvalidOperationException("AZURE_SEARCH_INDEX is required.");

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
float[] tea = (await generator.GenerateAsync("masala tea hot drink beverage")).Vector.ToArray();
float[] mug = (await generator.GenerateAsync("ceramic mug cup kitchenware")).Vector.ToArray();
float[] query = (await generator.GenerateAsync("hot drink")).Vector.ToArray();

var indexClient = new SearchIndexClient(new Uri(endpoint), new AzureKeyCredential(key));
var index = new SearchIndex(indexName)
{
    Fields =
    {
        new SimpleField("sku", SearchFieldDataType.String) { IsKey = true, IsFilterable = true },
        new SearchableField("description"),
        new SearchField("embedding", SearchFieldDataType.Collection(SearchFieldDataType.Single))
        {
            IsSearchable = true,
            VectorSearchDimensions = tea.Length,
            VectorSearchProfileName = "product-profile"
        }
    },
    VectorSearch = new VectorSearch
    {
        Profiles = { new VectorSearchProfile("product-profile", "product-hnsw") },
        Algorithms = { new HnswAlgorithmConfiguration("product-hnsw") }
    }
};
await indexClient.CreateOrUpdateIndexAsync(index);

SearchClient search = indexClient.GetSearchClient(indexName);
await search.MergeOrUploadDocumentsAsync(
[
    new SearchDocument { ["sku"] = "SKU-TEA", ["description"] = "Masala tea", ["embedding"] = tea },
    new SearchDocument { ["sku"] = "SKU-MUG", ["description"] = "Ceramic mug", ["embedding"] = mug }
]);

var options = new SearchOptions
{
    VectorSearch = new VectorSearchOptions
    {
        Queries = { new VectorizedQuery(query) { KNearestNeighborsCount = 1, Fields = { "embedding" } } }
    }
};
await foreach (SearchResult<SearchDocument> result in (await search.SearchAsync<SearchDocument>(null, options)).Value.GetResultsAsync())
{
    Console.WriteLine($"Nearest: {result.Document["sku"]}");
}

static IEmbeddingGenerator<string, Embedding<float>> CreateGenerator()
{
    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new OpenAIClient(openAiKey).GetEmbeddingClient("text-embedding-3-small").AsIEmbeddingGenerator();
    }

    return new OpenAIClient(
        new ApiKeyCredential("ollama"),
        new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .GetEmbeddingClient("nomic-embed-text")
        .AsIEmbeddingGenerator();
}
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
Nearest: SKU-TEA
```

## 7. Verification

1. Confirm a nearest SKU is printed.
2. Confirm `hot drink` prefers `SKU-TEA`.
3. Delete Azure Search resources when finished.
