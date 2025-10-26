### Clean Architecture Layers


<html>
<body>

Layer | Description | Dependency
-- | -- | --
Domain (inner layer) | Contains core business logic — Entities, Value Objects, and Interfaces (e.g., IProductRepository). | None
Application | Contains business use cases — Commands, Queries, DTOs, and service interfaces. Uses MediatR or CQRS pattern. | Domain
Infrastructure (outer layer) | Contains database context (EF Core), repositories, and external service implementations. | Application, Domain
API (Presentation) | Entry point — handles HTTP requests via controllers or minimal APIs. | Application
</body>
</html>

### Final Project Layout

```
MyApp.sln
│
├── MyApp.Domain
│   ├── Entities/
│   └── Interfaces/
│
├── MyApp.Application
│   └── Services/
│
├── MyApp.Infrastructure
│   └── Repositories/
│
└── MyApp.API
    ├── Controllers/
    └── Program.cs
```
✅ Summary

DB Layer = Infrastructure → Persistence (EF Core, Repository)

Core Logic = Domain + Application

API = Entry Point

Dependency Flow →

```
API → Application → Domain
     ↘ Infrastructure
```
