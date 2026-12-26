# Lab 11 – Implementing Azure OpenAI

## 1. Context

Azure OpenAI hosts a chat deployment in the subscription. The application needs `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`, and `AZURE_OPENAI_DEPLOYMENT`.

This lab asks Azure OpenAI for the `ORD-1001` total.

## 2. Goal

Create a .NET 10 console application named `AzureOpenAiOrders`.

When the three Azure OpenAI variables are set, the application must print a non-empty reply.

When any value is missing, the application must stop with a clear error that names the missing variable.

## 3. Prerequisites

- .NET 10 SDK
- An Azure OpenAI resource and chat deployment
- PowerShell or another terminal

```powershell
dotnet --version
$env:AZURE_OPENAI_ENDPOINT = "https://<resource>.openai.azure.com/"
$env:AZURE_OPENAI_API_KEY = "<your-key>"
$env:AZURE_OPENAI_DEPLOYMENT = "<deployment-name>"
```

Never commit the key.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module16\Lab11
cd C:\LearnPath\Module16\Lab11
dotnet new console -n AzureOpenAiOrders -f net10.0
cd AzureOpenAiOrders
dotnet add package Azure.AI.OpenAI --version 2.1.0
```

### Step 2 – Replace Program.cs

```csharp
using Azure;
using Azure.AI.OpenAI;
using OpenAI.Chat;

string endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT")
    ?? throw new InvalidOperationException("AZURE_OPENAI_ENDPOINT is required.");
string key = Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY")
    ?? throw new InvalidOperationException("AZURE_OPENAI_API_KEY is required.");
string deployment = Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT")
    ?? throw new InvalidOperationException("AZURE_OPENAI_DEPLOYMENT is required.");

var client = new AzureOpenAIClient(new Uri(endpoint), new AzureKeyCredential(key));
ChatClient chat = client.GetChatClient(deployment);
ChatCompletion completion = await chat.CompleteChatAsync("What is the total of ORD-1001 if the total is 32.08? Reply with the total.");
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

The reply varies. It must be non-empty and should mention `32.08`.

## 7. Verification

1. Confirm a missing variable produces a named error.
2. When Azure OpenAI is configured, confirm the reply is not empty.
3. Confirm the prompt mentions `ORD-1001`.
