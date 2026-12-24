# EF Core 10 Release Acceptance Checklist

Updated 2026-12-24. This checklist records tests, evidence and release gates.
See the [feature inventory](efcore-10-feature-matrix.md) for code scope and the [gap inventory](efcore-10-gap-matrix.md) for individual development states.
The historical implementation candidate is `e25988a`, using published OceanBaseConnector 0.4.0. Its
evidence below supersedes earlier checkpoints for this bounded release. Implementation status remains
in the feature/gap inventories; test counts are not feature-completion counts.

The initial release target was Windows x64 with the existing OceanBase 4.4.2.2 MySQL/Oracle ordinary-direct
profile, TLS Disabled. On 2026-11-20 the user explicitly excluded Linux publication, TLS and HA acceptance
because the required environments are unavailable. Record these as unverified deployment extensions, not
blocking gates for this bounded release and not successful acceptance. Do not generalize the direct profile
to proxy routing/failover, certificate verification or distributed ambient transactions.

## Maintenance 10.0.2 checkpoint

Prepared 2026-12-24 against published OceanBaseConnector 0.5.1. The package keeps the EF 10
dependency range and net10.0 asset. Connector 0.5.1 has no public API change or EF-scope feature
addition, so Provider runtime code is unchanged from 10.0.1. Runtime and design-time configuration
retain the Connector 0.5.0 CompatibilityMode contract; the package guide owns migration
instructions. Connector source is unchanged; the CI workflow now retains TRX results when Release
tests fail.

Verification was completed on 2026-12-24 on Windows x64 (SDK 10.0.403, runtime 10.0.14) against the
direct OceanBase 4.4.2.2 endpoint from the deployment manual with TLS Mode=Required, Pooling=false
and a 120-second command timeout. MySQL catalog tests used the tenant administrator; Oracle tests
used the APPUSER business schema. Credentials remained in User Secrets and were restored afterwards.

- Release solution: 7,021 passed, 16 existing Specification skips, 0 failed; resolved Connector 0.5.1
  and bounded-major crypto packages Pkcs/Xml 10.0.16 after audited restore.
- Package: `Sharp.OceanBase.EntityFrameworkCore` 10.0.2 passed `Verify-Package.ps1` (nuspec,
  net10.0 asset, EF range, Connector 0.5.1, source revision). Tag `v10.0.2` published NuGet package
  `10.0.2` from `9b012be24317f39a65bf33662cdd8f55e765ae0a`; downloaded package SHA-256
  `C60C2E06FECAEF40B1B962FF0261BFA781B7F09F4AA4F25D5E675F1265A40EF8`. Isolated PackageConsumer
  passed on EF 10.0.0 and 10.0.16; its defaults now pin Provider 10.0.2 and EF 10.0.16, and a
  tag-workflow-style restore/run passed. Verify-Tooling passed on EF 10.0.0 and 10.0.14.
- Samples: FeatureProbe passed 24/24 offline DDL, 24/24 live async and 24/24 live sync. The
  migration sample generated and applied initial/upgrade/rollback/reapply/cleanup in both modes.
- Live suite (one class per process to avoid the process-wide `ManyServiceProvidersCreatedWarning`
  from test-only provider variants): 975 cases. 64 MySQL string-query cases fail only the server
  precondition because `appdb` defaults to `utf8mb4_general_ci`, not `unicode_ci`/`*_bin`.
  Computed-column, ownership, aggregate and graph classes pass on retry; LiveRelationalQueryTests
  retains intermittent Oracle socket/timeout aborts (best complete run 79/80; failed types changed
  across retries). Those environment limits are not counted as passes.
- Cleanup: final catalog scan found 0 MySQL EFT tables and 0 Oracle EFT tables/sequences. Earlier
  test-owned leftovers were dropped by exact name; no namespace or prefix cleanup was performed.
