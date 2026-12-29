# EF Core 9 Release Checklist

EF Core 9 acceptance is pending. Record implementation in the [feature matrix](efcore-9-feature-matrix.md)
and development work in the [gap matrix](efcore-9-gap-matrix.md). The EF10 release checklist owns
the common acceptance scenarios and historical evidence. Run branch-specific checks before claiming
EF9 acceptance. [Baseline acceptance scenarios](efcore-10-release-checklist.md#acceptance-requirements-by-feature)

## Maintenance 9.0.3 checkpoint

Prepared 2026-12-29 against published OceanBaseConnector 0.6.0. The package keeps the EF 9
dependency range and net9.0 asset. Connector 0.6.0 is a driver fix release with no public API
breaking change or EF-scope feature addition, so Provider runtime code is unchanged from 9.0.2.
Runtime and design-time configuration retain the Connector 0.5.0 CompatibilityMode contract; the
package guide owns migration instructions. Connector 0.6.0 includes OB20/ODP framing,
pooled-session reuse and compression dependency changes; the Provider acceptance scope remains
ordinary direct connections.

Local verification was completed on 2026-12-29 on Windows x64 (SDK 10.0.403, runtime 9.0.22).

- Release solution: 7,031 passed, 16 existing Specification skips, 0 failed; resolved Connector 0.6.0
  and bounded-major crypto packages Pkcs/Xml 9.0.23.
- Package: `Sharp.OceanBase.EntityFrameworkCore` 9.0.3 passed `Verify-Package.ps1`; local candidate
  SHA-256 `1D07F761EA0B87169995696FE62D93D4882AE06F7D1F74356093EA60DFF22A29`. Isolated PackageConsumer
  passed on EF 9.0.23 with default Provider 9.0.3; floor 9.0.0 remains an explicit override.
  Verify-Tooling passed on EF 9.0.23.
- Live database, samples, platform CI and publication are not part of this local preparation run and
  remain pending for the release revision. Evidence is under `artifacts/connector-060/`.

## Target and branch

- Record the exact fork revision of `efcore/10.0`, candidate revision, SDK, runtime, operating system and
  dependency resolution. The branch uses C# 13 and the .NET 9 runtime. CI uses the .NET 10 SDK to
  read the solution and build the `net9.0` projects.
- Target `Sharp.OceanBase.EntityFrameworkCore` 9.x with a `net9.0` asset and EF runtime dependencies in
  `[9.0.0,10.0.0)`. Build against the floor. Use EF 9.0.0 and 9.0.23 to exercise the
  dependency range. Align test, Design, Proxies, specification and `dotnet-ef` versions with each run.
- Verify the selected `OceanBaseConnector` asset and transitive dependencies. Connector 0.4.0 has a
  `net9.0` asset and is the initial compatibility target. Record the exact published dependency
  used in the candidate. Consult the repository's [branch and publication policy](version-support-matrix.md#branches-cicd-and-publishing).

## Release gates

| Gate | State | Required branch evidence |
| --- | --- | --- |
| R-01 Dependency and source identity | Local candidate passed; final revision pending | Candidate package 9.0.3 resolves Connector 0.6.0 and passes nuspec/asset checks. Repack and verify the final release revision before publication. |
| R-02 Local and relational specifications | Local candidate passed | Release suite passed 7,031 tests with 16 existing specification skips and 0 failures; resolved Connector 0.6.0. |
| R-03 Live database | Historical evidence only; 0.6.0 rerun pending | Earlier live runs belong to recorded 9.0.2 revisions and are not acceptance of this revision. Fresh both-mode live, sample and TLS checks remain pending. |
| R-04 Package compatibility | Local candidate passed; publication pending | Package archive/revision checks and isolated PackageConsumer on EF 9.0.23 passed against the local feed. Floor 9.0.0 remains an explicit override with the recorded baseline limitation. NuGet publication and hosted checks remain pending. |
| R-05 Migrations, scaffolding and code generation | Local candidate passed for 9.0.23 tooling; live checks pending | Verify-Tooling passed on EF 9.0.23 against the local package. Live migration sample and metadata/scaffolding checks remain pending for this revision. |
| R-06 Platform and CI | Patch CI pending | Local Windows checks pass. Linux/hosted branch CI and tag verification remain pending for this revision. |
| R-07 Deployment and compatibility modes | Historical direct profile only; 0.6.0 rerun pending | Earlier direct OceanBase 4.4.2.2 TLS Required evidence is historical. Connector 0.6.0 includes driver-side OB20/ODP changes; Provider acceptance of Proxy/HA/OB20, VerifyFull trust-chain/mTLS and distributed ambient transactions remains excluded or pending. |
| R-08 Review | Patch scope review recorded; independent review pending | Maintenance diff is limited to Connector/version metadata, consumer defaults and documentation; no Provider runtime changes. Independent review and final diff verification remain pending. |
| R-09 Sensitive data and database cleanup | Live rerun pending | No live database writes were performed in this local preparation; credentials and live cleanup evidence must be refreshed for the release revision. |
| R-10 Publication | Pending; not authorized | No tag, push or NuGet publication was performed or authorized. Prepare the final release revision and obtain authorization. |

## Recording results

Record exact restore, test, package and tooling commands and their candidate identity at the affected
gate. Keep detailed logs and TRX in ignored `artifacts/`. Use EF9-generated artifacts for tooling
checks and reuse the EF10 scenario list only to select cases. The package-content script and isolated
consumers must verify the candidate independently of project references.

## Historical initial stable release preparation

The Windows package checkpoint `3c10a30` passed the Release solution, package archive and
source revision checks, and isolated consumers on EF 9.0.0 and 9.0.23. The package-only
live probes passed MySQL and Oracle direct connections and four MySQL computed-column migration
cases with TLS disabled. NuGet.org had no package under the selected ID at the time of the check,
and the resolved package and consumer dependencies had no matches in the live NuGet advisory feed.
Evidence is under `artifacts/release-prep/ef9/` and `artifacts/release-prep/audit.log`.
Hosted verification of `ci-cd.yml` and activation of the release repository's NuGet Trusted
Publishing policy remain pending. See the [release policy](version-support-matrix.md#branches-cicd-and-publishing).
The EF9 specification project also passed after updating its private MSBuild dependency to
17.8.43. The repeated advisory check found no matches in that test graph.

## Historical initial local acceptance evidence

Evidence is from the local `efcore/9.0` port based on `24f168a`, with Windows, SDK
10.0.403 and .NET runtime 9.0.22. Logs and TRX files are under `artifacts/efcore9-port/`.
The source revision embedded in local packages identifies the fork used at pack time.

- **R-01** — The floor restore selected EF Core 9.0.0 and the Connector 0.4.0 `net9.0` asset.
  Checking each 42-package Provider dependency graph against the NuGet advisory data found no
  matches. The direct NuGet CLI audit could not reach the feed because of a Schannel error.
- **R-02** — EF Core 9.0.0 and 9.0.23 each passed 7,026 Windows Release cases, including 2,904 unit,
  2,582 intercepted functional, 2 consumer configuration and 1,538 relational specification cases.
  The 16 intentional specification skips cover inherited model-building requirements outside the
  Provider's stated scope. See the [specification suite source](../../tests/OceanBase.EntityFrameworkCore.SpecificationTests/).
- **R-03 and R-05** — The full Windows Release live suite passed 939 cases against OceanBase
  4.4.2.2 with EF Core 9.0.0, including both MySQL and Oracle, with zero failures or skips.
  See `test-results/ef9-resumed-live.trx` under the evidence directory. The final run disabled
  xUnit collection parallelism after network interruptions in the earlier parallel run and
  corrected the cross-tenant graph expectation for EF9's all-filter disable API.
  The final feature sample passed 24 asynchronous and 24 synchronous scenarios across MySQL and
  Oracle. The migration sample generated and compiled
  migrations with `dotnet-ef` 9.0.0, then applied, upgraded, rolled back and verified cleanup in both
  modes. See `net9-final-sample-*.log` under the evidence directory.
- **R-04 and R-05** — Package `9.0.0-net9-finalcheck` passed archive, TFM and dependency range
  checks. Strict restores rejected EF Core 8.0.0 and 10.0.0. Package-only consumers and tooling
  passed with EF Core 9.0.0 and 9.0.23. In both modes the tooling generated and compiled
  reverse-engineered and compiled models, including proxies, checked pending model changes,
  generated migration scripts, and built and launched the `win-x64` bundle with `--help`.
  Migration lock failure and cancellation paths passed with intercepted commands. After updating the
  embedded README, the package was repacked and verified to retain identical Provider binaries,
  dependencies and assets. The repacked SHA-256 is
  `9fddcdf88edd4686848953c6c752acd68a15f688d549a271f452e2d1398ad7fa`.
- **R-06** — Local Windows verification is available. The branch workflow defines Windows and
  Linux validation. Hosted runner results remain pending.
- **R-07** — The direct MySQL and Oracle profiles use the configured test accounts and namespaces
  on OceanBase 4.4.2.2 with TLS disabled. Oracle generated-value scenarios opt in to
  `UseOraclePrepareExecute`. Proxy, TLS verification and HA require their own evidence.
- **R-08** — The port review identified and corrected failed ambient enlistment cleanup, Oracle
  credential-command interception and the inherited selective-filter assertion. Focused tests
  cover both sync and async paths. The compiled-model documentation follows the EF9 tooling
  results. Query precompilation and NativeAOT remain unverified under 9P-11.
- **R-09** — The first synchronous feature-sample attempt lost its connection during cleanup.
  Both sample-owned MySQL tables were individually dropped and verified absent. The synchronous
  retry passed. The successful final live run passed its per-fixture cleanup checks. An earlier
  interrupted run has no complete cleanup record. Historical objects of uncertain ownership are
  outside the cleanup scope.
