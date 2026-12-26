# Lab 12 – Implementing Microsoft Entra ID Authentication

## 1. Context

Microsoft Entra ID issues tokens for the order API. The API validates the bearer token and then returns `ORD-1001`. For local practice, this lab also accepts a lab signing key so the flow can be tested without a tenant app registration.

## 2. Goal

Create a .NET 10 Web API named `SecureOrderApi`.

When the API is running, a request without a token must return HTTP 401. A request with a valid bearer token must return `ORD-1001` total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe`
- Optional: an Entra ID tenant and app registration

```powershell
dotnet --version
```

This lab is self-contained for the local signing-key path.

## 4. Step-by-Step Practice

### Step 1 – Create the API

```powershell
mkdir C:\LearnPath\Module16\Lab12
cd C:\LearnPath\Module16\Lab12
dotnet new webapi -n SecureOrderApi -f net10.0 --use-controllers
cd SecureOrderApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\SecureOrderApi.http
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.16
dotnet add package System.IdentityModel.Tokens.Jwt --version 8.19.2
dotnet add package Microsoft.Bcl.Cryptography --version 10.0.16
```

### Step 2 – Create Controllers\OrdersController.cs

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace SecureOrderApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [Authorize]
    [HttpGet("{orderId}")]
    public IActionResult GetById(string orderId) =>
        orderId == "ORD-1001"
            ? Ok(new { orderId, total = 32.08m })
            : NotFound();
}
```

### Step 3 – Replace Program.cs

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

string signingKey = Environment.GetEnvironmentVariable("LEARNPATH_JWT_KEY")
    ?? "LearnPathLocalSigningKey-32bytes!!";

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        string? tenant = Environment.GetEnvironmentVariable("AZURE_TENANT_ID");
        string? audience = Environment.GetEnvironmentVariable("AZURE_API_AUDIENCE");
        if (!string.IsNullOrWhiteSpace(tenant) && !string.IsNullOrWhiteSpace(audience))
        {
            options.Authority = $"https://login.microsoftonline.com/{tenant}/v2.0";
            options.Audience = audience;
        }
        else
        {
            options.TokenValidationParameters = new TokenValidationParameters
            {
                ValidateIssuer = false,
                ValidateAudience = false,
                ValidateIssuerSigningKey = true,
                IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(signingKey))
            };
        }
    });
builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.MapPost("/api/auth/token", () =>
{
    var credentials = new SigningCredentials(
        new SymmetricSecurityKey(Encoding.UTF8.GetBytes(signingKey)),
        SecurityAlgorithms.HmacSha256);
    var token = new JwtSecurityToken(
        claims: [new Claim(ClaimTypes.Name, "northwind-clerk")],
        expires: DateTime.UtcNow.AddHours(1),
        signingCredentials: credentials);
    return Results.Ok(new { accessToken = new JwtSecurityTokenHandler().WriteToken(token) });
});
app.Run();
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5612
```

```powershell
curl.exe -i http://localhost:5612/api/orders/ORD-1001
Set-Content -Path .\token.json -Value "{}" -Encoding ascii
curl.exe -s -X POST http://localhost:5612/api/auth/token --data-binary "@token.json" -H "Content-Type: application/json"
```

Copy the `accessToken` value, then:

```powershell
curl.exe -i -H "Authorization: Bearer <token>" http://localhost:5612/api/orders/ORD-1001
```

For Entra ID, set `AZURE_TENANT_ID` and `AZURE_API_AUDIENCE`, then send an access token from that app registration.

## 6. Expected Output

The first call returns HTTP 401. The authorized call returns:

```json
{"orderId":"ORD-1001","total":32.08}
```

## 7. Verification

1. Confirm an anonymous call returns 401.
2. Confirm a valid token returns `32.08`.
3. Confirm secrets are not stored in source.
