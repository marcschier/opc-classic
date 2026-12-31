# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.0-alpha] - 2026-12-30

This release folds in the unreleased 0.4.3-alpha.2 changes; 0.4.3-alpha.2 was never tagged or published.

### Added

- The runtime libraries, `Opc.Classic.Mcp.Capture`, the samples, and the benchmarks now target `net11.0` in addition to `net10.0`. NuGet packages ship `lib/net10.0` and `lib/net11.0` assemblies. CI builds, packs, and NativeAOT-publishes the `net11.0` target. The test projects target both `net10.0` and `net11.0`, so the unit tests run on both runtimes.
- The `Opc.Classic.Generators` and `Opc.Classic.MigrationAnalyzer` Roslyn components remain `netstandard2.0` for compiler-host compatibility. The `Opc.Classic.Mcp` tool remains a `net10.0` self-contained, RID-specific tool because its packages have no TFM-specific layout.

### Changed

- Builds now use the .NET 11 SDK (11.0.101). The .NET 10 runtime is still required to run `net10.0` applications and tests.
- Updated Microsoft.Extensions packages, System.IO.Hashing, System.Threading.Channels, System.Security.Cryptography.Pkcs, ModelContextProtocol 2.5.0, Serilog, build analyzers, SourceLink, Microsoft.CodeAnalysis.Analyzers, and test dependencies to current compatible releases. Microsoft.CodeAnalysis.CSharp stays at 5.9.0 so the source generator loads in the .NET 10 SDK compiler.
- Updated the .NET SDK from 10.0.403 to 10.0.405 and System.Text.Json and System.IO.Pipelines from 11.0.0 to 11.0.1 (from the unreleased 0.4.3-alpha.2).
- Container images still run on the .NET 10 runtime base images. Their build stages use the .NET 11 SDK and publish the `net10.0` target.
- The release workflow verifies that every package contains its expected `net10.0` and `net11.0`, analyzer, or tool assets, and updates the cosign installer to 4.1.4.

### Fixed

