# OceanBase Entity Framework Core provider

[![CI/CD](https://github.com/cocosip/efcore.oceanbase/actions/workflows/ci-cd.yml/badge.svg?branch=efcore%2F9.0)](https://github.com/cocosip/efcore.oceanbase/actions/workflows/ci-cd.yml)
[![NuGet](https://img.shields.io/nuget/v/Sharp.OceanBase.EntityFrameworkCore.svg)](https://www.nuget.org/packages/Sharp.OceanBase.EntityFrameworkCore/)
[![NuGet downloads](https://img.shields.io/nuget/dt/Sharp.OceanBase.EntityFrameworkCore.svg)](https://www.nuget.org/packages/Sharp.OceanBase.EntityFrameworkCore/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![.NET 9](https://img.shields.io/badge/.NET-9.0-512BD4)](https://github.com/cocosip/efcore.oceanbase/tree/efcore/9.0)

Entity Framework Core 9 provider for OceanBase MySQL and Oracle compatibility modes, built on the managed
[OceanBaseConnector](https://www.nuget.org/packages/OceanBaseConnector) ADO.NET driver. It brings
modeling, LINQ translation, writes, transactions, schema creation, migrations and reverse engineering
to OceanBase tenants from ordinary .NET applications.

Repository: [cocosip/efcore.oceanbase](https://github.com/cocosip/efcore.oceanbase) ·
Package: [Sharp.OceanBase.EntityFrameworkCore](https://www.nuget.org/packages/Sharp.OceanBase.EntityFrameworkCore/)

## Packages

| Package | Version | Target framework | Purpose |
| --- | --- | --- | --- |
| `Sharp.OceanBase.EntityFrameworkCore` | [![NuGet 9.0.3](https://img.shields.io/badge/NuGet-9.0.3-blue.svg)](https://www.nuget.org/packages/Sharp.OceanBase.EntityFrameworkCore/) | `net9.0` | EF Core 9 provider for OceanBase MySQL and Oracle compatibility modes. |

The package accepts EF Core `[9.0.0,10.0.0)`, uses the `OceanBaseConnector` 0.6.0 or later public API and
aligns its Design, Proxies and migration dependencies with the selected EF Core patch.
Connector 0.6.0 has no public API breaking changes; its OB20/ODP framing, pooled-session reuse and
compression updates are driver-side and do not expand the provider's accepted deployment profile.

## Install

```shell
dotnet add package Sharp.OceanBase.EntityFrameworkCore --version 9.0.3
```

## Documentation

- [Provider guide](src/OceanBase.EntityFrameworkCore/README.md)
- [Feature inventory](docs/efcore/efcore-9-feature-matrix.md)
- [Gap inventory](docs/efcore/efcore-9-gap-matrix.md)
- [Release checklist](docs/efcore/efcore-9-release-checklist.md)
- [Samples](samples/README.md)

## License

[MIT](LICENSE). See the [license text](LICENSE).
