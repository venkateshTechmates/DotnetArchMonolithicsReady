# Product Requirements Document

## Monolithic Plugin-Based Application Startup Template

**React 18 · .NET 10 · OpenIddict · Core/Shared Libraries · RBAC · Dynamic Pages**

---

| Field | Value |
|---|---|
| **Document Version** | 1.0.0 |
| **Status** | Draft |
| **Last Updated** | 2026-03-30 |
| **Owner** | Platform Engineering |
| **Audience** | Engineering, Architecture, QA, Product |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Goals & Non-Goals](#3-goals--non-goals)
4. [Technology Stack Decisions](#4-technology-stack-decisions)
5. [System Architecture Overview](#5-system-architecture-overview)
6. [Solution Structure](#6-solution-structure)
7. [Core Library — `StartupTemplate.Core`](#7-core-library)
8. [Shared Library — `StartupTemplate.Shared`](#8-shared-library)
9. [Plugin System](#9-plugin-system)
10. [OpenIddict Auth Server Module](#10-openiddict-auth-server-module)
11. [Default Admin Module](#11-default-admin-module)
12. [Roles & Permissions Module](#12-roles--permissions-module)
13. [Dynamic Pages Module](#13-dynamic-pages-module)
14. [Quick App Template (dotnet new)](#14-quick-app-template)
15. [Frontend — React Application](#15-frontend--react-application)
16. [Database & Persistence Strategy](#16-database--persistence-strategy)
17. [API Design Standards](#17-api-design-standards)
18. [Security Requirements](#18-security-requirements)
19. [Non-Functional Requirements](#19-non-functional-requirements)
20. [Milestones & Delivery Plan](#20-milestones--delivery-plan)
21. [Acceptance Criteria](#21-acceptance-criteria)
22. [Glossary](#22-glossary)

---

## 1. Executive Summary

This document defines the requirements for a **production-ready Monolithic Plugin-Based Startup Template** targeting **.NET 10** (backend) and **React 18** (frontend). The template eliminates repetitive boilerplate work and enforces a consistent, extensible architecture pattern across teams.

The template ships as a `dotnet new` installable template and as a GitHub repository seed, and includes:

- **Modular monolith** with runtime plugin discovery — features are added as self-contained plugins that register their own routes, services, permissions, and UI pages without touching the host
- **OpenIddict** (fully open-source, MIT-licensed) for OAuth 2.0 / OpenID Connect — Authorization Code + PKCE, Client Credentials, Refresh Tokens
- **Default Admin** seeding — first-run bootstraps a super-admin user, role, and permission set
- **RBAC** — Role-Based Access Control with claim-level permission granularity (`resource.action`)
- **Dynamic Pages** — runtime-configurable pages/menus driven from DB and rendered in React
- **Quick App Template** — a `dotnet new` sub-template that scaffolds a complete new plugin in under 60 seconds
- **Core** and **Shared** class libraries consumed by all plugins and the host

---

## 2. Problem Statement

Every new enterprise project re-implements the same concerns from scratch:

| Pain Point | Impact |
|---|---|
| Auth plumbing (JWT, refresh tokens, OIDC) | 2–4 weeks per project |
| User/Role/Permission scaffolding | 1–2 weeks per project |
| Admin panel baseline | 1–2 weeks per project |
| Consistent API/response contracts | Ongoing inconsistency across teams |
| No plugin boundary enforcement | Spaghetti coupling over time |
| New module setup (routes, DI, DB migrations) | 2–3 days per module |

**Total estimated waste:** 6–10 weeks per greenfield project before any business logic is written.

This template solves all of the above in a single `dotnet new` command.

---

## 3. Goals & Non-Goals

### 3.1 Goals

| ID | Goal | Success Metric |
|---|---|---|
| G1 | Zero-config first run | `dotnet run` produces a working app with seeded admin in < 90 seconds |
| G2 | Plugin isolation | Each plugin compiles, tests, and migrates its DB independently |
| G3 | Auth out of the box | JWT + OIDC works on first run; no manual secret config required in dev |
| G4 | Developer velocity | New plugin fully scaffolded in < 5 minutes using Quick App Template |
| G5 | Permission granularity | Permissions enforced at HTTP action level via policy attributes |
| G6 | React SPA integration | Frontend auto-discovers plugin UI routes and menus from API |
| G7 | Open-source only | Zero proprietary/commercial library dependencies |

### 3.2 Non-Goals (v1.0)

- Multi-tenancy (planned v2.0)
- Microservices / event bus (e.g., RabbitMQ, Kafka)
- Mobile applications
- Cloud-specific infrastructure (Terraform, Kubernetes manifests)
- Third-party social login (Google, GitHub) — OpenIddict federation hooks exist but are not pre-configured
- Real-time collaboration features

---

## 4. Technology Stack Decisions

### 4.1 Why OpenIddict over IdentityServer4?

| Criterion | IdentityServer4 | OpenIddict |
|---|---|---|
| License | BSL (commercial > 5 devs) | MIT (fully open-source) |
| Maintenance | Deprecated, no .NET 8+ support | Actively maintained, .NET 10 ready |
| Integration | Standalone IS4 server | Embedded in ASP.NET Core host |
| EF Core Support | Custom store | First-class EF Core store |
| Standards | OAuth 2.0, OIDC | OAuth 2.0, OIDC, device flow, token introspection |
| Community | Large legacy base | Growing, well-documented |

**Decision: OpenIddict** — MIT license, native .NET 10 support, embedded hosting (no separate auth server process in v1.0), EF Core store integration.

### 4.2 Backend Stack

| Layer | Technology | Version |
|---|---|---|
| Runtime | .NET | 10.0 |
| Web Framework | ASP.NET Core | 10.0 |
| Auth | OpenIddict | 5.x |
| Identity | ASP.NET Core Identity | 10.0 |
| ORM | Entity Framework Core | 10.0 |
| CQRS | MediatR | 12.x |
| Validation | FluentValidation | 11.x |
| Mapping | Mapster | 7.x |
| API Docs | Scalar / Swashbuckle | Latest |
| Logging | Serilog | 4.x |
| Testing | xUnit + Testcontainers | Latest |

### 4.3 Frontend Stack

| Layer | Technology | Version |
|---|---|---|
| Framework | React | 18.x |
| Language | TypeScript | 5.x |
| Build Tool | Vite | 5.x |
| State Management | Zustand | 4.x |
| Server State | TanStack Query | 5.x |
| Routing | React Router | 6.x |
| UI Components | shadcn/ui + Radix UI | Latest |
| Styling | Tailwind CSS | 3.x |
| Auth Client | oidc-client-ts | 3.x |
| Forms | React Hook Form + Zod | Latest |
| Icons | Lucide React | Latest |

### 4.4 Database

| Option | Default | Notes |
|---|---|---|
| PostgreSQL | Yes (default) | Default for all environments |
| SQL Server | Configurable | Connection string swap |
| SQLite | Dev only | For local testing without Docker |

---

## 5. System Architecture Overview

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                        React 18 SPA (Frontend)                             ║
║                                                                              ║
║  ┌─────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────────────────┐ ║
║  │  Auth/OIDC  │ │  Admin Panel │ │ Role/Perm UI │ │  Dynamic Pages/Menus│ ║
║  └─────────────┘ └──────────────┘ └──────────────┘ └─────────────────────┘ ║
║  ┌──────────────────────────────────────────────────────────────────────────┐ ║
║  │          Plugin UI Registry (auto-discovers from /api/meta)             │ ║
║  └──────────────────────────────────────────────────────────────────────────┘ ║
╚══════════════════════════╤═══════════════════════════════════════════════════╝
                           │ HTTPS  REST + JSON
╔══════════════════════════╧═══════════════════════════════════════════════════╗
║                     ASP.NET Core 10 — Monolithic Host                      ║
║                                                                              ║
║  ┌─────────────────────────────────────────────────────────────────────────┐ ║
║  │                    OpenIddict (Embedded Auth Server)                    │ ║
║  │   Authorization Server · Token Endpoint · UserInfo · Introspection      │ ║
║  └─────────────────────────────────────────────────────────────────────────┘ ║
║                                                                              ║
║  ┌───────────────┐ ┌─────────────┐ ┌──────────────┐ ┌────────────────────┐ ║
║  │  Admin Module │ │  Roles &    │ │   Dynamic    │ │  [Your Plugin]     │ ║
║  │               │ │  Permissions│ │   Pages      │ │  (drop-in DLL)     │ ║
║  └───────────────┘ └─────────────┘ └──────────────┘ └────────────────────┘ ║
║                                                                              ║
║  ┌─────────────────────────────────────────────────────────────────────────┐ ║
║  │                        Plugin Engine                                    │ ║
║  │  IPlugin Interface · PluginLoader · PluginRegistry · DI Bridge          │ ║
║  └─────────────────────────────────────────────────────────────────────────┘ ║
║                                                                              ║
║  ┌─────────────────────────────────────────────────────────────────────────┐ ║
║  │                      Shared Library                                     │ ║
║  │  DTOs · ApiResponse · Result<T> · Extensions · Middleware · Constants   │ ║
║  └─────────────────────────────────────────────────────────────────────────┘ ║
║                                                                              ║
║  ┌─────────────────────────────────────────────────────────────────────────┐ ║
║  │                       Core Library                                      │ ║
║  │  BaseEntity · Repository · UoW · CQRS · Events · Auditing · Exceptions  │ ║
║  └─────────────────────────────────────────────────────────────────────────┘ ║
╚══════════════════════════╤═══════════════════════════════════════════════════╝
                           │
              ┌────────────▼────────────┐
              │   PostgreSQL 16+         │
              │   (Per-plugin schemas)   │
              └─────────────────────────┘
```

### 5.1 Key Architectural Principles

1. **Plugin = Vertical Slice** — each plugin owns its controllers, services, DbContext, EF migrations, and React UI route bundle
2. **Core & Shared are zero-business-logic** — they provide only infrastructure abstractions
3. **Dependency Rule** — plugins depend on Core/Shared, never on each other directly
4. **OpenIddict embedded** — auth server runs inside the same process in v1.0; easy to extract in v2.0
5. **API-first** — React frontend is purely a consumer of the REST API; no server-side rendering

---

## 6. Solution Structure

```
StartupTemplate.sln
│
├── src/
│   │
│   ├── StartupTemplate.Core/                     # Core class library
│   │   ├── Abstractions/
│   │   │   ├── IRepository.cs
│   │   │   ├── IUnitOfWork.cs
│   │   │   ├── IDomainEventDispatcher.cs
│   │   │   └── ICurrentUser.cs
│   │   ├── Entities/
│   │   │   ├── BaseEntity.cs
│   │   │   ├── AuditableEntity.cs
│   │   │   └── SoftDeletableEntity.cs
│   │   ├── CQRS/
│   │   │   ├── ICommand.cs / ICommandHandler.cs
│   │   │   ├── IQuery.cs / IQueryHandler.cs
│   │   │   └── Pipeline behaviors (Logging, Validation, Transaction, Caching)
│   │   ├── Events/
│   │   │   ├── IDomainEvent.cs
│   │   │   └── DomainEventDispatcher.cs
│   │   ├── Auditing/
│   │   │   ├── AuditLog.cs
│   │   │   └── AuditInterceptor.cs
│   │   └── Exceptions/
│   │       ├── AppException.cs
│   │       ├── NotFoundException.cs
│   │       ├── ValidationException.cs
│   │       ├── ForbiddenException.cs
│   │       └── ConflictException.cs
│   │
│   ├── StartupTemplate.Shared/                   # Shared class library
│   │   ├── Contracts/
│   │   │   ├── IPlugin.cs
│   │   │   ├── IPermissionProvider.cs
│   │   │   ├── IMenuProvider.cs
│   │   │   └── IPageProvider.cs
│   │   ├── DTOs/
│   │   │   ├── ApiResponse.cs
│   │   │   ├── PagedResult.cs
│   │   │   ├── PaginationRequest.cs
│   │   │   └── ErrorDetail.cs
│   │   ├── Constants/
│   │   │   ├── AppClaimTypes.cs
│   │   │   ├── SystemRoles.cs
│   │   │   ├── SystemPermissions.cs
│   │   │   └── AppConstants.cs
│   │   ├── Extensions/
│   │   │   ├── ServiceCollectionExtensions.cs
│   │   │   ├── ApplicationBuilderExtensions.cs
│   │   │   ├── ClaimsPrincipalExtensions.cs
│   │   │   └── StringExtensions.cs
│   │   ├── Helpers/
│   │   │   ├── SlugHelper.cs
│   │   │   ├── CryptoHelper.cs
│   │   │   └── PaginationHelper.cs
│   │   └── Middleware/
│   │       ├── CurrentUserMiddleware.cs
│   │       ├── GlobalExceptionMiddleware.cs
│   │       └── CorrelationIdMiddleware.cs
│   │
│   ├── StartupTemplate.Host/                     # ASP.NET Core 10 entry point
│   │   ├── Program.cs
│   │   ├── appsettings.json
│   │   ├── appsettings.Development.json
│   │   └── Infrastructure/
│   │       ├── PluginLoader.cs
│   │       ├── PluginRegistry.cs
│   │       └── ApplicationDbContext.cs
│   │
│   └── Modules/
│       ├── Admin/
│       │   └── StartupTemplate.Admin/
│       ├── Identity/
│       │   └── StartupTemplate.Identity/
│       ├── Permissions/
│       │   └── StartupTemplate.Permissions/
│       └── Pages/
│           └── StartupTemplate.Pages/
│
├── plugins/                                      # Drop-in DLL folder (runtime discovery)
│   └── .gitkeep
│
├── frontend/
│   └── startup-template-ui/                      # React 18 + TypeScript + Vite
│       ├── src/
│       │   ├── app/                              # App shell, routing, providers
│       │   ├── features/
│       │   │   ├── auth/
│       │   │   ├── admin/
│       │   │   ├── roles/
│       │   │   ├── permissions/
│       │   │   └── pages/
│       │   ├── shared/
│       │   │   ├── components/
│       │   │   ├── hooks/
│       │   │   ├── lib/
│       │   │   └── types/
│       │   └── plugins/                          # Plugin UI auto-loader
│       └── package.json
│
├── templates/
│   └── QuickAppPlugin/                           # dotnet new plugin template
│       ├── template.json
│       └── MyPlugin/
│
└── tests/
    ├── StartupTemplate.Core.Tests/
    ├── StartupTemplate.Shared.Tests/
    ├── StartupTemplate.Admin.Tests/
    ├── StartupTemplate.Identity.Tests/
    ├── StartupTemplate.Permissions.Tests/
    └── StartupTemplate.Integration.Tests/        # Testcontainers-based
```

---

## 7. Core Library

**Project:** `StartupTemplate.Core`
**Type:** .NET 10 Class Library
**Rule:** Zero business logic, zero HTTP concerns, zero EF references (except interceptor abstractions)

### 7.1 Entity Hierarchy

```csharp
// Base for all domain entities
public abstract class BaseEntity
{
    public Guid Id { get; protected set; } = Guid.NewGuid();
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }
}

// Adds soft-delete
public abstract class SoftDeletableEntity : BaseEntity
{
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAt { get; set; }
}

// Adds full audit trail
public abstract class AuditableEntity : SoftDeletableEntity
{
    public string? CreatedBy { get; set; }    // UserId
    public string? UpdatedBy { get; set; }
    public string? DeletedBy { get; set; }
}
```

### 7.2 Repository & Unit of Work Contracts

```csharp
public interface IRepository<T> where T : BaseEntity
{
    Task<T?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task<IReadOnlyList<T>> GetAllAsync(
        Expression<Func<T, bool>>? predicate = null,
        CancellationToken ct = default);
    Task<PagedResult<T>> GetPagedAsync(
        PaginationRequest request,
        Expression<Func<T, bool>>? predicate = null,
        CancellationToken ct = default);
    Task<T> AddAsync(T entity, CancellationToken ct = default);
    Task UpdateAsync(T entity, CancellationToken ct = default);
    Task DeleteAsync(Guid id, CancellationToken ct = default);        // Soft delete
    Task HardDeleteAsync(Guid id, CancellationToken ct = default);
    Task<bool> ExistsAsync(
        Expression<Func<T, bool>> predicate,
        CancellationToken ct = default);
}

public interface IUnitOfWork : IDisposable
{
    IRepository<T> Repository<T>() where T : BaseEntity;
    Task<int> CommitAsync(CancellationToken ct = default);
    Task RollbackAsync(CancellationToken ct = default);
}
```

### 7.3 CQRS Interfaces (via MediatR)

```csharp
// Commands — mutate state
public interface ICommand<TResult> : IRequest<TResult> { }
public interface ICommandHandler<TCommand, TResult> : IRequestHandler<TCommand, TResult>
    where TCommand : ICommand<TResult> { }

// Queries — read only
public interface IQuery<TResult> : IRequest<TResult> { }
public interface IQueryHandler<TQuery, TResult> : IRequestHandler<TQuery, TResult>
    where TQuery : IQuery<TResult> { }

// Domain Events — fire-and-forget, in-process
public interface IDomainEvent : INotification { }
public interface IDomainEventHandler<TEvent> : INotificationHandler<TEvent>
    where TEvent : IDomainEvent { }
```

### 7.4 MediatR Pipeline Behaviors (registered globally)

| Behavior | Order | Purpose |
|---|---|---|
| `LoggingBehavior<,>` | 1 | Logs command/query name and duration |
| `ValidationBehavior<,>` | 2 | Runs FluentValidation; throws `ValidationException` if invalid |
| `TransactionBehavior<,>` | 3 | Wraps every `ICommand` in a DB transaction |
| `CachingBehavior<,>` | 4 | Optional; honors `ICacheable` marker interface on queries |

### 7.5 Auditing

`AuditInterceptor` (EF Core `SaveChangesInterceptor`) captures before/after state of all `AuditableEntity` changes.

**AuditLog Schema:**

| Column | Type | Description |
|---|---|---|
| `Id` | `uuid` | Primary key |
| `EntityName` | `varchar(255)` | CLR type name |
| `EntityId` | `uuid` | PK of affected row |
| `Action` | `varchar(20)` | `Created` / `Updated` / `Deleted` |
| `OldValues` | `jsonb` | Serialized state before change |
| `NewValues` | `jsonb` | Serialized state after change |
| `ChangedBy` | `varchar(255)` | User ID from `ICurrentUser` |
| `ChangedAt` | `timestamptz` | UTC timestamp |
| `CorrelationId` | `uuid` | Request trace ID |
| `IpAddress` | `varchar(50)` | Remote IP address |

### 7.6 Exception Hierarchy

```
AppException (base → HTTP 500)
  ├── NotFoundException           → HTTP 404
  ├── ValidationException         → HTTP 422
  ├── UnauthorizedException       → HTTP 401
  ├── ForbiddenException          → HTTP 403
  └── ConflictException           → HTTP 409
```

All exceptions are caught by `GlobalExceptionMiddleware` and serialized as **RFC 7807 Problem Details**.

### 7.7 ICurrentUser Interface

```csharp
public interface ICurrentUser
{
    string? Id { get; }
    string? Email { get; }
    string? Name { get; }
    IEnumerable<string> Roles { get; }
    IEnumerable<string> Permissions { get; }
    bool IsAuthenticated { get; }
    bool IsInRole(string role);
    bool HasPermission(string permission);
}
```

Implemented by `CurrentUserService`, populated from JWT claims by `CurrentUserMiddleware`.

---

## 8. Shared Library

**Project:** `StartupTemplate.Shared`
**Type:** .NET 10 Class Library
**References:** `StartupTemplate.Core`
**Rule:** Infrastructure conveniences only — no domain logic, no EF, no HTTP handlers

### 8.1 Plugin Contract — IPlugin

Every plugin implements this single interface from the Shared library:

```csharp
public interface IPlugin
{
    string Name { get; }
    string Version { get; }
    string Description { get; }
    string Author { get; }
    bool IsEnabled { get; }

    // Startup: register DI services
    void ConfigureServices(IServiceCollection services, IConfiguration configuration);

    // Post-build: configure the middleware pipeline
    void Configure(IApplicationBuilder app, IWebHostEnvironment env);

    // Route registration
    void MapEndpoints(IEndpointRouteBuilder endpoints);

    // Declarative metadata (merged by PluginRegistry at startup)
    IEnumerable<PermissionDefinition> GetPermissions();
    IEnumerable<MenuItemDefinition> GetMenuItems();
    IEnumerable<PageDefinition> GetPages();
}
```

### 8.2 API Response Envelope

All API endpoints return a consistent wrapper. No raw objects are ever returned.

```csharp
public class ApiResponse<T>
{
    public bool Success { get; init; }
    public T? Data { get; init; }
    public string? Message { get; init; }
    public IReadOnlyList<ErrorDetail> Errors { get; init; } = [];
    public PaginationMeta? Meta { get; init; }
    public string? TraceId { get; init; }
}

public record ErrorDetail(string Field, string Message, string Code);

public class PaginationMeta
{
    public int Page { get; init; }
    public int PageSize { get; init; }
    public int TotalCount { get; init; }
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasNextPage => Page < TotalPages;
    public bool HasPreviousPage => Page > 1;
}
```

**Success response example:**
```json
{
  "success": true,
  "data": { "id": "3fa85f64-...", "name": "John Doe", "email": "john@example.com" },
  "message": "User created successfully",
  "errors": [],
  "traceId": "00-abc123-def456-01"
}
```

**Paginated response example:**
```json
{
  "success": true,
  "data": [ { "id": "...", "name": "..." } ],
  "errors": [],
  "meta": {
    "page": 1,
    "pageSize": 20,
    "totalCount": 145,
    "totalPages": 8,
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

**Error response example (422):**
```json
{
  "success": false,
  "data": null,
  "errors": [
    { "field": "Email", "message": "Email is already in use.", "code": "EMAIL_CONFLICT" },
    { "field": "Password", "message": "Password must be at least 8 characters.", "code": "PASSWORD_TOO_SHORT" }
  ]
}
```

### 8.3 Plugin Metadata Definitions

```csharp
public record PermissionDefinition(
    string Key,             // "users.create"
    string DisplayName,     // "Create Users"
    string GroupName,       // "User Management"
    string PluginName       // "Admin"
);

public record MenuItemDefinition(
    string Key,
    string Label,
    string Route,
    string Icon,            // Lucide icon name
    string? ParentKey,
    int Order,
    string? RequiredPermission,
    string PluginName
);

public record PageDefinition(
    string Slug,            // "user-management"
    string Title,           // "User Management"
    string Route,           // "/admin/users"
    string? RequiredPermission,
    string PluginName,
    bool IsVisible
);
```

### 8.4 System Constants

```csharp
public static class SystemRoles
{
    public const string SuperAdmin = "SuperAdmin";
    public const string Admin = "Admin";
    public const string User = "User";
}

public static class SystemPermissions
{
    // Permission key convention: {resource}.{action}
    public const string UsersCreate      = "users.create";
    public const string UsersRead        = "users.read";
    public const string UsersUpdate      = "users.update";
    public const string UsersDelete      = "users.delete";

    public const string RolesCreate      = "roles.create";
    public const string RolesRead        = "roles.read";
    public const string RolesUpdate      = "roles.update";
    public const string RolesDelete      = "roles.delete";

    public const string PermissionsAssign = "permissions.assign";
    public const string PermissionsRead   = "permissions.read";

    public const string PagesCreate      = "pages.create";
    public const string PagesManage      = "pages.manage";

    public const string AdminDashboard   = "admin.dashboard";
}

public static class AppClaimTypes
{
    public const string UserId      = "sub";
    public const string Email       = "email";
    public const string Roles       = "roles";
    public const string Permissions = "permissions";
    public const string FullName    = "name";
}
```

### 8.5 Middleware Summary

| Middleware | Pipeline Order | Purpose |
|---|---|---|
| `CorrelationIdMiddleware` | 1st | Reads or generates `X-Correlation-ID`; stores in `AsyncLocal` |
| `CurrentUserMiddleware` | After authentication | Populates `ICurrentUser` from JWT claims |
| `GlobalExceptionMiddleware` | Outermost | Catches all unhandled exceptions → RFC 7807 Problem Details |

---

## 9. Plugin System

### 9.1 Plugin Discovery Strategy

The host discovers plugins via a two-phase approach at startup:

**Phase 1 — Compile-time modules** (referenced as projects in `Host.csproj`):
- `StartupTemplate.Admin`
- `StartupTemplate.Identity`
- `StartupTemplate.Permissions`
- `StartupTemplate.Pages`

**Phase 2 — Runtime drop-in plugins** (assembly scanning of `/plugins` directory):
- Any assembly exposing a public class implementing `IPlugin` is loaded
- Uses `AssemblyLoadContext` for isolation
- Hot-reload is **not** supported in v1.0 — restart required

```csharp
// Host Program.cs
builder.Services.AddPlugins(options =>
{
    options.PluginDirectory = Path.Combine(AppContext.BaseDirectory, "plugins");
    options.ScanCurrentAppDomain = true;
    options.ThrowOnPluginLoadFailure = false;  // Log and continue in production
});
```

### 9.2 Plugin Lifecycle

```
Application Start
│
├── 1. Discover all IPlugin implementations (compile-time + runtime DLL scan)
│
├── 2. For each plugin (dependency-ordered):
│   ├── plugin.ConfigureServices(services, config)     ← Register DI services
│   └── Register plugin in PluginRegistry
│
├── 3. Build DI Container
│
├── 4. For each plugin:
│   ├── plugin.Configure(app, env)                     ← Middleware registration
│   └── plugin.MapEndpoints(endpoints)                 ← Route registration
│
├── 5. Merge all plugin.GetPermissions()  → PermissionRegistry
├── 6. Merge all plugin.GetMenuItems()   → MenuRegistry
├── 7. Merge all plugin.GetPages()       → PageRegistry
│
└── 8. Run EF Core migrations per plugin DbContext

Application Running
└── Plugin routes live at /api/{plugin-prefix}/...

Application Stop
└── Dispose plugin-owned scoped resources
```

### 9.3 Plugin Isolation Rules

| Rule | Enforcement |
|---|---|
| Plugins cannot directly reference other plugin assemblies | `NetArchTest` unit test; CI gate |
| Cross-plugin communication via `IDomainEventDispatcher` only | Code review + architecture tests |
| Each plugin has its own `DbContext` and DB schema | Schema naming convention: `plugin_{name}` |
| Permission keys must be unique across all plugins | `PluginRegistry` throws on startup if duplicates detected |
| Plugin route prefix must be unique | Convention: `/api/{plugin-prefix}/v{version}/` |

### 9.4 PluginRegistry Interface

```csharp
public interface IPluginRegistry
{
    IReadOnlyList<IPlugin> GetAll();
    IPlugin? GetByName(string name);
    IReadOnlyList<PermissionDefinition> GetAllPermissions();
    IReadOnlyList<MenuItemDefinition> GetMenuItemsForUser(ICurrentUser user);
    IReadOnlyList<PageDefinition> GetPagesForUser(ICurrentUser user);
}
```

### 9.5 Metadata Endpoint (consumed by React SPA)

```http
GET /api/meta
Authorization: Bearer {token}
```

Response:
```json
{
  "success": true,
  "data": {
    "plugins": [
      { "name": "Admin", "version": "1.0.0", "isEnabled": true },
      { "name": "Permissions", "version": "1.0.0", "isEnabled": true }
    ],
    "menu": [
      { "key": "dashboard", "label": "Dashboard", "route": "/dashboard", "icon": "LayoutDashboard", "order": 1 },
      { "key": "users", "label": "Users", "route": "/admin/users", "icon": "Users", "order": 2 }
    ],
    "pages": [
      { "slug": "users", "title": "User Management", "route": "/admin/users", "isVisible": true }
    ],
    "permissions": ["users.read", "roles.read", "admin.dashboard"]
  }
}
```

---

## 10. OpenIddict Auth Server Module

**Project:** `StartupTemplate.Identity` (embedded in Host)
**Library:** OpenIddict v5.x with EF Core store (MIT license)

### 10.1 OAuth 2.0 / OIDC Flows Supported

| Flow | Client | Use Case |
|---|---|---|
| Authorization Code + PKCE | `spa-client` | React SPA login |
| Client Credentials | `m2m-client` | Service-to-service (M2M) |
| Refresh Token | All | Silent token renewal |
| Token Introspection | Resource servers | Validate opaque tokens |

### 10.2 Pre-configured Clients (seeded on first run)

| Client ID | Grant Type | Redirect URI | Scopes |
|---|---|---|---|
| `spa-client` | Authorization Code + PKCE | `http://localhost:5173/callback` | `openid profile email roles permissions offline_access` |
| `m2m-client` | Client Credentials | — | `api.read api.write` |
| `swagger-client` | Authorization Code | `/swagger/oauth2-redirect.html` | `openid profile email` |

### 10.3 Custom Claims in Tokens

```json
{
  "sub": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "admin@example.com",
  "name": "Super Admin",
  "roles": ["SuperAdmin"],
  "permissions": ["users.create", "users.read", "roles.create", "..."],
  "iat": 1711800000,
  "exp": 1711803600,
  "iss": "https://localhost:5001"
}
```

`permissions` is computed at token issuance time as the union of all permissions from the user's assigned roles and embedded directly in the access token for stateless validation.

### 10.4 Token Configuration

| Setting | Value |
|---|---|
| Access Token Lifetime | 60 minutes |
| Refresh Token Lifetime | 30 days |
| Sliding Expiration | Enabled |
| Refresh Token Rotation | One-time use (rotated on every renewal) |
| Token Format | JWT (self-contained, RS256) |
| Key Storage | Dev: auto-generated ephemeral. Prod: `appsettings` or Azure Key Vault |

### 10.5 Auth Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/connect/authorize` | GET | Authorization endpoint (browser redirect) |
| `/connect/token` | POST | Token issuance |
| `/connect/userinfo` | GET | OIDC UserInfo |
| `/connect/logout` | GET/POST | End session, revoke tokens |
| `/connect/introspect` | POST | Token introspection |

### 10.6 ApplicationUser & ApplicationRole

```csharp
public class ApplicationUser : IdentityUser<Guid>
{
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string? ProfilePictureUrl { get; set; }
    public bool IsActive { get; set; } = true;
    public DateTime? LastLoginAt { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public string FullName => $"{FirstName} {LastName}".Trim();
}

public class ApplicationRole : IdentityRole<Guid>
{
    public string? Description { get; set; }
    public bool IsSystemRole { get; set; }    // Cannot be deleted via API
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
```

---

## 11. Default Admin Module

**Project:** `StartupTemplate.Admin`
**Route Prefix:** `/api/admin/v1/`
**Schema:** `plugin_admin`
**Seeding:** Runs on first startup via `IHostedService` (idempotent)

### 11.1 First-Run Seeding Sequence

On application startup, `AdminSeedService` (implements `IHostedService`) performs these steps if `SuperAdmin` role does not exist:

1. Create system roles: `SuperAdmin`, `Admin`, `User`
2. Assign all registered permissions to `SuperAdmin` role
3. Assign standard admin permissions to `Admin` role
4. Assign basic read permissions to `User` role
5. Create the default admin user from `appsettings.json`:

```json
{
  "AdminSeed": {
    "Email": "admin@example.com",
    "Password": "Admin@123456!",
    "FirstName": "Super",
    "LastName": "Admin"
  }
}
```

6. Assign `SuperAdmin` role to the seeded user
7. Log completion; skip entirely on subsequent startups (idempotent check)

### 11.2 User Management Endpoints

| Method | Route | Required Permission | Description |
|---|---|---|---|
| `GET` | `/api/admin/v1/users` | `users.read` | Paginated, filterable user list |
| `GET` | `/api/admin/v1/users/{id}` | `users.read` | Get user by ID |
| `POST` | `/api/admin/v1/users` | `users.create` | Create new user |
| `PUT` | `/api/admin/v1/users/{id}` | `users.update` | Update user profile |
| `DELETE` | `/api/admin/v1/users/{id}` | `users.delete` | Soft delete user |
| `POST` | `/api/admin/v1/users/{id}/activate` | `users.update` | Activate user account |
| `POST` | `/api/admin/v1/users/{id}/deactivate` | `users.update` | Deactivate user account |
| `POST` | `/api/admin/v1/users/{id}/reset-password` | `users.update` | Admin-initiated password reset |
| `GET` | `/api/admin/v1/users/{id}/roles` | `users.read` | List user's roles |
| `PUT` | `/api/admin/v1/users/{id}/roles` | `roles.assign` | Set user's roles (replace) |

### 11.3 Dashboard Stats Endpoint

```http
GET /api/admin/v1/dashboard/stats
Authorization: Bearer {token}
Required Permission: admin.dashboard
```

```json
{
  "data": {
    "totalUsers": 1234,
    "activeUsers": 1198,
    "inactiveUsers": 36,
    "totalRoles": 5,
    "totalPermissions": 42,
    "totalPages": 12,
    "loadedPlugins": 4,
    "recentLogins": [
      { "userId": "...", "email": "user@example.com", "loginAt": "2026-03-30T08:00:00Z" }
    ]
  }
}
```

### 11.4 Business Rules

- Email must be unique (case-insensitive)
- `SuperAdmin` role cannot be deleted or removed via API
- A user cannot delete or deactivate themselves
- Deleted users are soft-deleted; email is suffixed with `_deleted_{timestamp}` to allow re-registration
- Password changes are logged in the audit trail (no raw password stored)

---

## 12. Roles & Permissions Module

**Project:** `StartupTemplate.Permissions`
**Route Prefix:** `/api/permissions/v1/`
**Schema:** `plugin_permissions`

### 12.1 Data Model

```
ApplicationRole  (ASP.NET Identity)
  ├── Id              (Guid)
  ├── Name            (string, unique)
  ├── Description     (string?)
  ├── IsSystemRole    (bool)    ← Protected from deletion
  └── CreatedAt       (DateTime)

RolePermission
  ├── RoleId          (Guid FK → ApplicationRole)
  └── PermissionKey   (string)  ← e.g. "users.create"

UserRole  (ASP.NET Identity standard join table)
  ├── UserId          (Guid)
  └── RoleId          (Guid)
```

### 12.2 Permission Key Convention

```
Format: {resource}.{action}

Core permissions:
  users.create        users.read        users.update        users.delete
  roles.create        roles.read        roles.update        roles.delete
  permissions.assign  permissions.read
  pages.create        pages.manage
  admin.dashboard

Custom plugin permissions follow the same convention:
  reports.export        orders.approve        inventory.adjust
```

### 12.3 Permission Resolution

```
Effective Permissions(user) = UNION of permissions of ALL roles assigned to user
```

This union is computed at token issuance and embedded in the JWT `permissions` claim. The API validates permissions via a custom `[RequirePermission("key")]` attribute:

```csharp
// Attribute on controllers or minimal API endpoints
[RequirePermission("users.create")]
public async Task<IActionResult> CreateUser(CreateUserRequest request) { ... }

// Backed by an ASP.NET Core IAuthorizationHandler
// Reads the "permissions" claim from the JWT and validates the requirement
```

### 12.4 SuperAdmin Bypass

`SuperAdmin` role bypasses all permission checks in the `PermissionAuthorizationHandler`:

```csharp
if (context.User.IsInRole(SystemRoles.SuperAdmin))
{
    context.Succeed(requirement);
    return;
}
```

### 12.5 Roles & Permissions Endpoints

| Method | Route | Required Permission | Description |
|---|---|---|---|
| `GET` | `/api/permissions/v1/roles` | `roles.read` | Paginated roles list |
| `GET` | `/api/permissions/v1/roles/{id}` | `roles.read` | Role detail with permission list |
| `POST` | `/api/permissions/v1/roles` | `roles.create` | Create new role |
| `PUT` | `/api/permissions/v1/roles/{id}` | `roles.update` | Update role name / description |
| `DELETE` | `/api/permissions/v1/roles/{id}` | `roles.delete` | Delete non-system role |
| `GET` | `/api/permissions/v1/roles/{id}/permissions` | `permissions.read` | Get role's permission keys |
| `PUT` | `/api/permissions/v1/roles/{id}/permissions` | `permissions.assign` | Replace role's full permission set |
| `GET` | `/api/permissions/v1/permissions` | `permissions.read` | All permissions registered in PermissionRegistry |

---

## 13. Dynamic Pages Module

**Project:** `StartupTemplate.Pages`
**Route Prefix:** `/api/pages/v1/`
**Schema:** `plugin_pages`

### 13.1 Purpose

Allows admins to manage UI pages, their metadata, visibility, and access requirements at runtime without redeploying. Plugins declare their pages statically via `IPlugin.GetPages()`; admins can then override visibility, order, and required permissions.

### 13.2 Data Model

```
Page
  ├── Id                  (Guid, PK)
  ├── Slug                (string, unique)        "user-management"
  ├── Title               (string)                "User Management"
  ├── Description         (string?)
  ├── Route               (string)                "/admin/users"
  ├── Icon                (string?)               Lucide icon name
  ├── RequiredPermission  (string?)               null = authenticated users only
  ├── IsVisible           (bool)
  ├── IsSystem            (bool)                  Cannot delete if true
  ├── Order               (int)
  ├── ParentPageId        (Guid?)                 Nested pages / sub-navigation
  ├── PluginName          (string)
  ├── CreatedAt           (DateTime)
  └── UpdatedAt           (DateTime?)
```

### 13.3 Pages Endpoints

| Method | Route | Required Permission | Description |
|---|---|---|---|
| `GET` | `/api/pages/v1` | Authenticated | Pages visible to current user |
| `GET` | `/api/pages/v1/all` | `pages.manage` | All pages (admin view) |
| `GET` | `/api/pages/v1/{slug}` | Authenticated | Page by slug |
| `POST` | `/api/pages/v1` | `pages.create` | Create custom page |
| `PUT` | `/api/pages/v1/{id}` | `pages.manage` | Update page metadata |
| `DELETE` | `/api/pages/v1/{id}` | `pages.manage` | Delete non-system page |
| `PUT` | `/api/pages/v1/reorder` | `pages.manage` | Bulk reorder (accepts ordered ID array) |
| `PATCH` | `/api/pages/v1/{id}/visibility` | `pages.manage` | Toggle `IsVisible` |

### 13.4 Page Visibility Logic

```
Page is visible to user if:
  Page.IsVisible == true
  AND (Page.RequiredPermission == null OR user.HasPermission(Page.RequiredPermission))

SuperAdmin always sees all pages regardless of IsVisible or RequiredPermission
```

---

## 14. Quick App Template

**Location:** `templates/QuickAppPlugin/`
**Install:** `dotnet new install ./templates/QuickAppPlugin`

### 14.1 Purpose

A `dotnet new` template that scaffolds a complete, compilable plugin — backend + optional React feature folder — in under 5 minutes with zero manual wiring.

### 14.2 Usage

```bash
# Install template once
dotnet new install /path/to/StartupTemplate/templates/QuickAppPlugin

# Scaffold a new plugin
dotnet new quickapp-plugin \
  --name "Inventory" \
  --route-prefix "inventory" \
  --with-frontend true \
  --with-permissions true \
  --output ./src/Modules/Inventory/
```

### 14.3 Generated Backend Structure

```
StartupTemplate.Inventory/
├── InventoryPlugin.cs                        ← IPlugin implementation (auto-registers)
├── Controllers/
│   └── InventoryController.cs                ← CRUD endpoints with [RequirePermission]
├── Commands/
│   ├── CreateInventoryItemCommand.cs
│   └── CreateInventoryItemCommandHandler.cs
├── Queries/
│   ├── GetInventoryItemsQuery.cs
│   └── GetInventoryItemsQueryHandler.cs
├── Domain/
│   └── InventoryItem.cs                      ← Extends AuditableEntity
├── DTOs/
│   ├── InventoryItemDto.cs
│   ├── CreateInventoryItemRequest.cs
│   └── CreateInventoryItemValidator.cs       ← FluentValidation
├── Data/
│   ├── InventoryDbContext.cs                 ← Schema: plugin_inventory
│   ├── InventoryRepository.cs
│   └── Migrations/
│       └── .gitkeep
├── Permissions/
│   └── InventoryPermissions.cs               ← Permission key constants
└── StartupTemplate.Inventory.csproj
```

### 14.4 Generated Frontend Structure

```
frontend/src/features/inventory/
├── index.tsx                                 ← Exports route definitions
├── pages/
│   ├── InventoryListPage.tsx
│   └── InventoryDetailPage.tsx
├── components/
│   └── InventoryForm.tsx
├── hooks/
│   └── useInventory.ts                       ← TanStack Query hooks
├── api/
│   └── inventory.api.ts                      ← Type-safe API client
└── types/
    └── inventory.types.ts
```

### 14.5 Template Variables

| Variable | Format | Example |
|---|---|---|
| `PluginName` | PascalCase | `Inventory` |
| `pluginName` | camelCase | `inventory` |
| `plugin-name` | kebab-case | `inventory` |
| `RoutePrefix` | URL segment | `inventory` |
| `WithFrontend` | bool | `true` |
| `WithPermissions` | bool | `true` |

### 14.6 What Gets Auto-Wired

After scaffolding and adding the project reference to `Host.csproj`, the plugin automatically:
- Registers its DI services via `InventoryPlugin.ConfigureServices()`
- Maps its endpoints at `/api/inventory/v1/...`
- Registers its permissions in `PermissionRegistry`
- Adds its menu items to the sidebar
- Runs its EF Core migrations on startup

---

## 15. Frontend — React Application

**Location:** `frontend/startup-template-ui/`
**Stack:** React 18 + TypeScript + Vite + TanStack Query + Zustand + shadcn/ui + Tailwind CSS

### 15.1 Application Shell

```
App.tsx
├── OidcProvider (oidc-client-ts — wraps entire app)
├── QueryClientProvider (TanStack Query)
└── RouterProvider (React Router 6)
    ├── PublicLayout
    │   ├── /login          → LoginPage (triggers OIDC redirect)
    │   └── /callback       → OidcCallbackPage (exchanges code for tokens)
    └── ProtectedLayout (AuthGuard — redirects to /login if no token)
        ├── AppShell (Sidebar + Topbar)
        │   ├── Sidebar     ← Driven by /api/meta menu response
        │   └── Topbar      ← User avatar, notifications, theme toggle
        ├── /dashboard               → DashboardPage
        ├── /admin/users             → UsersListPage
        ├── /admin/users/:id         → UserDetailPage
        ├── /admin/roles             → RolesListPage
        ├── /admin/roles/:id         → RoleDetailPage
        ├── /admin/permissions       → PermissionMatrixPage
        ├── /admin/pages             → PagesManagerPage
        ├── /profile                 → UserProfilePage
        └── /plugins/*               → Dynamic plugin routes (lazy loaded)
```

### 15.2 OIDC Authentication Flow

```
1. User navigates to /dashboard (no token)
2. AuthGuard detects unauthenticated → redirects to /login
3. LoginPage calls oidcClient.signinRedirect()
4. Browser → GET /connect/authorize (OpenIddict)
5. OpenIddict renders login form
6. User submits credentials
7. OpenIddict validates → redirects to /callback?code=...&state=...
8. OidcCallbackPage calls oidcClient.signinRedirectCallback()
9. oidc-client-ts POSTs to /connect/token (PKCE exchange)
10. Tokens stored in oidc-client-ts memory/sessionStorage
11. AuthStore (Zustand) populated: user, permissions, roles
12. User redirected to originally requested URL
13. Silent renew runs in background before token expiry
```

### 15.3 Auth Store (Zustand)

```typescript
interface AuthStore {
  user: OidcUser | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  permissions: string[];
  roles: string[];

  // Actions
  login: () => Promise<void>;
  logout: () => Promise<void>;
  silentRenew: () => Promise<void>;

  // Guards
  hasPermission: (permission: string) => boolean;
  isInRole: (role: string) => boolean;
}
```

### 15.4 Permission Guards — Frontend

```tsx
// Component-level (hides unauthorized elements)
<PermissionGuard permission="users.create">
  <CreateUserButton />
</PermissionGuard>

// Route-level (redirects to 403 page)
{
  path: "/admin/users/create",
  element: (
    <RequirePermission permission="users.create" fallback={<ForbiddenPage />}>
      <CreateUserPage />
    </RequirePermission>
  )
}

// Hook-based (for conditional rendering)
const { hasPermission } = useAuth();
const canExport = hasPermission("reports.export");
```

### 15.5 Dynamic Sidebar from /api/meta

```typescript
// On login, fetch plugin metadata once and cache
const { data: meta } = useQuery({
  queryKey: ['app-meta'],
  queryFn: () => api.get('/api/meta'),
  staleTime: Infinity,  // Refetch only on login
});

// Sidebar items come from meta.menu, filtered by user permissions
const menuItems = meta?.menu.filter(item =>
  !item.requiredPermission || hasPermission(item.requiredPermission)
) ?? [];

// Plugin routes are lazy-loaded based on meta.pages
const dynamicRoutes = meta?.pages.map(page => ({
  path: page.route,
  lazy: () => import(`../features/${page.pluginName.toLowerCase()}/index.tsx`)
})) ?? [];
```

### 15.6 Key UI Pages Summary

| Page | Route | Permission | Description |
|---|---|---|---|
| Dashboard | `/dashboard` | `admin.dashboard` | KPI cards, recent activity |
| Users | `/admin/users` | `users.read` | Searchable, paginated table |
| User Create | `/admin/users/create` | `users.create` | Form + role assignment |
| User Detail | `/admin/users/:id` | `users.read` | Profile + role + audit history |
| Roles | `/admin/roles` | `roles.read` | Role list with permission count badges |
| Role Create/Edit | `/admin/roles/:id` | `roles.create` | Name, description, permission matrix |
| Permission Matrix | `/admin/permissions` | `permissions.read` | Full grid: roles × permissions |
| Pages Manager | `/admin/pages` | `pages.manage` | Drag-drop reorder, visibility toggle |
| Profile | `/profile` | Authenticated | Edit own name, avatar, change password |

### 15.7 Theming

- Light / Dark mode via CSS variables (shadcn/ui convention)
- Brand colors configurable in `tailwind.config.ts` (primary, secondary, accent)
- System theme detection on first load; user preference persisted in `localStorage`

---

## 16. Database & Persistence Strategy

### 16.1 Schema Organization

| Schema | Owner | Key Tables |
|---|---|---|
| `identity` | Host + OpenIddict | `AspNetUsers`, `AspNetRoles`, `AspNetUserRoles`, `OpenIddictApplications`, `OpenIddictTokens`, `OpenIddictAuthorizations`, `OpenIddictScopes` |
| `audit` | Core | `AuditLogs` |
| `plugin_admin` | Admin Module | (admin settings, seeds tracking) |
| `plugin_permissions` | Permissions Module | `RolePermissions` |
| `plugin_pages` | Pages Module | `Pages` |
| `plugin_{name}` | Each custom plugin | Plugin-specific tables |

### 16.2 EF Core DbContext per Plugin

```csharp
public class PermissionsDbContext : DbContext
{
    protected override void OnModelCreating(ModelBuilder builder)
    {
        builder.HasDefaultSchema("plugin_permissions");
        builder.ApplyConfigurationsFromAssembly(typeof(PermissionsDbContext).Assembly);
    }
}
```

### 16.3 Migration Strategy

- Each plugin runs `context.Database.MigrateAsync()` during host startup via `PluginMigrationService`
- Migration files live inside each plugin project under `Data/Migrations/`
- CI/CD: explicit `dotnet ef database update --project {PluginProject}` per context

### 16.4 Connection String

All DbContexts share the same connection string but separate schemas:

```json
{
  "ConnectionStrings": {
    "Default": "Host=localhost;Database=startup_template;Username=app;Password=secret"
  }
}
```

---

## 17. API Design Standards

### 17.1 URL Convention

```
/api/{plugin-prefix}/v{version}/{resource}
/api/{plugin-prefix}/v{version}/{resource}/{id}
/api/{plugin-prefix}/v{version}/{resource}/{id}/{sub-resource}

Examples:
  GET  /api/admin/v1/users
  POST /api/admin/v1/users
  GET  /api/admin/v1/users/{id}/roles
  PUT  /api/permissions/v1/roles/{id}/permissions
  GET  /api/pages/v1
```

### 17.2 Pagination Query Parameters

```
GET /api/admin/v1/users?page=1&pageSize=20&search=john&sortBy=createdAt&sortDirection=desc
```

| Parameter | Type | Default | Max | Description |
|---|---|---|---|---|
| `page` | int | 1 | — | 1-based page number |
| `pageSize` | int | 20 | 100 | Items per page |
| `search` | string | — | — | Free-text search |
| `sortBy` | string | `createdAt` | — | Field name to sort by |
| `sortDirection` | enum | `desc` | — | `asc` or `desc` |

### 17.3 HTTP Status Codes

| Scenario | Code |
|---|---|
| Success read / update | 200 |
| Resource created | 201 |
| Success no body (delete) | 204 |
| Bad request / malformed body | 400 |
| Not authenticated | 401 |
| Permission denied | 403 |
| Resource not found | 404 |
| Conflict (duplicate) | 409 |
| Validation failure | 422 |
| Server error | 500 |

### 17.4 Versioning Strategy

- URL path versioning: `/v1/`, `/v2/`
- Default version always resolves to latest stable
- Deprecated versions return `Sunset: {ISO date}` response header with 3-month minimum notice

---

## 18. Security Requirements

### 18.1 Authentication

- All non-public endpoints require a valid Bearer JWT issued by OpenIddict
- JWT validated with: `ValidateIssuer`, `ValidateAudience`, `ValidateLifetime`, `ValidateIssuerSigningKey`
- Tokens are revoked in the OpenIddict store on explicit logout
- Refresh tokens are one-time use and rotated on every renewal

### 18.2 Authorization Layers

| Layer | Mechanism | Location |
|---|---|---|
| Authenticated only | `[Authorize]` attribute | All non-public endpoints |
| Permission-based | `[RequirePermission("key")]` | Specific endpoints |
| Role-based override | `SuperAdmin` bypass in handler | `PermissionAuthorizationHandler` |
| Frontend guard | `<PermissionGuard>`, `useAuth().hasPermission()` | React components/routes |

### 18.3 HTTP Security Headers

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'; script-src 'self'; ...
```

### 18.4 CORS Configuration

```json
{
  "Cors": {
    "AllowedOrigins": ["http://localhost:5173"],
    "AllowedMethods": ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    "AllowedHeaders": ["Authorization", "Content-Type", "X-Correlation-ID"]
  }
}
```

### 18.5 Rate Limiting (ASP.NET Core Rate Limiter)

| Endpoint Group | Limit | Window |
|---|---|---|
| `/connect/token` | 10 requests | 1 minute per IP |
| `/api/**` (authenticated) | 300 requests | 1 minute per user |
| `/api/**` (unauthenticated) | 30 requests | 1 minute per IP |

### 18.6 Sensitive Data Handling

- Passwords: hashed by ASP.NET Identity PBKDF2 (100,000 iterations, SHA-256)
- Client secrets: hashed in OpenIddict store (never stored plaintext)
- Audit log PII fields: configurable exclusion via `[SensitiveData]` attribute (replaces values with `[REDACTED]`)
- Production secrets: loaded from environment variables or a secrets manager; never committed to source control

---

## 19. Non-Functional Requirements

### 19.1 Performance Targets

| Metric | Target |
|---|---|
| API P95 response (simple CRUD) | < 200 ms |
| API P95 response (complex queries) | < 500 ms |
| Token issuance | < 300 ms |
| App cold start (Docker) | < 15 seconds |
| Concurrent users (single instance) | 500 |

### 19.2 Reliability

| Scenario | Behavior |
|---|---|
| DB migration fails on startup | App exits with error code; Docker restarts |
| Plugin DLL fails to load | Log error + continue; plugin is skipped |
| Unhandled exception in request | GlobalExceptionMiddleware returns 500 Problem Details |
| Duplicate permission key from plugin | App refuses to start; logs clear error message |

### 19.3 Observability

| Concern | Implementation |
|---|---|
| Structured logging | Serilog → Console (dev), File / OpenTelemetry collector (prod) |
| Correlation IDs | `X-Correlation-ID` header propagated through all logs |
| Health checks | `GET /health` (liveness), `GET /health/ready` (DB connectivity) |
| Request tracing | `Activity` / W3C trace context headers per plugin |
| Metrics | ASP.NET Core built-in meters + OpenTelemetry export hook (pluggable) |

### 19.4 Testability

| Level | Framework | Coverage Target |
|---|---|---|
| Unit (Core, Shared) | xUnit + NSubstitute | > 85% |
| Integration (per module) | xUnit + Testcontainers (PostgreSQL) | > 70% |
| E2E (API contracts) | xUnit + `WebApplicationFactory` | All happy paths |
| Architecture | NetArchTest | Plugin isolation rules enforced |

### 19.5 Developer Experience

| Requirement | Implementation |
|---|---|
| One-command start | `docker compose up` starts DB + API + serves SPA |
| No secret config in dev | All dev defaults in `appsettings.Development.json` |
| Swagger UI | Available at `/swagger` in Development environment |
| Hot reload | `dotnet watch` supported for Host and all module projects |
| DB reset + reseed | `dotnet ef database drop; dotnet run` → clean seeded state |
| Frontend HMR | Vite HMR for instant React feedback |

---

## 20. Milestones & Delivery Plan

### Phase 1 — Foundation (Weeks 1–3)

| Deliverable | Done When |
|---|---|
| `StartupTemplate.Core` complete | All interfaces, entities, behaviors compile + unit tested |
| `StartupTemplate.Shared` complete | `IPlugin`, DTOs, constants, middleware defined |
| Plugin Engine (discovery + lifecycle) | 3 test plugins load and register correctly |
| OpenIddict embedded + token issuance | Login via Swagger returns valid JWT |
| ApplicationDbContext + ASP.NET Identity | Migrations run; SuperAdmin seeded on first run |
| `docker-compose.yml` | `docker compose up` starts everything cleanly |

### Phase 2 — Core Modules (Weeks 4–6)

| Deliverable | Done When |
|---|---|
| Admin Module — User CRUD API | All endpoints return `ApiResponse<T>`; unit tested |
| Permissions Module — Roles & Permissions API | Role change reflected in JWT on next login |
| `[RequirePermission]` attribute + handler | 403 returned for missing permission |
| Dynamic Pages Module | Pages CRUD + visibility toggle working |
| `/api/meta` endpoint | Returns merged plugin metadata for current user |

### Phase 3 — React Frontend (Weeks 7–9)

| Deliverable | Done When |
|---|---|
| OIDC login / logout / silent renew | Full flow working against real OpenIddict |
| Admin Panel — Users, Roles, Permissions | All CRUD flows complete |
| Permission guards (component + route) | Unauthorized elements hidden or show 403 page |
| Dynamic sidebar from `/api/meta` | Sidebar updates without code change |
| Pages Manager UI | Drag-drop reorder + visibility toggle |
| Dashboard stats page | Stats correctly displayed |

### Phase 4 — Quick App Template + Hardening (Weeks 10–11)

| Deliverable | Done When |
|---|---|
| `dotnet new quickapp-plugin` template | Generates runnable plugin in < 5 minutes |
| Plugin auto-registration | Routes, permissions, menu visible without manual wiring |
| Architecture unit tests (NetArchTest) | Plugin isolation violations caught in CI |
| Integration test suite (Testcontainers) | Auth, Admin, Permissions, Pages covered |
| README + Getting Started guide | New developer running in < 15 minutes |

### Phase 5 — Release (Week 12)

| Deliverable | Done When |
|---|---|
| Security headers + rate limiting configured | Checklist passed |
| Production `appsettings` template | No dev defaults in production config |
| GitHub template repository published | Public and `dotnet new install` verified |
| `v1.0.0` tag + release notes | Tagged and announced |

---

## 21. Acceptance Criteria

### 21.1 Template Bootstrap

- [ ] `docker compose up` starts PostgreSQL and the application without manual steps
- [ ] `GET /health` returns `200 Healthy`
- [ ] `GET /swagger` renders Swagger UI with all endpoints documented
- [ ] Default admin `admin@example.com` exists and can authenticate on first run
- [ ] Running the app a second time does not re-seed or throw errors (idempotent)

### 21.2 Authentication

- [ ] Login via OIDC returns an access token containing `roles` and `permissions` claims
- [ ] Sending an expired token returns `401 Unauthorized`
- [ ] Refresh token silently renews the access token
- [ ] Logout invalidates the refresh token; subsequent renewal attempts return `401`

### 21.3 Roles & Permissions

- [ ] Creating a role and assigning permissions is reflected in new access tokens after re-login
- [ ] `SuperAdmin` can call any endpoint regardless of its `[RequirePermission]` requirement
- [ ] Calling an endpoint without the required permission returns `403 Forbidden`
- [ ] Attempting to delete `SuperAdmin` or `Admin` system roles returns `409 Conflict`

### 21.4 Plugin System

- [ ] Dropping a valid plugin DLL in `/plugins` and restarting loads the plugin without changes to the host
- [ ] A plugin with a load error does not crash the host (error is logged; host continues)
- [ ] Plugin permissions appear in `/api/permissions/v1/permissions`
- [ ] Plugin menu items appear in the React sidebar for users with required permissions

### 21.5 Quick App Template

- [ ] `dotnet new quickapp-plugin --name Inventory` completes without errors
- [ ] Generated project compiles and runs after adding the project reference to `Host.csproj`
- [ ] Generated CRUD endpoints return correct `ApiResponse<T>` envelope
- [ ] Generated plugin permissions appear in `/api/meta`

### 21.6 Dynamic Pages

- [ ] Pages created via the API appear in the React sidebar after the next metadata refresh
- [ ] Setting `IsVisible = false` hides the page for regular users (SuperAdmin still sees it)
- [ ] Pages with a `RequiredPermission` are hidden from users who lack that permission

---

## 22. Glossary

| Term | Definition |
|---|---|
| **Plugin** | A self-contained .NET assembly implementing `IPlugin` — owns its routes, services, DbContext, migrations, and React UI bundle |
| **Host** | The ASP.NET Core 10 entry-point application that discovers and orchestrates all plugins |
| **Core Library** | `StartupTemplate.Core` — pure infrastructure abstractions: repository, CQRS, domain events, entity base classes. No business logic. |
| **Shared Library** | `StartupTemplate.Shared` — cross-cutting conveniences: `IPlugin` contract, DTOs, response envelopes, constants, middleware |
| **OpenIddict** | MIT-licensed OAuth 2.0 / OIDC authorization server embedded directly in the ASP.NET Core host |
| **RBAC** | Role-Based Access Control — permissions are assigned to roles; roles are assigned to users |
| **Permission Key** | A dot-separated string `{resource}.{action}` uniquely identifying one operation, e.g. `users.create` |
| **PermissionRegistry** | In-memory registry populated at startup from all `IPlugin.GetPermissions()` calls; validates uniqueness |
| **PageRegistry** | In-memory registry of declared plugin pages, used to drive the React sidebar and `/api/meta` |
| **PKCE** | Proof Key for Code Exchange — OAuth 2.0 extension securing public clients (SPAs) against authorization code interception |
| **CQRS** | Command Query Responsibility Segregation — commands mutate state; queries read state; enforced via MediatR |
| **Soft Delete** | Records are flagged `IsDeleted = true` rather than removed from the database, preserving history |
| **Seeding** | First-run process that inserts default data (super admin user, system roles, system permissions) |
| **Quick App Template** | A `dotnet new` project template that scaffolds a complete backend + frontend plugin in minutes |
| **AuditableEntity** | Entity base class that automatically tracks who created, updated, and deleted a record via EF Core interceptor |
| **Problem Details** | RFC 7807 standard format for HTTP error responses — includes `type`, `title`, `status`, `detail`, `traceId` |
| **Testcontainers** | .NET library that spins up real Docker containers (e.g. PostgreSQL) during integration tests |
| **NetArchTest** | .NET library for writing architecture fitness functions — used to enforce plugin isolation rules |
| **TanStack Query** | React library for server-state management (caching, refetching, pagination) — replaces manual `useEffect` data fetching |
| **oidc-client-ts** | TypeScript library implementing the OIDC client-side protocol (Authorization Code + PKCE, silent renew) |

---

*End of Document — Monolithic Plugin-Based Startup Template PRD v1.0.0*