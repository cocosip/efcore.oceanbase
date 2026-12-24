# EF Core 8 Release Checklist

Record implementation in the [feature matrix](efcore-8-feature-matrix.md)
and development work in the [gap matrix](efcore-8-gap-matrix.md). The EF10 release checklist owns
the common acceptance scenarios and historical evidence. Run branch-specific checks before claiming
EF8 acceptance. [Baseline acceptance scenarios](efcore-10-release-checklist.md#acceptance-requirements-by-feature)

## Maintenance 8.0.2 checkpoint

Prepared 2026-12-24 against published OceanBaseConnector 0.5.1. The package keeps the EF 8
dependency range, `Microsoft.Extensions.Caching.Memory` 8.0.1 minimum and net8.0 asset. Connector
0.5.1 has no public API change or EF-scope feature addition, so Provider runtime code is unchanged
from 8.0.1. Runtime and design-time configuration retain the Connector 0.5.0 CompatibilityMode
contract; the package guide owns migration instructions. Connector source is unchanged; the CI
workflow now retains TRX results when Release tests fail.

Verification was completed on 2026-12-24 on Windows x64 (SDK 10.0.403, runtime 8.0.33) against the
direct OceanBase 4.4.2.2 endpoint from the deployment manual with TLS Mode=Required, Pooling=false
and a 120-second command timeout. MySQL catalog tests used the tenant administrator; Oracle tests
used the APPUSER business schema. Credentials remained in User Secrets and were restored afterwards.

- Release solution: 5,818 passed, 0 skipped, 0 failed; resolved Connector 0.5.1 and bounded-major
  crypto packages Pkcs 8.0.2/Xml 8.0.5 after audited restore.
- Package: `Sharp.OceanBase.EntityFrameworkCore` 8.0.2 passed `Verify-Package.ps1` (including the
  `Microsoft.Extensions.Caching.Memory` 8.0.1 dependency). Tag `v8.0.2` published NuGet package
  `8.0.2` from `5f85966767c2b2192efacecf89413d2e26b18bae`; downloaded package SHA-256
  `3C3317BA4F5636C54F70DA6F4C6382D584B89E62CB999BFF5FFCF1593A9B0291`. Isolated PackageConsumer
  passed on EF 8.0.34; EF 8.0.0 fails in the current runtime expression interpreter, reproduced
  with published 8.0.1 plus Connector 0.5.0 and recorded as a baseline limitation, not a pass.
  The consumer defaults now pin Provider 8.0.2 and EF 8.0.34, and a tag-workflow-style
  restore/run passed; floor 8.0.0 remains an explicit override. Verify-Tooling passed on EF 8.0.34.
- Samples: FeatureProbe passed 24/24 offline DDL, 24/24 live async and 24/24 live sync. Migration
  generation and live initial/upgrade/rollback/reapply/cleanup passed in both modes.
- Test isolation: the EF8 cache-key test uses a test-owned MemoryCache like EF9/EF10 so parallel
  test model eviction cannot make its model identity assertion nondeterministic.
- Live suite (one class per process to avoid the process-wide `ManyServiceProvidersCreatedWarning`):
  967 cases. 64 MySQL string-query cases fail only the server `utf8mb4_general_ci` precondition.
  Aggregate, raw-query and temporal classes pass on retry; graph query retains intermittent
  socket/timeout aborts (best complete run 55/56; failed stages/types varied across retries).
  Those environment limits are not counted as passes.
- Cleanup: final catalog scan found 0 MySQL EFT tables and 0 Oracle EFT tables/sequences. Earlier
  test-owned leftovers were dropped by exact name only.
- Boundaries: branch CI passed on Windows and Linux; tag verification and NuGet publication passed.
  Proxy, HA and VerifyFull trust-chain/mTLS remain unverified. Evidence is under `artifacts/connector-051/`.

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
| R-01 Dependency and source identity | Final revision verified and published | Published 8.0.2 package records commit `5f85966767c2b2192efacecf89413d2e26b18bae`, resolves Connector 0.5.1 and passes nuspec/asset checks. |
| R-02 Local and relational specifications | Local candidate passed | Release suite passed 5,818 tests with 0 failures or skips; resolved Connector 0.5.1. |
| R-03 Live database | Partially passed; environment limits recorded | Both modes and TLS Required were exercised; all samples pass. 64 MySQL collation-bound cases and intermittent Oracle/MySQL socket timeouts remain environmental boundaries. |
| R-04 Package compatibility | Published; EF 8.0.34 passed, floor baseline limitation | Tag verification passed `Verify-Package.ps1` and isolated 8.0.34 consumer; NuGet lists 8.0.2 with the expected range, Connector 0.5.1 and caching-memory dependency. EF 8.0.0 fails identically on published 8.0.1/Connector 0.5.0 in this runtime; retain as open floor evidence. |
| R-05 Migrations, scaffolding and code generation | Local candidate passed for 8.0.34 tooling | Verify-Tooling and both-mode migration samples pass. Historical broader tooling evidence below remains distinct. |
| R-06 Platform and CI | Branch CI and tag verification passed | Branch run 51548176048 passed Ubuntu and Windows verification; tag run 51548852568 passed Windows verification, package checks, isolated consumer and publish. |
| R-07 Deployment and compatibility modes | Partially passed: direct TLS Required | Direct OceanBase 4.4.2.2 MySQL/Oracle profiles were exercised with TLS Mode=Required. VerifyFull trust-chain/mTLS, proxy and HA remain excluded. |
| R-08 Review | Patch review recorded | Maintenance diff is limited to Connector/version metadata, consumer defaults, crypto ranges, CI failure diagnostics, cache-test isolation, README/license material and acceptance records; no Provider runtime changes. Existing EF8 compatibility evidence remains recorded below. |
| R-09 Sensitive data and database cleanup | Local cleanup verified | Credentials remained in User Secrets and were restored. Final test-owned catalog counts are zero MySQL and Oracle EFT objects; no live writes followed. |
| R-10 Publication | Published with user authorization | Annotated tag `v8.0.2` targets `5f85966`; branch and tag checks passed; GitHub Actions run 51548852568 pushed to NuGet.org and NuGet flat-container lists 8.0.2. |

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
