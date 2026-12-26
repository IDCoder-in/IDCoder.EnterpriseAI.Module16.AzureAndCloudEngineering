# Lab 06 – Integrating Azure SQL Database

## 1. Context

Azure SQL Database stores Northwind orders in a managed SQL Server. The application reads the connection string from the environment and never stores the password in source.

This lab reads `ORD-1001` with `Microsoft.Data.SqlClient`. You can point the connection string at Azure SQL or at the local LearnPath SQL Server.

## 2. Goal

Create a .NET 10 console application named `AzureSqlOrders`.

When the connection string is set and the `Orders` table contains `ORD-1001`, the application must print total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- Azure SQL Database, or the local LearnPath SQL Server on `localhost,1433`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
```

Local connection string:

```powershell
$env:AZURE_SQL_CONNECTION = "Server=localhost,1433;Database=LearnPath;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"
```

Azure SQL connection string uses your server, database, user, and password. Never commit the password.

## 4. Step-by-Step Practice

### Step 1 – Optional Azure SQL create

```powershell
az group create --name rg-learnpath-northwind --location eastus
az sql server create --name <unique-sql-server> --resource-group rg-learnpath-northwind --location eastus --admin-user learnpath --admin-password "<strong-password>"
az sql db create --resource-group rg-learnpath-northwind --server <unique-sql-server> --name LearnPath --service-objective Basic
az sql server firewall-rule create --resource-group rg-learnpath-northwind --server <unique-sql-server> --name AllowClient --start-ip-address <your-ip> --end-ip-address <your-ip>
```

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module16\Lab06
cd C:\LearnPath\Module16\Lab06
dotnet new console -n AzureSqlOrders -f net10.0
cd AzureSqlOrders
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 3 – Replace Program.cs

```csharp
using Microsoft.Data.SqlClient;

string connectionString = Environment.GetEnvironmentVariable("AZURE_SQL_CONNECTION")
    ?? throw new InvalidOperationException("AZURE_SQL_CONNECTION is required.");

var builder = new SqlConnectionStringBuilder(connectionString);
string database = builder.InitialCatalog;
builder.InitialCatalog = "master";
await using (var master = new SqlConnection(builder.ConnectionString))
{
    await master.OpenAsync();
    await using var createDb = master.CreateCommand();
    createDb.CommandText = """
        IF DB_ID(@name) IS NULL
        BEGIN
            DECLARE @sql nvarchar(300) = N'CREATE DATABASE [' + REPLACE(@name, N']', N']]') + N']';
            EXEC(@sql);
        END
        """;
    createDb.Parameters.AddWithValue("@name", database);
    await createDb.ExecuteNonQueryAsync();
}

await using var connection = new SqlConnection(connectionString);
await connection.OpenAsync();

await using (var create = connection.CreateCommand())
{
    create.CommandText = """
        IF OBJECT_ID('dbo.Orders') IS NULL
        CREATE TABLE dbo.Orders (
            OrderId nvarchar(20) NOT NULL PRIMARY KEY,
            Customer nvarchar(100) NOT NULL,
            Total decimal(10,2) NOT NULL
        );
        MERGE dbo.Orders AS target
        USING (SELECT N'ORD-1001' AS OrderId) AS source
        ON target.OrderId = source.OrderId
        WHEN NOT MATCHED THEN
            INSERT (OrderId, Customer, Total) VALUES (N'ORD-1001', N'Northwind Retail', 32.08);
        """;
    await create.ExecuteNonQueryAsync();
}

await using var query = connection.CreateCommand();
query.CommandText = "SELECT OrderId, Customer, Total FROM dbo.Orders WHERE OrderId = @id";
query.Parameters.AddWithValue("@id", "ORD-1001");
await using var reader = await query.ExecuteReaderAsync();
if (await reader.ReadAsync())
{
    Console.WriteLine($"OrderId: {reader.GetString(0)}");
    Console.WriteLine($"Customer: {reader.GetString(1)}");
    Console.WriteLine($"Total: {reader.GetDecimal(2)}");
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
OrderId: ORD-1001
Customer: Northwind Retail
Total: 32.08
```

## 7. Verification

1. Confirm the order ID is `ORD-1001`.
2. Confirm the total is `32.08`.
3. If you created Azure SQL, delete the resource group.
