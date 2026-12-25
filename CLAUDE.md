# CLAUDE.md

## What this is
FullStackHero .NET Starter Kit: a backend that serves many customers ("tenants") from one app.
It is split into modules. We are working in **Catalog**, which handles brands, categories and products.

## Stack and constraints
.NET 10, EF Core, PostgreSQL. Requests go through Mediator (`using Mediator;`), not MediatR.
No new packages without asking. Versions go in `src/Directory.Packages.props`, not in a `.csproj`.
Don't change `src/BuildingBlocks/` without asking. Every module depends on it.

## Run and test
Run these from the repo root. Those marked (Docker) need Docker running.
- Build: `dotnet build src/FSH.Starter.slnx` (warnings count as errors)
- Unit tests: `dotnet test src/Tests/Catalog.Tests`
- Structure tests: `dotnet test src/Tests/Architecture.Tests` (checks many of the rules below)
- API tests (Docker): `dotnet test src/Tests/Integration.Tests --filter "FullyQualifiedName~Tests.Catalog"`
- Run everything (Docker, Node): `dotnet run --project src/Host/FSH.Starter.AppHost`, then open `https://localhost:7030/scalar` to try the API

## Files
- `src/BuildingBlocks/`: shared code. `src/Host/`: the apps you start. `src/Tests/`: all tests.
- `src/Modules/Catalog/Modules.Catalog.Contracts/`: what other modules may use (commands, queries, DTOs, permissions).
- `src/Modules/Catalog/Modules.Catalog/`: the private code (`Domain/`, `Data/`, `Features/`).

Each feature has its own folder. Copy `Features/v1/Brands/CreateBrand/` as a starting point:
- `CreateBrandCommand.cs` (in Contracts, under `v1/Brands/`): the data the request carries
- `CreateBrandEndpoint.cs`: the URL and required permission; no business logic. Add it to `MapEndpoints` in `CatalogModule.cs`.
- `CreateBrandCommandValidator.cs`: checks the input
- `CreateBrandCommandHandler.cs`: does the work

## Rules
- **Module boundaries:** use another module only through its `.Contracts` project, never its private code.
- **Validators:** every command and every paged query needs one. Don't add to the `KnownMissing` lists in the tests to get around this.
- **Permissions:** every endpoint calls `.RequirePermission(...)`. A new permission needs a constant and an entry in `CatalogPermissions.All`.
- **Tenant isolation:** one tenant must never see another's data. This is automatic, so don't bypass it:
  - Keep `base.OnModelCreating` as the last line in `CatalogDbContext.OnModelCreating`.
  - Don't put `IGlobalEntity` on an entity without asking. It shares that data with every tenant.
- **Soft delete:** `Remove()` hides brands, categories and products instead of erasing them.
  - To read deleted rows, use `IgnoreQueryFilters([QueryFilters.SoftDelete])`.
  - Never use an empty `IgnoreQueryFilters()`. It also turns off tenant isolation.
- **Warnings:** fix the cause. Don't silence a warning or weaken a test to get a green build.

## Done means
The build passes, the unit and structure tests pass, new behavior has a test, and you tell me what you tested and what you didn't.
