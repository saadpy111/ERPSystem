# ERP System

A modular monolith ERP backend built with **ASP.NET Core 9**. The repository brings multiple business capabilities into one deployable API while keeping their application, domain, persistence, infrastructure, and API code organized as separate modules.

The system currently contains module implementations for accounting, HR, identity and tenant management, inventory, procurement, reporting, subscriptions, and website/storefront management. A POS project is referenced by the host solution, but the current repository does not expose enough API-level functionality to describe POS as a completed module.

> **Architecture note:** This is a modular monolith, not a collection of independently deployed microservices. The modules are composed into the main `ERP.Api` host at startup.

## Contents

- [Architecture](#architecture)
- [Implemented modules](#implemented-modules)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Local setup](#local-setup)
- [Configuration](#configuration)
- [API documentation](#api-documentation)
- [Design and implementation notes](#design-and-implementation-notes)
- [Current limitations and verification notes](#current-limitations-and-verification-notes)

## Architecture

The main API is the composition root. It registers each module's services and controller assemblies, then exposes their endpoints through a single ASP.NET Core application. Module boundaries are represented by separate projects and namespaces rather than separate deployable processes.

```mermaid
flowchart TB
    Client[Web / API Clients] --> Host[ERP.Api<br/>ASP.NET Core 9 host]
    Host --> Middleware[Authentication · Tenant resolution<br/>Authorization · Visitor tracking]
    Middleware --> Modules

    subgraph Modules[Module API assemblies registered in the host]
      direction LR
      Accounting[Accounting]
      HR[HR]
      Identity[Identity]
      Inventory[Inventory]
      Procurement[Procurement]
      Reporting[Reporting]
      Subscription[Subscription]
      Website[Website / Storefront]
    end

    Modules --> Layers
    subgraph Layers[Module project layers]
      direction LR
      API[Api]
      App[Application]
      Domain[Domain]
      Persistence[Persistence]
      Infra[Infrastructure]
    end
    Layers --> SQL[(SQL Server<br/>module DbContexts)]
    Host --> Shared[SharedKernel<br/>tenant / authorization / middleware abstractions]
```

Each module owns its API endpoints and its supporting application and persistence projects. The main host wires those modules together through dependency-injection extension methods. This keeps the deployment and process boundary at the host while allowing module code to remain organized by business capability.

## Implemented modules

The descriptions below are based on the controllers, services, repositories, and project references present in the repository.

| Module | Source-backed responsibilities |
| --- | --- |
| **Accounting** | Accounts and mappings, budgets, cash accounts and transactions, cost centers, currencies and rates, fiscal operations, journal entries, partners, payables, receivables, posting, vouchers, and reports. |
| **HR** | Employees, departments, jobs and applicants, attendance, employee contracts, leave requests and types, loans, payroll components and records, and salary structures. |
| **Identity** | Authentication endpoints, user and account management, roles and permissions, tenant management and invitations, and JWT token services. |
| **Inventory** | Products and categories, attributes and barcodes, warehouses and locations, stock quantities, stock movements, adjustments, cost history, serial/batch numbers, attachments, and inventory quarantine. |
| **Procurement** | Vendors, purchase requisitions, purchase orders and items, goods receipts, purchase invoices, and procurement attachments. |
| **Reporting** | Report definitions and configuration (data sources, fields, filters, groups, parameters, and sorting), employee/inventory report repositories, and report endpoints. The code also contains an AI-assisted SQL query builder service; this should not be interpreted as a complete autonomous reporting workflow. |
| **Subscription** | Subscription plans, plan modules, tenant subscriptions, and subscription services. |
| **Website** | Tenant website configuration, themes, storefront, cart, user orders, and administration endpoints for products, categories, collections, coupons, customers, offers, orders, analytics, and dashboards. |
| **POS** | A POS API project is referenced by the host project, but the current source tree does not provide enough implemented endpoints or use cases to document it as a completed feature set. |

## Technology stack

- **Runtime and web:** .NET 9, ASP.NET Core Web API.
- **Persistence:** Entity Framework Core 9 and SQL Server providers.
- **Identity and security:** ASP.NET Core Identity, JWT bearer authentication, and permission-based authorization components.
- **API exploration:** Swashbuckle / Swagger with separate API document groups registered by module.
- **Application composition:** ASP.NET Core dependency injection and module-specific registration extensions.
- **Cross-cutting concerns:** shared middleware and tenant-provider abstractions in the SharedKernel projects.

The repository contains module-specific project files and dependencies. The list above intentionally avoids presenting technologies from the previous README as confirmed where the current project files do not support that claim.

## Repository structure

The solution is organized around a host API, business modules, and shared projects:

```text
ERPSystem/
├── Api/
│   └── ERP.Api/
│       ├── DependencyInjection/
│       ├── Properties/
│       ├── Program.cs
│       ├── ERP.Api.csproj
│       └── appsettings.json
├── Modules/
│   ├── AccountingModule/
│   │   ├── Accounting.Api/
│   │   ├── Accounting.Application/
│   │   ├── Accounting.Domain/
│   │   ├── Accounting.Infrastructure/
│   │   └── Accounting.Persistence/
│   ├── HrModule/
│   │   ├── Hr.Api/
│   │   ├── Hr.Application/
│   │   ├── Hr.Domain/
│   │   ├── Hr.Infrastructure/
│   │   └── Hr.Persistence/
│   ├── IdentityModule/
│   │   ├── Identity.Api/
│   │   ├── Identity.Application/
│   │   ├── Identity.Domain/
│   │   ├── Identity.Infrastructure/
│   │   └── Identity.Persistense/
│   ├── InventoryModule/
│   │   ├── Inventory.Api/
│   │   ├── Inventory.Application/
│   │   ├── Inventory.Domain/
│   │   ├── Inventory.Infrastructure/
│   │   └── Inventory.Persistence/
│   ├── POSModule/
│   ├── ProcurementModule/
│   │   ├── Procurement.Api/
│   │   ├── Procurement.Application/
│   │   ├── Procurement.Domain/
│   │   ├── Procurement.Infrastructure/
│   │   └── Procurement.Persistence/
│   ├── ReportModule/
│   │   ├── Report.Api/
│   │   ├── Report.Application/
│   │   ├── Report.Domain/
│   │   └── Report.Persistence/
│   ├── SubscriptionModule/
│   │   ├── Subscription.Api/
│   │   ├── Subscription.Application/
│   │   ├── Subscription.Domain/
│   │   ├── Subscription.Infrastructure/
│   │   └── Subscription.Persistence/
│   └── WebsiteModule/
│       ├── Website.Api/
│       ├── Website.Application/
│       ├── Website.Domain/
│       ├── Website.Infrastructure/
│       └── Website.Persistence/
├── SharedKernel/
│   ├── Events/
│   └── SharedKernel.Core.csproj
└── ERP.sln
```

Not every module has an identical set of projects. For example, the Report module does not currently have a separately named Infrastructure project, and the Identity persistence project is named `Identity.Persistense` in the repository.

## Prerequisites

- .NET 9 SDK.
- SQL Server instance accessible from the machine running the API.
- A database configuration appropriate for the module DbContexts.
- Git.

The repository targets .NET 9 in the host and module project files. A local SQL Server installation or a reachable SQL Server instance is required for persistence-backed functionality.

## Local setup

1. Clone the repository:

   ```bash
   git clone https://github.com/saadpy111/ERPSystem.git
   cd ERPSystem
   ```

2. Restore the solution:

   ```bash
   dotnet restore ERP.sln
   ```

3. Configure the SQL Server connection and JWT settings as described in [Configuration](#configuration). Do not commit real credentials or signing keys.

4. Ensure the databases and schema required by the module DbContexts are created and migrated. The solution contains multiple module DbContexts; migration commands must target the relevant context and project rather than assuming one universal DbContext.

5. Run the host API:

   ```bash
   dotnet run --project Api/ERP.Api/ERP.Api.csproj
   ```

The checked-in HTTP launch profile uses `http://localhost:5288`; the HTTPS profile uses `https://localhost:7011` and `http://localhost:5288`. Startup also runs seeders for identity permissions, subscription plans, report data, and website themes. Those seeders require their corresponding database services to be configured and reachable.

## Configuration

The host reads configuration through the standard ASP.NET Core configuration system. The current host settings use the following keys:

| Setting | Purpose |
| --- | --- |
| `ConnectionStrings:ConnectionString` | SQL Server connection used by the host/module registrations that consume this key. |
| `JwtSettings:Key` | JWT signing key. Supply a strong secret outside source control. |
| `JwtSettings:Issuer` | Expected token issuer. |
| `JwtSettings:Audience` | Expected token audience. |
| `JwtSettings:DurationInMinutes` | Token lifetime in minutes. |
| `ASPNETCORE_ENVIRONMENT` | ASP.NET Core environment, such as `Development`. |

For local development, use .NET User Secrets or environment variables. ASP.NET Core maps nested environment variables using double underscores:

```bash
ConnectionStrings__ConnectionString="Server=YOUR_SERVER;Database=YOUR_DATABASE;Trusted_Connection=True;TrustServerCertificate=True"
JwtSettings__Key="REPLACE_WITH_A_LONG_RANDOM_SECRET"
JwtSettings__Issuer="YOUR_ISSUER"
JwtSettings__Audience="YOUR_AUDIENCE"
JwtSettings__DurationInMinutes="60"
ASPNETCORE_ENVIRONMENT="Development"
```

These are configuration examples, not production values. Do not paste real passwords, connection strings, or JWT signing keys into README files, commits, screenshots, or public issue threads. Some module DbContexts also contain local fallback connection configuration in source; review and override the relevant module configuration for your environment rather than assuming the host connection-string key controls every context.

## API documentation

Swagger is registered by the host with separate document groups for the module APIs. With the HTTPS launch profile, open:

- Swagger UI: [https://localhost:7011/](https://localhost:7011/)
- HTTP Swagger UI: [http://localhost:5288/](http://localhost:5288/)

The host configures documents for Inventory, Identity, Procurement, HR, Report, Subscription, Website, and Accounting. The corresponding JSON documents are available under `/swagger/{document-name}/swagger.json` when the API is running.

## Design and implementation notes

- **Modular composition:** module-specific dependency-injection extensions are called by the host's API registration method.
- **Layered module projects:** modules separate API endpoints, application code, domain types, persistence, and infrastructure where those projects exist.
- **Repository abstractions:** application projects define repository contracts and persistence projects provide implementations in several modules.
- **Tenant context:** a shared tenant-provider abstraction is registered by the host. The Inventory DbContext applies EF Core global query filters to tenant-scoped entities and assigns the current tenant ID to new tenant entities during asynchronous saves.
- **Authentication and authorization:** the Identity module configures ASP.NET Core Identity and JWT bearer authentication; the host adds tenant-resolution and permission-authorization components to the request pipeline.
- **EF Core persistence:** module DbContexts configure their own entity sets, schemas, and model configurations.

This README describes the architecture visible in the repository. It does not claim Domain-Driven Design (DDD), nor does it imply that every module follows an identical internal implementation.

## Current limitations and verification notes

- The existing Dockerfile under `Api/ERP.Api` references an `Inventory.Api` project path and output assembly that do not match the host project location/name. Docker execution is therefore **not documented as a supported run path**. The Dockerfile was not changed.
- The host and modules target .NET 9, although the previous README described .NET 8.
- The previous README mentioned CRM, but there is no CRM module in the current solution references. POS has a project reference, but its current implementation is not sufficiently represented by API controllers/use cases to describe it as a completed module.
- The repository has no clearly identified dedicated automated test project or GitHub Actions workflow in the inspected tree.
- Database setup is not a single generic migration command because the solution contains multiple module DbContexts. Apply the migrations for the contexts and projects you actually use.
- Configuration files and some module code contain machine-specific connection configuration and credential-like values. Replace these with local secrets or environment-based configuration before using the project outside a controlled development environment.

---

This documentation reflects the checked-in source structure and configuration at the time of review.