- Boundaries: branch CI passed on Windows and Linux; tag verification and NuGet publication passed.
  Proxy, HA and VerifyFull trust-chain/mTLS remain unverified. Evidence is under `artifacts/connector-051/`.

## Acceptance states and completion criteria

- `Passed` applies only to the recorded revision, package identity, mode and environment; `Historical pass` does not establish acceptance of the current revision.
  `Partially passed`/`Pending acceptance`/`Blocked` leave the gate open; unexecuted tests, skips and fake readers must not be reported as live-database passes.
- For every declared runtime profile, check MySQL/Oracle, sync/async, positive/NULL/boundary/rejection/recovery cases; check SQL, parameters, readers,
  ownership, cancellation and error contracts separately. Missing test coverage updates only this checklist; it does not make an implemented feature unimplemented.
- The final release must align source, package, consumer and Connector artifact identities; independent code review must leave no unresolved Critical/Important issues.
  State remaining Minor issues, skips and scope exclusions explicitly.

## Release gates

| Gate | State | Current evidence / remaining conditions |
| --- | --- | --- |
| R-01 Dependency and source identity | Final revision verified and published | Published 10.0.2 package records commit `9b012be24317f39a65bf33662cdd8f55e765ae0a`, resolves Connector 0.5.1 and passes nuspec/asset checks |
| R-02 Local / TST-01 | Local candidate passed | Release suite passed 7,021 tests with 16 existing specification skips and 0 failures; this is not the complete upstream runtime specification suite |
| R-03 Live database / TST-02 | Partially passed; environment limits recorded | Both modes and TLS Required were exercised. Samples pass; 64 MySQL collation-bound cases and intermittent Oracle relational socket timeouts remain open environmental boundaries |
| R-04 PKG-01..04 | Published; hosted checks passed | Tag verification passed `Verify-Package.ps1` and the isolated PackageConsumer on EF 10.0.16; NuGet lists 10.0.2 and its nuspec has the expected range and Connector 0.5.1 dependency. Local EF 10.0.0 consumer also passed |
| R-05 Tooling / DEF-01/02/08 | Local candidate passed; NativeAOT boundary unchanged | Verify-Tooling passes on EF 10.0.0 and 10.0.14; live metadata/scaffolding checks pass. Historical NativeAOT remains limited to its recorded Windows profile |
| R-06 Platforms | Branch CI and publication passed | Branch run 51547346667 passed Ubuntu and Windows verification; tag run 51548852452 passed Windows verification, package checks and publish. Runtime deployment acceptance remains Windows x64 as recorded |
| R-07 Environment / REL-01 | Partially passed: direct TLS Required | Both modes were exercised on direct OceanBase 4.4.2.2 with TLS Mode=Required. VerifyFull trust-chain/mTLS, proxy, HA and distributed ambient transactions remain excluded |
| R-08 Review / REL-02 | Patch review recorded | Maintenance diff is limited to Connector/version metadata, consumer defaults, crypto ranges, CI failure diagnostics, README/license material and acceptance records; no Provider runtime changes. Existing historical review findings remain recorded |
| R-09 Sensitive information/cleanup | Local cleanup verified | Secrets were restored and final test-owned catalog counts are zero MySQL and Oracle EFT objects; no live writes followed. No global/prefix deletion or zero-object global result is claimed |
| R-10 Release operations | Published with user authorization | Annotated tag `v10.0.2` targets `9b012be`; branch and tag checks passed; GitHub Actions run 51548852452 pushed to NuGet.org and NuGet flat-container lists 10.0.2 |

## Historical initial stable release preparation

