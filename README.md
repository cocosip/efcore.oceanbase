# OceanBase Entity Framework Core provider

[![CI/CD](https://github.com/cocosip/efcore.oceanbase/actions/workflows/ci-cd.yml/badge.svg?branch=efcore%2F10.0)](https://github.com/cocosip/efcore.oceanbase/actions/workflows/ci-cd.yml)
[![NuGet](https://img.shields.io/nuget/v/Sharp.OceanBase.EntityFrameworkCore.svg)](https://www.nuget.org/packages/Sharp.OceanBase.EntityFrameworkCore/)
[![NuGet downloads](https://img.shields.io/nuget/dt/Sharp.OceanBase.EntityFrameworkCore.svg)](https://www.nuget.org/packages/Sharp.OceanBase.EntityFrameworkCore/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](https://github.com/cocosip/efcore.oceanbase/tree/efcore/10.0)

Entity Framework Core provider for OceanBase MySQL and Oracle compatibility modes, built on the managed
[OceanBaseConnector](https://www.nuget.org/packages/OceanBaseConnector) ADO.NET driver. It brings
modeling, LINQ translation, writes, transactions, schema creation, migrations and reverse engineering
to OceanBase tenants from ordinary .NET applications.

Repository: [cocosip/efcore.oceanbase](https://github.com/cocosip/efcore.oceanbase) ·
Package: [Sharp.OceanBase.EntityFrameworkCore](https://www.nuget.org/packages/Sharp.OceanBase.EntityFrameworkCore/)

## Packages

| Package | Version | Target framework | Purpose |
| --- | --- | --- | --- |
| `Sharp.OceanBase.EntityFrameworkCore` | [![NuGet 10.0.3](https://img.shields.io/badge/NuGet-10.0.3-blue.svg)](https://www.nuget.org/packages/Sharp.OceanBase.EntityFrameworkCore/) | `net10.0` | EF Core 10 provider for OceanBase MySQL and Oracle compatibility modes. |

## Install

```shell
dotnet add package Sharp.OceanBase.EntityFrameworkCore --version 10.0.3
```

| EF Core major | Package version | Target framework | EF Core dependency | Branch |
| --- | --- | --- | --- | --- |
| 10 | 10.0.3 | `net10.0` | `[10.0.0,11.0.0)` | `efcore/10.0` |
| 9 | 9.0.3 | `net9.0` | `[9.0.0,10.0.0)` | `efcore/9.0` |
| 8 | 8.0.3 | `net8.0` | `[8.0.0,9.0.0)` | `efcore/8.0` |

The table lists the next maintenance versions; 8.0.2, 9.0.2 and 10.0.2 are the latest published
packages on NuGet.org.
Match the package major to the application's EF Core major;
`Microsoft.EntityFrameworkCore`, `Microsoft.EntityFrameworkCore.Relational` and
`OceanBaseConnector` 0.6.0 or later are package dependencies. Each release branch records its own
acceptance evidence — see [version support](docs/efcore/version-support-matrix.md).

The maintenance releases use the Connector 0.5.0 `CompatibilityMode` configuration API
(with a minimum package version of 0.6.0). Connector 0.6.0 has no public API breaking changes; its
OB20/ODP framing, pooled-session reuse and compression updates are driver-side and do not expand the
provider's accepted deployment profile.
See the [upgrade notes](src/OceanBase.EntityFrameworkCore/README.md#upgrade-from-800-900-or-1000)
before updating an application or its connection strings.

## Quick start

Select the tenant's compatibility mode explicitly and keep the connection string in configuration:

```csharp
using Microsoft.EntityFrameworkCore;
using OceanBase.EntityFrameworkCore;

public sealed class AppDbContext(string connectionString) : DbContext
{
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        => optionsBuilder
            .UseOceanBase(connectionString, OceanBaseCompatibilityMode.MySql)
            .EnableOceanBaseSchemaManagement("app_database");
}
```

```csharp
// Order is an ordinary entity type; conventions create its table, key and indexes.
var connectionString = configuration.GetConnectionString("OceanBase");
await using var context = new AppDbContext(connectionString);

await context.Database.EnsureCreatedAsync(); // supported tables and HasData for a provisioned namespace
context.Orders.Add(new Order { Number = "SO-1001" });
await context.SaveChangesAsync();
```

The mode must match the tenant; a supplied `OceanBaseConnection` is validated rather than rewritten.
Connection configuration (authentication, TLS, pooling, routing) belongs to OceanBaseConnector.
See the [package guide](src/OceanBase.EntityFrameworkCore/README.md) for migrations, scaffolding,
retries, split queries, compiled models, sequences, JSON documents and bulk DML.

## Documentation

| Topic | Document |
| --- | --- |
| Package usage, configuration and examples | [Package guide](src/OceanBase.EntityFrameworkCore/README.md) |
| Per-feature behavior, storage mappings and boundaries | [Provider behavior](docs/provider-behavior.md) |
| EF Core 10 implementation status | [Feature inventory](docs/efcore/efcore-10-feature-matrix.md) |
| EF Core 10 gaps, owners and closure conditions | [Gap inventory](docs/efcore/efcore-10-gap-matrix.md) |
| EF Core 10 tests, packages and release gates | [Release checklist](docs/efcore/efcore-10-release-checklist.md) |
| Layer responsibilities and source map | [Architecture](docs/provider-architecture.md) |
| Branch, porting and publishing policy | [Version support](docs/efcore/version-support-matrix.md) |
| Build, test, credential and review rules | [Repository guidelines](docs/repository-guidelines.md) |
| Runnable console and migration probes | [Samples](samples/README.md) |

Start at the [documentation index](docs/README.md) if you are looking for a specific inventory.

## Repository layout

    src/OceanBase.EntityFrameworkCore/          EF Core provider
    tests/                                      Unit, functional, specification, consumer and live tests
    samples/                                    Feature probe and migration validation consoles
    docs/                                       Support contracts, inventories and repository rules

The provider consumes only public OceanBaseConnector APIs. Protocol, authentication, TLS, pooling and
wire codec work belongs to the connector project; EF-side mapping, translation, update and migration
behavior belongs here.

## Building and testing

Requires the .NET 10 SDK on this `efcore/10.0` branch for the `net10.0` provider and solution:

```shell
dotnet build OceanBase.EntityFrameworkCore.slnx -c Release
dotnet test OceanBase.EntityFrameworkCore.slnx -c Release
dotnet vstest tests/OceanBase.EntityFrameworkCore.SpecificationTests/bin/Release/net10.0/OceanBase.EntityFrameworkCore.SpecificationTests.dll
```

The solution run uses xUnit v3 on Microsoft.Testing.Platform. The EF Core specification suite stays on
xUnit v2 because the specification-test package is compiled against it, so it runs separately through
`dotnet vstest`.

The default solution run excludes live database tests. They are opt-in and read connection strings from
the `OceanBase.EntityFrameworkCore.LiveTests` User Secrets store
(`ConnectionStrings:OceanBaseMySql` and `ConnectionStrings:OceanBaseOracle`):

```powershell
$env:OCEANBASE_RUN_LIVE_TESTS = '1'
dotnet test tests/OceanBase.EntityFrameworkCore.LiveTests -c Release
```

Never commit credentials or connection strings. Live schema tests create and remove only the objects
they own, in a namespace the operator has authorized. See the
[repository guidelines](docs/repository-guidelines.md) and the
[release checklist](docs/efcore/efcore-10-release-checklist.md) for the full command set and recording
rules.

## Contributing

Read [AGENTS.md](AGENTS.md) and the [repository guidelines](docs/repository-guidelines.md) before
changing behavior. Public behavior, unsupported features and server prerequisites are documented before
implementation; feature IDs from the [feature inventory](docs/efcore/efcore-10-feature-matrix.md) and
[gap inventory](docs/efcore/efcore-10-gap-matrix.md) are named in review.

## License

[MIT](LICENSE). See the [license text](LICENSE).
