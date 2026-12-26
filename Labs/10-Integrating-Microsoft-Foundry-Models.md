# Lab 10 – Integrating Microsoft Foundry Models

## 1. Context

Microsoft Foundry hosts chat models behind an Azure endpoint. The application uses `AZURE_FOUNDRY_ENDPOINT`, `AZURE_FOUNDRY_KEY`, and `AZURE_FOUNDRY_DEPLOYMENT`.

This lab asks the Foundry deployment to summarize `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `FoundryChat`.

When the three Foundry variables are set, the application must print a non-empty reply.

When any value is missing, the application must stop with a clear error that names the missing variable.

## 3. Prerequisites

- .NET 10 SDK
- A Microsoft Foundry project with a chat deployment
- PowerShell or another terminal

```powershell
dotnet --version
$env:AZURE_FOUNDRY_ENDPOINT = "https://<resource>.openai.azure.com/"
$env:AZURE_FOUNDRY_KEY = "<your-key>"
$env:AZURE_FOUNDRY_DEPLOYMENT = "<deployment-name>"
```

Never commit the key.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module16\Lab10
cd C:\LearnPath\Module16\Lab10
dotnet new console -n FoundryChat -f net10.0
cd FoundryChat
dotnet add package Azure.AI.OpenAI --version 2.1.0
```

### Step 2 – Replace Program.cs

```csharp
using Azure;
using Azure.AI.OpenAI;
using OpenAI.Chat;

string endpoint = Environment.GetEnvironmentVariable("AZURE_FOUNDRY_ENDPOINT")
    ?? throw new InvalidOperationException("AZURE_FOUNDRY_ENDPOINT is required.");
string key = Environment.GetEnvironmentVariable("AZURE_FOUNDRY_KEY")
    ?? throw new InvalidOperationException("AZURE_FOUNDRY_KEY is required.");
string deployment = Environment.GetEnvironmentVariable("AZURE_FOUNDRY_DEPLOYMENT")
    ?? throw new InvalidOperationException("AZURE_FOUNDRY_DEPLOYMENT is required.");

var client = new AzureOpenAIClient(new Uri(endpoint), new AzureKeyCredential(key));
ChatClient chat = client.GetChatClient(deployment);
ChatCompletion completion = await chat.CompleteChatAsync("Summarize order ORD-1001. The total is 32.08.");
Console.WriteLine($"Reply: {completion.Content[0].Text}");
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The reply varies. It must be non-empty.

```text
Reply: Order ORD-1001 totals 32.08.
```

## 7. Verification

1. Confirm a missing variable produces a named error.
2. When Foundry is configured, confirm the reply is not empty.
3. Confirm the prompt mentions `ORD-1001`.