The Windows package checkpoint `9636bd8` passed the Release solution, package archive and
source revision checks, and isolated consumers on EF 10.0.0 and 10.0.14. The package-only
live probes passed MySQL and Oracle direct connections and four MySQL computed-column migration
cases with TLS disabled. NuGet.org had no package under the selected ID at the time of the check,
and the resolved package and consumer dependencies had no matches in the live NuGet advisory feed.
Evidence is under `artifacts/release-prep/ef10/` and `artifacts/release-prep/audit.log`.
Hosted verification of `ci-cd.yml` and activation of the release repository's NuGet Trusted
Publishing policy remain pending. See the [release policy](version-support-matrix.md#branches-cicd-and-publishing).

The stable 8.0.0, 9.0.0 and 10.0.0 packages are published on NuGet.org (2026-11-20). Publication does not
change any gate above: this checklist records acceptance at candidate revisions, and each version branch
records its own acceptance evidence.

## Acceptance requirements by feature

The 53 Required acceptance IDs below define contracts and map them to evidence gates; they are not a second status inventory.
Current revision results and their per-mode scope are recorded in the release gates and evidence below. Administrative extensions remain explicitly unaccepted; a scoped gate pass does not accept every wider condition.
Runtime/tooling evidence for DEF-01/02/03/06/07/08/09 is recorded under R-03/R-05. D-04/05/06/10 define deferred capabilities and their rejection contracts.

| ID | Acceptance condition | Current evidence gates |
| --- | --- | --- |
| CFG-01 | Both UseOceanBase overloads preserve options; invalid mode/null/invalid connection inputs fail clearly in both modes. | R-01/R-02/R-03 |
| CFG-02 | Database.IsOceanBase() and invariant identify this provider through EF's real service graph. | R-01/R-02/R-03 |
| CFG-03 | Model/service-provider and compiled-query caches separate compatibility/translation modes and design-time/runtime models; compatible options reuse services. | R-01/R-02/R-03 |
| CFG-04 | Required relational services resolve with EF10 lifetimes; normal DatabaseFacade APIs have no missing services. | R-01/R-02/R-03 |
| CON-01 | Create OceanBaseConnection through public OceanBaseConnector APIs and supply CompatibilityMode. | R-03/R-09 |
| CON-02 | Reject configured/detected mode conflicts before execution for supplied/created connections; cleanup remains safe after rejection. | R-03/R-09 |
| CON-03 | Caller-owned connections survive context disposal; provider-owned connections close/dispose in sync/async success/error paths. | R-03/R-09 |
| CON-04 | Sync/async open, execute, read, close and connection reuse honor mode and connector settings. | R-03/R-09 |
| CON-05 | Timeout/cancellation reach connector; pre-cancelled/in-flight query/save operations release resources. | R-03/R-09 |
| DIA-01 | Logging/interceptors report commands and failures; parameter values stay protected unless sensitive logging is explicitly enabled. | R-03/R-09 |
| DIA-02 | Update failures retain inner connector errors and entries. Direct/pre-send OperationCanceledException remains unwrapped; in-flight native unknown-outcome errors retain their explicit native flag and cancellation cause. | R-03/R-09 |
| MOD-01 | Relational conventions initialize tables, primary/composite/alternate keys, foreign keys and indexes. | R-02/R-03 |
| MOD-02 | Required/optional relationships, owned references/collections and shadow properties preserve model and CRUD behavior. | R-02/R-03 |
| MOD-03 | Generated/default/computed metadata, explicit names and schema settings produce supported SQL or validation errors. | R-02/R-03 |
| MAP-01 | Boolean and signed/unsigned integers bind/round-trip in documented ranges; predicates use valid Boolean SQL. | R-03; also see B dependencies |
| MAP-02 | Decimal precision/scale and float/double round-trip; default decimal storage preserves documented fractional precision. | R-03; also see B dependencies |
| MAP-03 | Unicode/non-Unicode, fixed/variable and bounded/unbounded text honor length and key/index constraints. | R-03; also see B dependencies |
| MAP-04 | Binary/Guid storage and byte order are explicit and round-trip through parameters, literals and generated values. | R-03; also see B dependencies |
| MAP-05 | DateTime/DateTimeOffset/DateOnly/TimeOnly/TimeSpan have documented precision, timezone and range semantics. | R-03; also see B dependencies |
| MAP-06 | Explicit store type, size, precision/scale, Unicode/fixed facets and null/DBNull parameter values are honored or rejected clearly. | R-03; also see B dependencies |
| MAP-07 | EF value converters, including ordinary enum-to-integer/string conversions, work in query/update paths. | R-03; also see B dependencies |
| SQL-01 | Escape identifiers, schema qualification and embedded delimiters; Oracle table aliases omit AS and table-free SELECT uses DUAL. | R-03; also see B dependencies |
| SQL-02 | Parameter names/placeholders follow each dialect. | R-03; also see B dependencies |
| QRY-01 | SELECT/projection, arithmetic/comparison/Boolean predicates and null semantics bind values and materialize nullable/non-null results. | R-02/R-03 |
| QRY-02 | OrderBy/ThenBy, Distinct, Skip/Take and offset-only queries return correct results, including deterministic paging/empty pages. | R-02/R-03 |
| QRY-03 | Inner/left joins, correlated subqueries, Any/All, scalar/collection Contains and Queryable Union/Concat/Intersect/Except have verified results or explicit exclusions. | R-02/R-03 |
| QRY-04 | GroupBy aggregates, Count/LongCount, Sum/Average/Min/Max handle empty and nullable inputs correctly. | R-02/R-03 |
| QRY-05 | First/Single/default variants enforce cardinality; entity/scalar async materialization matches sync. | R-02/R-03 |
| QRY-06 | Verify the supported string overloads against the feature inventory. | R-02/R-03 and string feature checks below |
| QRY-07 | Date/time members, numeric functions, conditional/coalesce expressions have a supported-overload matrix. | R-02/R-03 |
| QRY-08 | Include/ThenInclude for reference/collection navigations, tracking/no-tracking and identity resolution preserve related entities. | R-02/R-03 |
| QRY-09 | Global query filters compose with parameterized predicates and can be disabled using supported EF APIs. | R-02/R-03 |
| QRY-10 | FromSqlRaw/FromSqlInterpolated and ExecuteSqlRaw/ExecuteSqlInterpolated bind values; hostile parameter values cannot change SQL shape. | R-02/R-03 |
| QRY-11 | Unsupported predicates fail with actionable translation errors; preserve EF's allowed top-level client projection evaluation. | R-02/R-03 |
| UPD-01 | Sync/async INSERT binds values, supports explicit keys/default-only inserts and propagates generated keys. | R-03 |
| UPD-02 | Generated/default/computed readback uses same connection; MySQL LAST_INSERT_ID/Oracle RETURNING handle null/converted outputs. | R-03 |
| UPD-03 | UPDATE/DELETE bind original keys/tokens, including composite keys and nullable concurrency tokens. | R-03 |
| UPD-04 | Stale update/delete throws DbUpdateConcurrencyException with entries unless explicitly suppressed through EF interception; unchanged matched rows succeed in MySQL. | R-03 |
| UPD-05 | Multi-entity saves respect dependency order and propagate parent/child keys; unsupported readback shapes reject before DML. | R-03 |
| TXN-01 | Begin/commit/rollback and existing transaction enlistment work sync/async; incompatible connections/transactions reject. | R-03 |
| TXN-02 | SaveChanges is atomic across commands/readback; later failure rolls back earlier writes; cancellation leaves no unintended partial commit. | R-03 |
| TXN-03 | Savepoints and SaveChanges inside an existing transaction preserve caller transaction after recoverable failure. | R-03 |
| SCH-01 | DatabaseFacade services resolve; existence checks distinguish absence from authentication, permission and network failures. | R-03/R-05 |
| SCH-02 | EnsureCreated/GenerateCreateScript implement schema profile and key generation. For G-31, confirm the owned MySQL database's initial, changed and restored catalog defaults, inheritance by newly created columns, unchanged existing columns and populated EnsureCreated behavior. Apply forward and reverse migration scripts and check permissions and cleanup. Verify Oracle's explicit rejection offline. | R-03/R-05 |
| SCH-03 | EnsureDeleted has an explicit ownership/deletion boundary, preserves tenant objects outside that boundary and fails clearly outside supported profile. | R-03/R-05 |
| PKG-01 | Build net10.0 assets against OceanBaseConnector 0.4.0 with warnings as errors. | R-01/R-04 |
| PKG-02 | Packed nuspec uses Sharp.OceanBase.EntityFrameworkCore and EF ranges [10.0.0,11.0.0). | R-01/R-04 |
| PKG-03 | Isolated packed consumer restores/executes provider API without project/local connector references. | R-01/R-04 |
| PKG-04 | Minimum EF10 and selected later EF10 patch restore, build and test without pinning the EF patch in the provider package. Check an EF11 restore against the upper bound. | R-01/R-04 |
| TST-01 | Selected EF relational specification classes pass; exclusions map to checklist IDs and limitations. | R-02/R-03 |
| TST-02 | Live core query/write/transaction/schema/scalar suites pass in at least one declared supported environment per mode. | R-02/R-03 |
| REL-01 | Support notes record server/connector/runtime/EF versions, tenant mode, ordinary direct endpoint, transport/options without credentials; extended deployments follow Connector support boundaries. | R-07/R-08/R-10 |
| REL-02 | Tested efcore/10.0 development checkpoint is reviewed; packaging/release checks run on release revision. | R-07/R-08/R-10 |

## Historical initial candidate evidence

All paths below are ignored local evidence under `artifacts/release-e25988a/`; they are not published
release artifacts. Source history and older acceptance evidence remain available through Git and their
original ignored artifact directories. Do not combine old test totals with these results.

| Layer | Result | Evidence and boundary |
| --- | --- | --- |
| Source and Connector | Provider implementation `e25988ac4b7decd3b0147aa489714b5355214f8d`; public Connector 0.4.0 only | Connector nuspec revision `45c73b6b14eb528355fdbf6aa60009a4314ca3a0`, nupkg SHA-256 `95ae0ec33cd4908cb92189c1a2e7a19c5f76552bf596e791d8195e6b92e7fdae`, net10 DLL SHA-256 `ac9d35b3de1e85b96822fb2c633c3043558cb07f50e7933d2634bdb5bc40391b`. No driver source changes. |
| Windows local solution | EF 10.0.0 and 10.0.14 each passed 7,016 tests: Unit 2,908, Functional 2,568, Specification 1,538, Consumer 2; 16 existing specification skips each | `solution-10.0.0.log`, `solution-10.0.14.log` and `solution-results-*/`. Skips reject unsupported length/precision facets and primitive collection declarations; see `AdditionalModelBuilderTests.cs`. SDK 10.0.403, runtime 10.0.14. Warnings are errors. Restores used cached packages with process-local NuGet audit disabled because the service index was unavailable; this is not a current online vulnerability audit. |
| Package identity | Candidate `.1` passed archive/revision checks and independent offline consumers on both EF patches | `feed/OceanBase.EntityFrameworkCore.10.0.0-validation.releasee25988a.1.nupkg`, SHA-256 `8566682392d8b88baf205f99287f07ca1da27682f1a3a2a0e84e235fb4743204`; `package-verification.log`, `consumer-*.log`. Runtime DLL SHA-256 `71fa7805f431fd5982f2d97d4598eb72d76b114055b9a28334eafdc001709f71`. |
| README repacks and validation artifact | Validation `.3` updates support notes; all `lib/` entries remain byte-identical to tested `.1`/`.2`, including implementation `e25988a` | `feed/OceanBase.EntityFrameworkCore.10.0.0-validation.releasee25988a.3.nupkg`, SHA-256 `dbaa855ea9d2e4c0bc6d8742bf116de99b51ab371ae0b40f85b2c7e6dd6a62d7`; `final-readme-repack-identities.log`, `final-package-verification.log`, `final-consumer-*.log`. Its README matches the `4fab40c` checkpoint; subsequent documentation clarifications need inclusion in the final stable package. Full baseline/tooling/AOT consumed `.1`; the 26-case-per-patch native addition/smoke consumed intermediate `.2`. Validation `.3` has archive and isolated consumer checks plus exact runtime-payload identity; no third full native run or stable-package acceptance is claimed. |
| EF major bound | Strict restore rejected synthetic EF/Relational 11.0.0 metadata with NU1608 for both `[10.0.0,11.0.0)` dependencies | `upper-bound/restore.log`. This tests NuGet dependency constraints, not an actual EF11 runtime. |
| Native core regression | Both EF patches passed all 921 baseline cases, with zero failures or skips in the completed serial results | Baseline discovery contains 908 native and 13 offline checks across 34 classes. With the 18 added native cases below, each patch covers 939 distinct cases (926 native, 13 offline); eight repeated package smoke cases do not increase that total. `results-10.0.0/`, `results-10.0.14/`, `native-run-*.log`, `native-continued-*.log`. Initial parallel runs each passed 55/56 Graph cases and encountered simultaneous remote resets during schema creation. Originals remain in `initial-interruption-*/`; isolated Include passed 8/8 in `diagnostics/graph-diagnostic.trx`. Serial continuation adds no automatic retries. No server/driver defect is inferred from the resets alone. |
| Added ordinary native contracts | Each patch passed 16 bulk-DML/TPT/splitting/seeding cases, two blocked-save cancellation/recovery cases and eight repeated connection/computed/read-only smoke cases; zero failures/skips | `repack-results-*/`, `repack-native-run-*.log`. Four shared-token removal cases initially failed per patch before SQL generation; `initial-shared-token-model-*/` preserves them. A no-network EF command-preparation probe in `diagnostics/shared-token/` identifies upstream shared-column propagation: explicitly update both application-managed token values before deleting the optional dependent. Corrected tests assert fresh retained-owner version, absent dependents and physical row counts. No Provider/Connector implementation change was needed. |
| Computed columns and test portability | Two model-diff regressions first failed and then passed for string/binary synthetic defaults; 13/13 migration unit cases and 4/4 native cases passed | The final native cases cover numeric/string/binary unchanged virtual computed columns, data preservation, required/comment changes, rejection with existing NULLs, reverse DDL and recomputation after writes. EF 10.0.14's equivalent parameter mapping reuse is checked by mapping facets and binding semantics, rather than reference identity. Connection probes now read the configured scope without embedding a tenant name; two cases passed on each patch in `probe-results-*/`. |
| Offline tooling and generated models | Both patches passed catalog generation, compiled C#/metadata/DDL, eight model/proxy combinations each, migration add/list/remove/pending and forward/reverse/idempotent SQL, Windows bundle build/help | `tooling/`; all 12 consumers are package-only and match the candidate DLL/Connector identity in `tooling/package-identities.txt`. Native migration applications passed 12/12, lock mode/patch checks 4/4 and selected official runtime cases 624/624 with zero skips. `tooling/native-results.txt`, `official-results.txt` and scoped TRX/phase logs retain the evidence. An ignored duplicate client-delimiter adapter initially failed before client execution; only that affected phase was rerun after fixing the harness. Separate SQL*Plus 21.23 control failed ORA-12569 before script execution and remains unaccepted; MySQL CLI 8.4.13 applied Oracle scripts on both patches. |
| Actual NativeAOT | EF 10.0.14 Windows x64 EXEs passed in both modes: 12 numeric/temporal sync/async query executions with NULL/rebound parameters and 12 built-in mapping JSON roundtrips | `aot/identities.log`, `aot/aot-*/`; dynamic code is disabled and runtime query/model compilation guards remain enabled. Raw publish logs retain 21 warning lines per mode: CS8669 x4, CS9270 x6, IL2026 x2, IL3050 x2, IL2104 x4, IL3053 x3. No new suppressions. C04 offline re-generation and native replay passed eight model/proxy combinations plus four generated-query paths per patch (16 and eight total), with owned-object catalog cleanup confirmed. `aot/c04-*/15-live-compiled-proxies.log`. CLI 10.0.15 with resolved EF Design/runtime packages asserted at requested patches. |
| MySQL sequence metadata integration (D-06) | Ordinary-tenant direct probes confirm a stable declaration start in `DBA_OB_SEQUENCE_OBJECTS.START_WITH`; the public Connector sequence catalog omits it | `artifacts/release-331ff0c/connector/catalog-probe.log` and `owned-sequence.log`. START_WITH stayed 41 while LAST_NUMBER advanced to 56; NEXTVAL was 41/44/47/50 and catalog reads consumed no value. Same-name cross-database identity mapping is not established: the observed `DBA_OB_DATABASES` projection lacks DATABASE_ID. The Connector already executes this catalog SQL; this is an omitted GetSchema field/convenience contract, not missing sequence or SQL-execution support. Compared Connector/J 2.4.14/2.4.19 public APIs also exposed no dedicated declaration-start method; standard Java catalog SQL execution was not tested. Static comparison evidence is in `connector-java/`. The gap inventory records the optional API/catalog-extension proposal and closure tests. No name-only Provider workaround or driver change was made. |
## Explicit coverage boundaries and final review

| Item | Remaining evidence or explicit boundary |
| --- | --- |
| Ordinary candidate replays | Complete for the declared scope: baseline, added native contracts, package smoke, official runtime, C04, migration application and locking. Preserve the initial transport, ignored-harness and shared-token test-model failures separately from successful reruns |
| Administrative extensions | SCH-02 owned-database default collation (G-31) and namespace creation, and SCH-03 namespace deletion remain unaccepted administrative extensions. Owned-table and existing-namespace seeding tests do not pass these entire Required rows. No privileged namespace changes were made. Wider inheritance/splitting/bulk shapes retain their documented scope boundaries |
| C-01 extensions | Actual NativeAOT is accepted only for the recorded Windows x64 EF 10.0.14 generated numeric/temporal queries and built-in converted mapping profile. Publish warnings remain visible. Arbitrary converters, raw FromSqlRaw precompilation, broader query shapes, other platforms and performance are outside that profile |
| D-06 metadata integration | OceanBase and Connector ordinary commands support declared-start catalog reads. The existing public sequence catalog omits this field. Exact cross-database identity must be solved before the deferred EF reverse-engineering integration; this is not a database sequence or transport defect |
| Other deployments/performance | Linux, TLS and HA are explicitly excluded for this release. SQL*Plus endpoint transport, named zones/DST, other server versions, Proxy/OB20, wider declaration/converter/collation combinations, optimizer/isolation/performance and additional upstream runtime families need their own acceptance when support is claimed |
| Cleanup/review | Candidate-owned cleanup/absence checks and independent review passed. `catalog-closure.log` and `catalog-created-evidence.log` explicitly retain the nonzero global result: ten tables/four sequences. All ten tables and the Oracle sequence predate candidate implementation `e25988a`; three MySQL sequence dates are unavailable, and only one has a positive older generated-model reference. Unidentified ownership is not inferred from the prefix. No global deletion was performed. Final review leaves no unresolved Critical/Important finding |
| Sensitive information | At the acceptance checkpoint, configured connection-detail scans covered tracked text and 488 completed log/TRX/SQL files, with no matches or locked files. Later documentation changes require their own text/link/sensitive-content checks; they do not establish new database acceptance |

These are acceptance boundaries, not confirmed production defects. Assign layer responsibility only
after a real failure and comparison through the public Connector API. Deferred/unsupported functionality
remains in the feature/gap inventories and is not expanded merely to raise a passing-test count.

## Safe reproduction and recording

- Connection configuration loads only from User Secrets for `OceanBase.EntityFrameworkCore.LiveTests`, using
  `ConnectionStrings:OceanBaseMySql` and `ConnectionStrings:OceanBaseOracle`; management connections have separate public key names, and no values enter the repository.
- The ordinary profile uses server 4.4.2.2 in both modes, TLS Disabled, Pooling/OB20/compression disabled, and UseAffectedRows=false;
  record query connection/command timeouts from configuration. Oracle generated-value writes explicitly enable `UseOraclePrepareExecute` on the test connection.
- The user authorized test processes against servers without TLS to set `OCEANBASE_LIVE_DISABLE_TLS=1`; do not change User Secrets or Provider defaults.
- Read-only queries create no tables. Schema tests require both live/schema opt-ins and create unique `EFT_` tables within the currently authorized database/schema;
  clean up only objects whose CREATE was observed to succeed, in reverse dependency order, then independently check leftovers read-only. Do not touch business objects or create/delete namespaces without authorization.
- Record only safe error stages/types/server codes; do not output configuration values, credentials, arbitrary native inner messages or sensitive SQL parameters.
- Use isolated source/output/restore directories for the minimum and later EF patches, and record the actual assets and DLLs; never mix two different cached artifacts.

Ordinary local regression (excluding the live project):

```powershell
dotnet test OceanBase.EntityFrameworkCore.slnx -c Release --logger 'trx;LogFilePrefix=release' --results-directory artifacts/release/local
```

For read-only profiles, check local shape first, then explicitly run native cases (enable schema opt-in only when DDL is needed):

```powershell
dotnet test tests/OceanBase.EntityFrameworkCore.LiveTests -c Release --filter FullyQualifiedName~ReadOnlyQueryProfileTests
$env:OCEANBASE_RUN_LIVE_TESTS='1'
$env:OCEANBASE_LIVE_DISABLE_TLS='1'
dotnet test tests/OceanBase.EntityFrameworkCore.LiveTests -c Release --filter FullyQualifiedName~LiveReadOnlyQueryTests
$env:OCEANBASE_RUN_LIVE_SCHEMA_TESTS='1'
dotnet test tests/OceanBase.EntityFrameworkCore.LiveTests -c Release --logger 'trx;LogFilePrefix=release-live' --results-directory artifacts/release/live
```

Package-content gates use the existing [Verify-Package.ps1](../../tests/OceanBase.EntityFrameworkCore.PackageConsumer/Verify-Package.ps1),
package consumers use [PackageConsumer](../../tests/OceanBase.EntityFrameworkCore.PackageConsumer/), and tooling uses
[ToolingConsumer](../../tests/OceanBase.EntityFrameworkCore.ToolingConsumer/). Explicitly select the package version awaiting acceptance,
the EF version and isolated restore/cache directories at run time; existing bin/obj directories or the global cache cannot prove that the new package was used.
Pass `-ExpectedSourceRevision` with the full commit SHA to check the assembly revision inside the archive. CI supplies the checked-out commit.

Run the temporal feature regressions serially with focused filters and aligned restore assets; the native
command uses the live/schema opt-ins above and creates only fixture-owned tables:

```powershell
dotnet test tests/OceanBase.EntityFrameworkCore.UnitTests -c Release --no-restore --filter FullyQualifiedName~DateTimeNumericAddQueryTests
dotnet test tests/OceanBase.EntityFrameworkCore.FunctionalTests -c Release --no-restore --filter FullyQualifiedName~DateTimeCalendarAddFunctionalTests
dotnet test tests/OceanBase.EntityFrameworkCore.LiveTests -c Release --no-restore --filter 'FullyQualifiedName~DateTime_numeric|FullyQualifiedName~DateTime_date_differences'
```

For each result, update only the corresponding gate/evidence row, retaining the revision, environment, pass/fail/skip counts, open items and artifact entry points.
Do not create another test report, plan or progress document for a small feature.
