# EFDBFirst

An ASP.NET Core 8 Web API demonstrating the Entity Framework Core **Database-First** workflow, scaffolded against Microsoft's classic `pubs` sample database.

## Description

The models in this project were generated with `dotnet ef dbcontext scaffold` from an existing `pubs` SQL Server database, producing a `DbContext` and one entity class per table (authors, titles, publishers, sales, etc.). A minimal Web API controller exposes a sample endpoint on top of that context.

## Tech Stack

- ASP.NET Core 8 (Web API)
- Entity Framework Core 8 (Database-First / scaffolded)
- SQL Server
- Swagger / Swashbuckle for API exploration

## Features

- EF Core model classes scaffolded directly from the `pubs` database schema (`Author`, `Discount`, `Employee`, `Job`, `PubInfo`, `Publisher`, `Roysched`, `Sale`, `Store`, `Title`, `Titleauthor`, `Titleview`)
- `PubsDbContext` wired up via dependency injection in `Program.cs`
- Swagger UI enabled in development for exploring the API
- Sample `WeatherForecastController` left over from the project template, alongside the `pubs`-backed models

## Architecture Overview

- `Program.cs` — app bootstrap; registers `PubsDbContext` with `UseSqlServer` using the `MyDbConnection` connection string
- `Models/PubsDbContext.cs` — the scaffolded `DbContext`, including `DbSet<T>` properties for every `pubs` table
- `Models/*.cs` — one POCO entity class per table, scaffolded from the existing database schema
- `Controllers/WeatherForecastController.cs` — default template controller
- `appsettings.json` / `appsettings.Development.json` — configuration, including the SQL Server connection string

## Getting Started

### Prerequisites

- .NET 8 SDK
- SQL Server (local or remote instance)
- Microsoft's classic `pubs` sample database restored on your SQL Server instance ([pubs sample database scripts](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs))

### Setup

1. Restore the `pubs` sample database onto your SQL Server instance.
2. Clone this repository.
3. Update the connection string in `appsettings.json` (see Configuration below) to point at your SQL Server instance.
4. Run the API:
   ```
   dotnet run
   ```
5. Browse the Swagger UI (shown in the console output) to explore the available endpoints.

## Configuration

`appsettings.json` contains the connection string under `ConnectionStrings:MyDbConnection`:

```json
"ConnectionStrings": {
  "MyDbConnection": "Data Source=<YOUR_SQL_SERVER_INSTANCE>;Initial Catalog=pubs;Integrated Security=True;Trust Server Certificate=True"
}
```

Replace `<YOUR_SQL_SERVER_INSTANCE>` with your own SQL Server host/instance name (e.g. `localhost\SQLEXPRESS` or `.`). The connection uses Windows integrated authentication, so no password is required.

## Project Context

This repository is part of a personal portfolio of learning projects exploring EF Core workflows. It specifically demonstrates the Database-First approach (as opposed to Code-First), using the well-known `pubs` sample database as the source schema.

## Author

Sayed Abdul Azeem Zahed — eng.sazeem@gmail.com