- The standalone `System.Text.Json` 11.0.1 package includes the fixes for [GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg) and [GHSA-mr7c-36pq-2g89](https://github.com/advisories/GHSA-mr7c-36pq-2g89). Deployments that use `System.Text.Json` from the .NET 10 shared framework must update the deployed runtime to 10.0.16 or later.
- The `windows-conformance` CI job now fails when Visual Studio, MSBuild, a native sample project, or the native sample build is missing or fails. It no longer reports success after those errors. The native sample build now finds the OPC headers and IDL in `interop\inc`. The job registers the DA, AE and HDA sample servers and fails if registration fails, with a 5-minute limit on that step.
- An OPC AE client's `IConnectionPoint::Unadvise` no longer fails with RPC fault `0x1C000009` (`UNSPECIFIED_REJECTION`) when the server is delivering an event to that client's sink at the same moment. Unadvise disposes the outbound callback channel. `TcpClientTransport` created its pipe reader and writer without `leaveOpen`, so completing the reader disposed the `NetworkStream`, and completing the writer afterwards wrote the event's unflushed bytes into the disposed stream. The resulting `ObjectDisposedException` turned the Unadvise call into a fault. The transport now owns the stream, completes the writer before the reader, and then disposes the stream. Seen in CI in job 163449173238 (`ManagedDcomFullStackE2ETests`).
- Parser fuzz tests no longer fail on GitHub-hosted runners because of isolated wall-clock stalls. `OpcBinaryDictionaryParser_Parse_TypeRefCycle_BoundedOrRejected` took 1878 ms in job 163332196096 (Windows Debug, `net10.0`) and 1319 ms in job 163814162117 (Windows Release, `net10.0`). In the same Release job, `OpcBinaryDictionaryParser_Parse_RandomBytes_DoesNotCrash` took 1756 ms. `OrpcExtentArrayCodec_Read_MutatedValid_DoesNotCrash` took 1316 ms in job 163814182269 (macOS arm64 Debug, `net11.0`). The inputs were 64 to about 300 bytes. Locally, each parse of the same suites took at most 32 ms, including the first parse in a process, under 16 concurrent processes, and with coverlet coverage collection. When the `CI` environment variable is `true`, `FuzzHarness` now multiplies each per-parse wall-clock limit by 5, so the default 1000 ms limit becomes 5000 ms. `OPCCLASSIC_FUZZ_TIMEOUT_SCALE` overrides the multiplier. The limit still fails the test when exceeded. No assertions, seeds, iteration counts or other tests changed.
- Stopping a DA server host no longer throws `ObjectDisposedException` after a client cancels an in-flight call. The server-side TCP transport (`TcpServerTransport`) created its pipe reader and writer without `leaveOpen`, so completing the reader disposed the `NetworkStream`. Completing the writer afterwards then tried to write the buffered response to the disposed stream. The transport now owns the stream, completes the writer before the reader, and then disposes the stream. The `Da_loopback_client_side_cancellation_of_in_flight_call_does_not_hang_host_stop` test failed every time it ran alone and intermittently in full-suite CI (jobs 163332195665 and 163419579684).
- DX connection status snapshots no longer show a transfer cycle that is only partly complete. Before this fix, a snapshot could show the new read count while the state was still `Starting`. It could also show a cycle's result before the engine had scheduled the next update-rate or retry wait, so a manual clock advanced at that moment never released the wait. Each cycle's counts, values, state and diagnostics now appear together once the next wait is scheduled. The queue depth still updates live. This race made `SimDxReferenceIntegrationTests` fail intermittently with "Expected to be equal to Running" or "Timed out waiting for DX connection 'ReactorTemperatureToBucket'" (runs 52545555239, 52713340294, 52713347097 and 52787747415).

### Known issues

- Native out-of-process DCOM conformance is not verified for this release.
  - No self-hosted `opc-classic-dcom` runner is registered for the Docker test fleet.
  - `OpcCoreComponents.exe` is not in the repository, so CI does not install the OPC Foundation Core Components.
  - The `windows-conformance` CI job proves three things: the native DA, AE and HDA sample servers build; DA and HDA register with exit code 0; and AE registration is verified through its CLSID `LocalServer32` key (see the AE type-library issue below).
  - The `NativeConformance` tests for DA, AE and HDA (12 per target framework) are scaffolding. They check interface metadata and the registration probe, but make no calls to the native servers. DA's `ConnectAsync` hook is never set, and the AE and HDA tests have no call path. Wiring real native COM calls into these tests is follow-up work.
- The vendored OPC AE sample server (`interop/samples/SampleServer/Ae/OpcAeServer.cpp:255-258`) calls ATL `RegisterServer(TRUE)` but embeds no type library, so `OpcAeServer.exe /RegServer` exits with `0x80029C4A` (`TYPE_E_CANTLOADLIBRARY`). The `windows-conformance` job logs that exit code as a warning. It then checks that the server's CLSID `LocalServer32` key points at the built `OpcAeServer.exe`, and fails if it doesn't. The vendored source is unchanged.
- `DaLifecycleTransportTests.Da_group_lifecycle_round_trips_live_values_over_real_tcp_listener` (`Opc.Classic.Mcp.Integration.Tests`) can fail rarely: the assertion that every item has a live value (`tests/Opc.Classic.Mcp.Integration.Tests/DaLifecycleTransportTests.cs:87`) was false in 1 of 240 local full-suite runs. It has not been seen in CI. The cause is not investigated and it is not fixed in this release.

## [0.4.3-alpha.1] - 2026-11-16

### Changed

- Updated Microsoft.Extensions and standalone System.* packages, ModelContextProtocol, Polly, build analyzers, SourceLink, and test dependencies to current compatible releases while retaining the .NET 10 target frameworks.
- Updated the cosign installer used by the release workflow.

## [0.4.3-alpha] - 2026-10-26

### Changed

- Updated the .NET SDK, BCL packages, analyzers, and TUnit to current compatible releases while retaining the .NET 10 targets and `alpha` release channel.

### Fixed

- Pinned the patched `System.Security.Cryptography.Pkcs` 10.0.14 transitive dependency to resolve current NU1902/NU1903 restore failures without weakening vulnerability auditing.

## [0.4.2-alpha] - 2026-10-12

### Changed

- Updated .NET 10 runtime packages and SDK, build analyzers, versioning, and test dependencies to their current stable releases while retaining the .NET 10 target frameworks and `alpha` release channel.
- Mechanically migrated existing tests to TUnit 1.74 APIs and the Kerberos.NET channel-binding property rename without changing test data, assertions, snapshots, or discovery.
- Migrated .NET 10 test commands and coverage collection to native Microsoft.Testing.Platform with `coverlet.MTP`, retaining category selection, coverage exclusions, and gate thresholds.
- Updated workflow actions, actionlint, ReportGenerator, cosign, Python tooling, and the dated Windows .NET Framework SDK container images.

### Fixed

- Preserved Kerberos channel-binding checksum generation and validation with Kerberos.NET 4.6.168's `ChannelBindingHash` API.
- Preserved caught exceptions as inner exceptions in DCOM conversion, activation, and RPC error paths without changing their outer exception types, messages, or HRESULTs.
- Kept verified snapshot checkouts in their original LF Git format for compatibility with Verify 33; snapshot contents are unchanged.
- Listener shutdown removes each drained connection from tracking before returning, avoiding a race with independently scheduled cleanup continuations.

## [0.4.1-alpha] - 2026-08-28

### Changed

- Updated runtime, build, analyzer, test, and tooling dependencies to their latest compatible releases.

## [0.4.0-alpha] - 2026-07-16

### Added

- All-scope DA group enumeration for managed DCOM and Windows CCWs, using immutable snapshots plus `IEnumString`/`IEnumUnknown` `Next`, `Skip`, `Reset`, and `Clone` semantics.
- Mechanism-neutral managed-listener authentication with direct Kerberos and Kerberos-first SPNEGO acceptors, explicit NTLM fallback policy, `mechListMIC`, channel-binding enforcement, principal mapping, and rotatable password/keytab credentials.
- Target-aware capture discovery and activation, atomic filter transitions, bounded replay cursors, advisory MCP notifications, pcap/pcapng file decode/replay, sequence-aware TCP reassembly, and opt-in NTLM auth-trailer unwrap.
- Bounded CPX conversion/filter semantics with standalone DA-backed CPX server and client samples.
- Bounded DX reference runtime with atomic JSON persistence and deterministic SimulationServer DA-to-DA scenarios.
- Security-validated external-vendor descriptor catalogs and normalized probe reporting without bundled vendor software or proprietary captures.

### Changed

- Production source generation covers 253 audited method shapes with a zero-entry fallback manifest and no hand-written production wire sides.

### Fixed

- RPC packet privacy keeps request, response, fault, and object-routing fixed headers clear while signing the complete PDU through the security trailer.
- Capture sessions wait for contiguous TCP streams through mutual FIN, preserve bounded generation-aware tombstones, finalize automatically at packet/byte/duration limits, and clear session-owned authentication material.
- Managed DA connection enumerators reuse stable group IPID/OXID/OID identities and public-reference lifetimes.
- DX transfer startup yields cooperatively without blocking synchronous endpoints, while CPX `TypeField` retains its released constructor and deconstruction ABI.
- Gated vendor profiles contain only executable probes, semantic tool failures fail workflows, and default reports omit item IDs and free-form failure details.
- `Opc.Classic.Mcp.Capture` now follows the repository release version instead of packing as an unrelated stable `1.0.0`.

## [0.3.0-alpha] - 2026-07-14

### Added

- Real DCE/RPC capture decoding and fragment-aware ORPC replay with bidirectional presentation-context/call correlation, malformed-frame diagnostics, cancellation, and NTLM integrity/privacy trailer unwrapping.
- Expanded NativeAOT canary coverage across every shipped runtime and SDK meta-assembly.
- Optional self-hosted Windows workflows for real out-of-process DCOM conformance, native TestServer/OpcEnum validation, and Windows-container publication.
- Package, documentation-consistency, activation retry, OXID fallback, DUALSTRINGARRAY, capture, and metadata regression tests.

### Changed

- `IRemoteSCMActivator::RemoteCreateInstance` preserves the authoritative outer HRESULT and uses typed availability, RPC, presentation-context, and malformed-response exceptions so legacy fallback occurs only when the modern SCM interface is unavailable.
- Capture sessions own, redact, and zero NTLM session-key material across failure and disposal paths.
- Legacy `DUALSTRINGARRAY` decoding enforces declared counts, security offsets, terminators, and truncation contracts while accepting valid empty Windows encodings.
- `Opc.Classic.Mcp` generates one version-synchronized registry manifest for the base package and every RID package.
- Documentation describes the current listener authentication, SMB3/`ncacn_np`, XML-DA client-only scope, TestServer registration, release images, conformance gaps, and MCP tool behavior.

### Fixed

- Corrected destructive metadata for HDA insert/replace operations.
- Corrected Windows native-fleet artifact detection, cache reuse, proxy/stub registration checks, TestServer/OpcEnum image setup, persistent-runner cleanup, and classic Docker image publishing.

## [0.2.0-alpha] - 2026-07-13

### Changed

- **Release workflow:** the Windows `opc-classic-managed` container image is no longer built on
  every tag push. GitHub-hosted Windows runners can no longer build Windows-container images (the
  Docker daemon / `docker_engine` named pipe was removed and buildx does not support Windows
  containers), so the `docker-publish` job is now opt-in via the `publish_windows_image`
  `workflow_dispatch` input and requires a self-hosted Windows runner. The Linux
  `opc-classic-managed-linux` image continues to publish automatically on every release.
- Bumped the `Microsoft.Extensions.*` dependency group.

## [0.1.0-alpha.1] - 2026-07-13

### Added

- MS-DCOM-conformant `IRemoteSCMActivator::RemoteCreateInstance` (opnum 4) activation for DA and
  Discovery: byte-exact `ActivationPropertiesIn` / `ActivationPropertiesOut` marshaling, a shared
  `IObjectExporter` `ResolveOxid2` / `ResolveOxid` client, and a legacy `IActivation` fallback for
  older RPCSS.
- Bounded activation retry on transient "server unavailable" HRESULTs so cold-starting DCOM servers
  are retried rather than failed on the first attempt.
- `interop/tools/build-register-proxystubs.ps1`, which builds and registers the vendored OPC
  interface proxy/stubs (`opcproxy` / `opccomn_ps` / `opcsec_ps` / `opc_aeps` / `opchda_ps`) so the
  real Windows COM runtime can standard-marshal the managed sample servers' OPC interfaces on a CI
  runner.

### Fixed

- cross-impl-matrix `E_NOINTERFACE` (`0x80004002`): sample servers activated by the real Windows SCM
  now marshal their OPC interfaces correctly once the OPC interface proxy/stubs are registered on the
  host (previously only present on machines with OPC Core Components installed).

## [0.1.0-alpha] - 2026-07-09

First public preview of Opc.Classic — a cross-platform, NativeAOT-compatible .NET 10
implementation of OPC Classic. See [docs/ROADMAP.md](docs/ROADMAP.md) for the planned
scope and open gates.

### Added

- Managed OPC Classic stack covering DA, AE, HDA, Batch, Commands, Complex Data, DX,
  Security, Discovery, and XML-DA over a fully managed DCOM/MSRPC transport (no Windows
  COM required at runtime), with self-contained NTLMv2 / Kerberos / SPNEGO authentication
  and channel-binding support.
- Source-generated client proxies and server dispatchers; every runtime assembly is
  NativeAOT- and trim-compatible.
- NuGet packaging: the self-contained `Opc.Classic` SDK meta-package, the
  `Opc.Classic.Windows` Windows DCOM server-hosting add-on, the `Opc.Classic.Generators`
  and `Opc.Classic.MigrationAnalyzer` Roslyn packages, and the `Opc.Classic.Mcp` MCP
  server tool are published to nuget.org; the granular per-spec `Opc.Classic.*`
  assemblies ship to the GitHub Packages feed.

### Changed

- **Build / versioning:** adopt [Nerdbank.GitVersioning](https://github.com/dotnet/Nerdbank.GitVersioning)
  for build-time version derivation. Versions now come from the repo-root
  [`version.json`](version.json) + git height instead of a hard-coded
  `<Version>` in `src/Directory.Build.props`. Release versions remain
  tag-driven: the release workflow stamps the tag version into
  `version.json` and builds with `-p:PublicRelease=true` so the published
  package version is exactly the tag. Adds the `nbgv` CLI as a local
  dotnet tool and `fetch-depth: 0` to CI checkouts so nbgv can read the
  full git history.
