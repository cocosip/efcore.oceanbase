# EF Core 8 Release Checklist

Record implementation in the [feature matrix](efcore-8-feature-matrix.md)
and development work in the [gap matrix](efcore-8-gap-matrix.md). The EF10 release checklist owns
the common acceptance scenarios and historical evidence. Run branch-specific checks before claiming
EF8 acceptance. [Baseline acceptance scenarios](efcore-10-release-checklist.md#acceptance-requirements-by-feature)

## Maintenance 8.0.3 checkpoint

Prepared 2026-12-29 against published OceanBaseConnector 0.6.0. The package keeps the EF 8
dependency range, `Microsoft.Extensions.Caching.Memory` 8.0.1 minimum and net8.0 asset. Connector
0.6.0 is a driver fix release with no public API breaking change or EF-scope feature addition, so
Provider runtime code is unchanged from 8.0.2. Runtime and design-time configuration retain the
Connector 0.5.0 CompatibilityMode contract; the package guide owns migration instructions.
Connector 0.6.0 includes OB20/ODP framing, pooled-session reuse and compression dependency changes;
the Provider acceptance scope remains ordinary direct connections.

Local verification was completed on 2026-12-29 on Windows x64 (SDK 10.0.403, runtime 8.0.33).

- Release solution: 5,818 passed, 0 skipped, 0 failed; resolved Connector 0.6.0 and bounded-major
  crypto packages Pkcs 8.0.2/Xml 8.0.5.
- Package: `Sharp.OceanBase.EntityFrameworkCore` 8.0.3 passed `Verify-Package.ps1` (including the
  `Microsoft.Extensions.Caching.Memory` 8.0.1 dependency); local candidate SHA-256
  `CEC7863C1334FBF6AF4DE8755B6A187A27F3BFEF5AF166F12CB67FF6C0F97A12`. Isolated PackageConsumer
  passed on EF 8.0.34 with default Provider 8.0.3; floor 8.0.0 remains an explicit override with
  the recorded baseline limitation. Verify-Tooling passed on EF 8.0.34.
Live database verification was completed on 2026-12-30 against OceanBase 4.4.2.2 standalone through
its ordinary direct endpoint (port 2881). MySQL live tests used a tenant administrator connection,
which is required for sequence catalog metadata; Oracle live tests used the application and
management connections.

- Live suite: 36 classes / 967 cases passed with 0 failed and 0 skipped (including 11 local
  `ReadOnlyQueryProfileTests` shape checks). Seven classes / 205 cases passed under
  `TLS Mode=Required`; twenty-nine classes / 762 cases passed under the recorded TLS Disabled
  ordinary-direct profile (`OCEANBASE_LIVE_DISABLE_TLS=1`) after concurrent branch runs overloaded
  the server and TLS Required retries hit connection resets. `LiveConnectionTests` is included in
  the TLS Required classes and passed 2/2. Logs and TRX evidence are in ignored
  `artifacts/connector-060/ef8/live/final/`.
- Live environment: MySQL string-query tests require `utf8mb4_bin` or `utf8mb4_unicode_ci`; the
  `appdb` default collation was temporarily set to `utf8mb4_bin` for the recorded string-query run
  and restored to its original `utf8mb4_general_ci`. Post-run catalogs show zero remaining test-owned
  `EFT_` tables or sequences. Samples and hosted platform CI remain pending for the release revision.

## Target and branch

- Record the exact fork revision of the completed `efcore/9.0` branch, candidate revision, SDK, runtime, operating system and
  dependency resolution. Use an SDK that reads the existing solution and install the .NET 8 runtime
  for `net8.0` tests. Treat later runtime targets as separate acceptance profiles.
- Target `Sharp.OceanBase.EntityFrameworkCore` 8.x with a `net8.0` asset and EF runtime dependencies in
  `[8.0.0,9.0.0)`. Build against the floor. Use EF 8.0.0 and 8.0.34 to exercise the
  dependency range. Align test, Design, Proxies, specification and `dotnet-ef` versions with each run.
- Verify the selected `OceanBaseConnector` asset and transitive dependencies. Connector 0.4.0 has a
  `net8.0` asset and is the initial compatibility target. Record the exact published dependency
  used in the candidate. Consult the repository's [branch and publication policy](version-support-matrix.md#branches-cicd-and-publishing).

## Release gates

| Gate | State | Required branch evidence |
| --- | --- | --- |
| R-01 Dependency and source identity | Local candidate passed; final revision pending | Candidate package 8.0.3 resolves Connector 0.6.0 and passes nuspec/asset checks. Repack and verify the final release revision before publication. |
| R-02 Local and relational specifications | Local candidate passed | Release suite passed 5,818 tests with 0 failures or skips; resolved Connector 0.6.0. |
| R-03 Live database | Live suites passed; samples pending | Both modes passed 36 live classes / 967 cases on OceanBase 4.4.2.2 direct port 2881: 7 classes / 205 cases under TLS Required and 29 classes / 762 cases under the recorded TLS Disabled ordinary-direct profile. Isolation and migration samples remain pending. |
| R-04 Package compatibility | Local candidate passed; publication pending | Package archive/revision checks and isolated PackageConsumer on EF 8.0.34 passed against the local feed. Floor 8.0.0 remains an explicit override with the recorded baseline limitation. NuGet publication and hosted checks remain pending. |
| R-05 Migrations, scaffolding and code generation | Local candidate passed for 8.0.34 tooling; live metadata/scaffolding passed; sample migration pending | Verify-Tooling passed on EF 8.0.34 against the local package, and live metadata/scaffolding tests passed in the recorded live suite. The migration sample remains pending. |
| R-06 Platform and CI | Patch CI pending | Local Windows live and solution checks pass. Linux/hosted branch CI and tag verification remain pending for this revision. |
| R-07 Deployment and compatibility modes | Ordinary direct profile passed; extended deployments unverified | OceanBase 4.4.2.2 direct port 2881 passed both modes under TLS Required (7 classes / 205 cases, including `LiveConnectionTests` 2/2) and under the recorded TLS Disabled ordinary-direct profile (29 classes / 762 cases). Connector 0.6.0 includes driver-side OB20/ODP changes; Provider acceptance of Proxy/HA/OB20, VerifyFull trust-chain/mTLS and distributed ambient transactions remains excluded or pending. |
| R-08 Review | Patch scope review recorded; independent review pending | Maintenance diff is limited to Connector/version metadata, consumer defaults and documentation; no Provider runtime changes. Independent review and final diff verification remain pending. |
| R-09 Sensitive data and database cleanup | Passed for recorded live runs | Post-run MySQL and Oracle catalogs show zero leftover test-owned `EFT_` tables or sequences; `appdb` default collation was restored to `utf8mb4_general_ci`. No credentials or connection strings were recorded. |
| R-10 Publication | Authorized; release execution and hosted publication pending | The user authorized release tags, branch push and the matching CI/CD publication for 8.0.3, 9.0.3 and 10.0.3 on 2026-12-30. Tag verification and NuGet publication results remain pending. |

## Recording results

Record exact restore, test, package and tooling commands and their candidate identity at the affected
gate. Keep detailed logs and TRX in ignored `artifacts/`. Use EF8-generated artifacts for tooling
checks and reuse the EF10 scenario list only to select cases. The package-content script and isolated
consumers must verify the candidate independently of project references.

## Historical initial stable release preparation

The Windows package checkpoint `156c9bc` passed the Release solution, package archive and
source revision checks, and isolated consumers on EF 8.0.0 and 8.0.34. The package-only
live probes passed MySQL and Oracle direct connections and four MySQL computed-column migration
cases with TLS disabled. NuGet.org had no package under the selected ID at the time of the check,
and the resolved package and consumer dependencies had no matches in the live NuGet advisory feed.
Evidence is under `artifacts/release-prep/ef8/` and `artifacts/release-prep/audit.log`.
Hosted verification of `ci-cd.yml` and activation of the release repository's NuGet Trusted
Publishing policy remain pending. See the [release policy](version-support-matrix.md#branches-cicd-and-publishing).

## Historical initial local acceptance evidence

The branch starts from `efcore/9.0` revision `7ca675f`. Windows ran SDK 10.0.403 with the
.NET 8.0.33 runtime. Local logs, TRX files and packages are under `artifacts/efcore8-port/`.

- **R-01** — Release assets selected `net8.0` and OceanBaseConnector 0.4.0. NuGet advisory
  data dated November 19, 2026 identified affected floor dependencies. The branch pins
  `Microsoft.Extensions.Caching.Memory` 8.0.1 and raises the private floor tooling graph to
  `System.Text.Json` 8.0.5. A repeat audit of the Provider, package-consumer and
  tooling graphs for both patches found zero matches. See `audit-secured.log` and
  `audit-tooling-secured.log`.
- **R-02** — `dotnet test OceanBase.EntityFrameworkCore.slnx -c Release --no-restore -m:1 -nr:false`
  passed 5,813 cases with EF 8.0.0 and 5,817 with EF 8.0.34. Each passed 2,775 unit, 2,450
  intercepted functional and 2 consumer configuration tests. The six relational model-building
  families passed 586 and 590 cases respectively, in both modes. There were zero failures or skips.
  See `secured-floor.log` and `secured-patch.log`. The patch run resolves matching EF runtime,
  Design, Proxies and specification packages through `EfCore8Patch.Packages.props`.
- **R-03** — The final serial Release live run with EF 8.0.0 passed 931 cases across MySQL
  and Oracle, with zero failures or skips. See `test-results/live-secured-full.trx`.
  The feature sample passed 24 synchronous and 24 asynchronous scenarios across both modes.
  See `sample-secured-sync.log` and `sample-secured-async.log`.
  In earlier runs two MySQL namespace probes failed with a connection reset or timeout before
  fixture DDL. The affected test families passed all 20 focused retry cases before the full
  rerun. See `live-final.log`, `live-secured-collections.log` and `live-secured-retry.log`.
- **R-04** — The floor build passed the package archive, dependency and revision checks.
  Both package-only consumers passed against the same package with EF 8.0.0 and 8.0.34.
  Strict restore rejected EF 7.0.0 with NU1605 and EF 9.0.0 with NU1608. See
  `consumer-secured-*.log` and `negative-secured-*.log`.
- **R-05** — `samples/OceanBaseProviderValidation/Run-Migrations.ps1 -Mode Both -NoTls`
  with `dotnet-ef` 8.0.0 generated and compiled both revisions and wrote forward,
  idempotent and rollback SQL. Both modes passed initial application, upgrade with data
  preservation, rollback, repeat application, rollback to zero and cleanup. See
  `live-migrations-floor.log`. Use external deployment serialization for migrations.
  `tests/OceanBase.EntityFrameworkCore.ToolingConsumer/Verify-Tooling.ps1` with matching
  8.0.0 and 8.0.34 CLIs verified the same floor package. Both modes passed catalog
  scaffolding, generated model compilation with and without proxies, model-change checks,
  migration script generation and `win-x64` bundle startup with `--help`. See
  `tooling-secured-*.log`.
- **R-06** — The branch workflow defines Release verification and package-content checks
  on Windows and Linux. Hosted runner results remain pending.
- **R-07** — The recorded profiles use direct MySQL and Oracle connections to OceanBase
  4.4.2.2 with the configured test accounts and TLS disabled. Oracle generated-value cases
  use the public Connector `UseOraclePrepareExecute` option.
- **R-08** — Review covered EF8 collection mapping and query-plan reuse, nullable Boolean
  bulk setters, async cancellation and command return, .NET 8 temporal arithmetic,
  migration command ordering and model-managed data. The review fixed colliding aliases
  for independent empty collection roots and corrected package fixture expectations
  for EF8 SQL shapes.
- **R-09** — Credentials come from User Secrets. Samples and schema fixtures use unique
  names, with cleanup scoped to their own objects. The final live run and migration sample
  passed the fixture cleanup checks. The two namespace probe failures occurred before fixture
  object creation.
