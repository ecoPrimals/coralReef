<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->

# Changelog

All notable changes to coralReef (sovereign Rust GPU compiler — WGSL/SPIR-V/GLSL → native GPU binary) are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

**Current status**: Phase 10 — Sprint 14 / Wave 157i

---

## [Unreleased]

### Wave 157i: Proactive File Split + EVOLUTION Assessment + Hygiene (2026-08-10)

#### Changed
- **Proactive split**: `sm20/encoder.rs` (795 LOC → 343+464) into `encoder.rs`
  (types, struct defs, dispatch) + `encoder_fields.rs` (bit-field packing, form
  encoding, legalize helpers). Both well under 1000 LOC limit.
- Bare `unreachable!()` in `builder/mod.rs` test code given descriptive messages.
- SM32 `.s` peephole EVOLUTION marker clarified: requires IR-level `.sync` flag,
  label recomputation, and scheduler awareness (deferred to IR extension wave).

#### Verified
- PTX emitter `.clone()` hot paths assessed: all are borrow-checker workarounds
  (cached per-expression, single-shot per emit), not performance bottlenecks.
  Structural `PtxEmitter` split deferred.
- `.unwrap()` re-audit: zero in production code (all 178 are in `#[cfg(test)]`).
- `cargo clippy --all-features -- -D warnings`: zero warnings.
- `cargo test --workspace`: 3,963 passed, 4 ignored, 0 failures.

### Wave 157h: Deep Debt Audit + Rust 2024 Idiom Evolution (2026-08-10)

#### Added
- `"health"` method wired in JSON-RPC dispatch — was in gate allowlist (`method_gate.rs`)
  but had no dispatch handler. `handle_health_standard()` no longer dead code.
  19 IPC methods now live (was 18).

#### Changed
- `#[allow]` → `#[expect]` batch migration (Rust 2024 idiom):
  - 7 safe conversions in `coral-reef` + `primal-rpc-client` where lints fire reliably:
    `unused_macros`, `dead_code` on struct fields, `clippy::too_many_arguments`,
    `non_camel_case_types` on ISA tables.
  - `#[expect(deprecated, reason = "...")]` on legacy env key read in `method_gate.rs`.
  - Improved reason strings on remaining `#[allow]`s in `coralreef-core` (feature-gated
    items where dead_code status varies by `--all-features`).
- Removed `#[allow(dead_code)]` from `handle_health_standard()` (now live).

#### Verified
- Full deep debt audit: zero `.unwrap()` in production code, zero hardcoded primal names,
  zero >800 LOC hand-written files, zero production `todo!()`/`unimplemented!()`.
- SM75/SM80 GPR hazard tests, spiller tests, and generate_order tests all already exist
  and are comprehensive (scanner false positives resolved).
- 9 EVOLUTION markers catalogued: 1 resolvable (SM32 `.s` peephole), 3 partially
  resolvable (PrmtSel, dual-CBuf, reserved GPR model), 5 genuinely deferred.
- `cargo clippy --all-features -- -D warnings`: zero warnings.

#### Tests
- 3,963 passed, 4 ignored, 0 failures (all features).

### Wave 157g: G72 Dependency Pandemic + BTSP Test Recovery + Doc Sync (2026-08-10)

#### G72 Dependency Pandemic — Tier 1 trims
- `futures` + `tokio-util` gated behind `tarpc-transport` feature in `coralreef-core`
  (previously unconditional despite only being used in tarpc transport code).
- Dead `tracing` dependency removed from `primal-rpc-client` (zero usage in source).
- Duplicate `tokio` dev-dependency removed from `primal-rpc-client`.
- `tokio/process` feature moved from production to dev-dependencies in `coralreef-core`
  (only used in e2e/integration tests, not production code).
- Redundant tokio feature re-declarations removed (workspace already provides `net`,
  `io-util`, `time`; crate only needs `fs` as additional feature).

#### Fixed
- 46 orphaned BTSP session tests re-wired into module tree (`tests_btsp.rs` and
  `tests/tests_btsp_session.rs` were disconnected from `btsp.rs` after earlier
  test extraction). Updated `tests_btsp_session.rs` to use `TransportEndpoint::Uds`
  (API evolved from raw `&Path`). Fixed `crate::config::env_keys` → `crate::env_keys`
  import path.

#### Changed
- Doc sync across 14 files: wave 157d/157f → 157g, test counts 3,810/3,871 → 3,963.
  Updated README, STATUS, WHATS_NEXT, CHANGELOG, CONTEXT, EVOLUTION, ABSORPTION,
  CONTRIBUTING, START_HERE, specs/CORALREEF_SPECIFICATION, sporeprint/validation-summary,
  genomebin/README, genomebin/manifest.toml, docs/SHADER_COMPILE_WIRE_CONTRACT.
- `genomebin/manifest.toml` test count 3,525 → 3,963 (was 438 behind live count).
- STATUS.md Checks table test count 3,525 → 3,963.

#### Tests
- 3,967 total (3,963 passed, 4 ignored). +92 from Wave 157f (BTSP recovery).

### Wave 157f: GEMM Phase 2 IPC Wiring (2026-08-10)

#### Added
- `tiling` parameter on `shader.compile.gemm` IPC: `"auto"` (default), `"global"`
  (Phase 1, 32 threads), or `"smem"` (Phase 2, 128 threads with `ldmatrix.sync` +
  `bar.sync`). Auto-selects Phase 2 when M%64==0 and N%16==0.
- 6 new GEMM tiling tests: smem success, auto-select smem, auto fallback to global,
  explicit global, invalid tiling rejection, TF32 smem.

#### Changed
- Wire contract doc (`SHADER_COMPILE_WIRE_CONTRACT.md`) updated with tiling strategies
  table, M/N validation enforcement, and Phase 2 smem details.
- barraCuda P1 unblocked: `dispatch_gemm()` can now call `shader.compile.gemm` with
  `"tiling": "smem"` to receive high-performance shared-memory HMMA kernels.

#### Coverage
- 49 new SM20 encoder unit tests across 4 previously untested files:
  `alu/float_tests.rs` (17), `control_tests.rs` (14), `alu/conv_tests.rs` (11),
  `alu/misc_tests.rs` (9). Covers float ALU, control flow, type conversion, and
  shuffle/permute encoding paths.
- BEARDOG_SOCKET test gap fixed: `discover_security_socket_returns_none_in_clean_env`
  now guards both `$BTSP_PROVIDER_SOCKET` and deprecated `$BEARDOG_SOCKET`.

### Wave 157e: Process Leak Fix + Gossip Injection (2026-08-10)

#### Fixed
- Test subprocess orphan leak (~36/hr on southGate): added RAII `ChildGuard` to
  `cmd_server_process.rs` (sync) and `AsyncChildGuard` to `e2e_cross_primal.rs` (async).
  Guards kill+reap child processes on Drop, preventing orphans when tests panic
  before reaching cleanup code. Production coralReef spawns zero child processes.

#### Added
- Gossip injection points documented in `WHATS_NEXT.md`: `shader.compiled`,
  `silicon.targets`, `compiler.health` events for swarmVine ant colony pattern.
  Planned — blocked on gossip mesh enmeshment (TCP 7800 cross-gate).

### Wave 157d: Deep Debt Evolution (2026-08-09)

#### Changed (Refactoring)
- `ops/alu_int.rs` smart refactored: PLop3 predicate logic (159 LOC) extracted to
  `alu_int_plop3.rs`. `alu_int.rs` 827→669 lines — zero files over 800 LOC.
- `sm80_instr_latencies/gpr.rs` smart refactored: RAW/WAW/WAR hazard tables (588 LOC)
  extracted to `gpr_hazards.rs`, following SM75 precedent. `gpr.rs` 766→178 lines.

#### Changed (Capability Evolution)
- `BEARDOG_SOCKET` env var deprecated (`#[deprecated(since = "0.2.0")]`) with migration
  path to `BTSP_PROVIDER_SOCKET`. Legacy fallback preserved in discovery chain with
  `#[allow(deprecated)]` annotation. Zero hardcoded primal names in production code.

#### Added (Coverage)
- AMD ops encoder tests: `control_tests.rs` (7 tests), `system_tests.rs` (8 tests),
  `convert_tests.rs` (7 tests), `memory_tests.rs` (9 tests). Total: 31 new tests
  covering Exit/Nop/Bar/Bra, Mov/S2R/CS2R, F2F/F2I/I2F/I2I, Ld/St/Copy/MemBar.

### Wave 157d: GEMM Phase 2 + Coverage Push (2026-08-09)

#### Added (GEMM Phase 2)
- `compile_gemm_smem()` public API: shared-memory tiled GEMM with `ldmatrix.sync.aligned`
  + `bar.sync 0` pipeline stages. 4 warps (128 threads) per CTA, BM=64×BN=16 block tile.
  Reports shared memory bytes and barrier count in `CompilationInfo`.
- `emit_gemm_ptx_smem()`: f16/f16f32 and TF32 shared-memory kernel generators.
  Cooperative global→shared loads, warp-cooperative `ldmatrix` fragment loads,
  2 MMA tiles per warp along N dimension.
- 10 new Phase 2 GEMM tests: shared memory declarations, `bar.sync`, `ldmatrix`,
  CTA thread count, MMA instructions, shared memory sizes, multi-K iterations, grid.

#### Added (Coverage)
- SM70 FP32 encoder tests (`float_tests.rs`, 17 tests): opcode, saturation, FTZ,
  DNZ, rounding mode, pred dst, swizzle add encoding for all 7 FP32 ops.
- SM70 FP64 encoder tests (`float64_tests.rs`, 6 tests): opcode, pred dst, dst1
  clearing for all 4 FP64 ops.

#### Changed (File Structure)
- `ptx_emit/gemm.rs` (1308 LOC) split into directory module `ptx_emit/gemm/`:
  `mod.rs` (268), `phase1.rs` (386), `phase2.rs` (669). Previous 1000-line violation
  eliminated.
- `transport.rs` (1285 LOC) split into directory module `transport/`:
  `mod.rs` (460), `stream.rs` (318), `sync_stream.rs` (207), `resolve.rs` (359).
  Only file violating the 1000-line standard — now all under 460.
- `compile.rs` (834 LOC) refactored: batch/multi-device handlers extracted to
  `compile_batch.rs` (285 LOC). `compile.rs` now 569 LOC.

#### Fixed (Hardcoded Primal Names)
- `transport.rs:383`: `"mesh relay transport requires songBird routing"` →
  `"mesh relay transport requires a mesh routing capability provider"` — last
  production runtime reference to another primal by name.
- 12 doc-comment references to other primals by name (`BearDog`, `biomeOS`,
  `squirrel`, `sourDough`, `nestGate`, `sporePrint`, `BarraCUDA`) evolved to
  capability-domain references (`crypto`-domain provider, ecosystem orchestrator,
  `capability.call` forwarding, CAS, G65 reference, Node Atomic).

#### Changed (Semantic Naming)
- `placeholder` SSA variable names in `naga_translate/expr.rs` (6 instances) and
  `func_ops.rs` (1 instance) renamed to `ptr_undef` — clarifies these are
  intentional `OpUndef` markers for pointer/reference slots, not unfinished code.
- Module doc updated: "placeholders" → "markers".

#### Investigated (Dependencies)
- `blake3` `cc` build dependency: confirmed inert with `features = ["pure"]`.
  Build script unconditionally declares `cc` in `[build-dependencies]` but does
  not compile any C code. Upstream limitation — no C toolchain invoked at runtime.

**Tests**: 3,715 (3,711 passed, 4 ignored). Clippy clean. Zero unsafe. Zero hardcoded primal names.

### Wave 157d: SM80+ OpRedux Scheduler Fix (2026-08-09)

#### Fixed (OpRedux UGPR Allocation)
- `OpRedux` destination changed from `RegFile::GPR` to `RegFile::UGPR` in
  `naga_translate/func.rs` — `redux.sync` hardware writes to a uniform register,
  but the compiler was allocating a GPR, causing ICE ("Illegal R2UR") when the
  SM80+ instruction scheduler tried to model the GPR write latency.
- Uniform latency models (SM75 `uniform.rs`, SM80 `uniform.rs`, SM120
  `sm120_instr_latencies.rs`) extended to handle all instruction types reading
  from UGPR: memory (St/Ld/Atom), texture (Tex/Tld/Tld4/Tmml/Txd), surface
  (SuLd/SuSt/SuAtom), MMA (Hmma/Imma), and control-flow (Bar/Bra/BSSy/etc.).
  Previously these fell through to ICE in the catch-all.
- `OpCopy` (UGPR→GPR) inserted after `OpRedux` to provide GPR value for
  non-uniform consumers. Copy propagation may fold this away — the extended
  latency model handles the resulting UGPR reads.

#### Fixed (Test Targeting)
- `test_subgroup_add_u32_reduce_sm86` was targeting SM70 (shfl path), not SM86
  (redux path). Now correctly targets `NvArch::Sm86` to exercise the SASS
  scheduler with `OpRedux`.

#### Added (SM80 SASS Path Tests)
- `test_subgroup_add_i32_reduce_sm86_sass`: i32 subgroupAdd through SM86 SASS.
- `test_subgroup_min_max_u32_reduce_sm80_sass`: u32 subgroupMin/Max through SM80 SASS.
- `test_subgroup_add_f32_reduce_sm80_sass`: f32 subgroupAdd through SM80 SASS.

**Tests**: 3,715 (3,711 passed, 4 ignored). Clippy clean. Zero unsafe.

### Wave 157d: GEMM Tiling Phase 1 (2026-08-09)

#### Added (Tiled GEMM Kernel)
- `emit_gemm_ptx` in `codegen/nv/ptx_emit/gemm.rs` now generates **fully tiled** PTX
  kernels with correct thread/block mapping. Phase 1 transforms the scaffold into a
  functional kernel for arbitrary aligned (M,N,K) GEMM:
  - `%tid.x`, `%ctaid.x`, `%ctaid.y` — thread and block identity
  - `.reqntid 32` — 1 warp (32 threads) per CTA
  - Per-thread MMA fragment lane decomposition: `groupID = lane >> 2`,
    `threadID_in_group = lane & 3`
  - Precomputed A/B base addresses with row/column strides
  - Unrolled K-loop with correct fragment load offsets (+16 bytes for k+8 half)
  - Row-major C store with N-stride indexing (f32 accumulator: 4 scalar stores,
    f16 accumulator: 2 packed stores)
  - Grid: `(N/8, M/16, 1)` — each CTA handles one 16×8 MMA output tile
- Separate emitter functions for f16/f16f32 (`emit_f16_gemm`, m16n8k16) and TF32
  (`emit_tf32_gemm`, m16n8k8) with precision-specific fragment addressing
- M/N alignment validation: M must be multiple of 16, N must be multiple of 8
- `CompilationInfo.local_size` now correctly reports `[32, 1, 1]` (1 warp per CTA)
- 7 new tests: thread mapping validation, grid comment correctness, C store stride
  verification, large shape (128×128×64), M/N alignment rejection
- Test count: 3,712 total (3,708 passed + 4 ignored)

### Wave 157d: Integer Subgroup Correctness + Silicon Fold AAR (2026-08-09)

#### Fixed (Integer Subgroup Scan/Reduce — Silent Wrong Results)
- `emit_scan_via_shfl` and `emit_reduce_via_shfl` in `naga_translate/func.rs` were
  hardcoding `OpFAdd` for **all** subgroup scan/reduce operations, including integer
  types. This produced **silent wrong results** for i32/u32 on SM70–SM90 (the SASS
  path). Now dispatches via new `emit_subgroup_combine()` helper:
  - Floats: `OpFAdd` (add), `OpFMnMx` (min/max)
  - Integers: `OpIAdd3` (add), `OpIMnMx` (min/max), `OpLop3` (and/or/xor)
- `subgroup_op_to_redux()` (SM73+ hardware reduce) was hardcoding `IntCmpType::I32`
  for Min/Max, giving wrong results for `u32` (unsigned treated as signed). Now
  takes `is_signed` parameter and uses `IntCmpType::U32` for unsigned types.
- 7 new WGSL tests: u32 and i32 `subgroupAdd` (SM70 shfl path), u32
  `subgroupInclusiveAdd`/`subgroupExclusiveAdd`, u32 `subgroupMin`/`subgroupMax`,
  u32 `subgroupAnd`/`subgroupOr`/`subgroupXor`.
- Test count: 3,702 passed (was 3,699 + 4 ignored, now 3,702 + 4 ignored — net +3
  from new tests, earlier tests already counted).

#### Added (Silicon Fold Response AAR)
- Honest capability assessment in `WHATS_NEXT.md` responding to strandGate silicon
  fold AAR:
  - RT cores: correctly handled by wgpu 28 BLAS/TLAS. Inline RayQuery blocked on
    vendor PTX `optix.*` intrinsics documentation.
  - Tensor cores: `compile_gemm()` emits correct opcodes but kernel is single-tile
    scaffold (no thread mapping, no shared memory tiling). Phase 1 tiling roadmap
    documented.
  - CG inner loop: sparse f64 stencil, not dense GEMM. Tensor cores require solver
    reformulation (blocked preconditioner / mixed-precision CG).
  - Vertex/Fragment shaders: 8-12 weeks. NAK heritage downstream (SPH, attribute
    ops, interpolation); naga→IR translation is compute-only.

### Wave 157a: Vertebrate Evolution — RPC Self-Audit (2026-08-09)

#### Added (Vertebrate Self-Audit)
- Programmatic registry-vs-dispatch self-audit test suite
  (`tests_registry_audit.rs`, 5 tests). Parses `capability_registry.toml` at
  compile time and verifies:
  - Every declared method is handled by `dispatch_jsonrpc` (no phantom methods).
  - Every dispatched method appears in the registry (no undeclared methods).
  - Unknown methods return `method not found` error (no silent health fallback).
  - No declared method returns a bearDog-style generic health stub.
  - Registry version matches crate version.
- `toml` added as dev-dependency for registry parsing in tests.

### Wave 157a: G68 Platform Substrate Deep Evolution (2026-08-07)

#### Added (AMD RDNA2 PLop3 Predicate Logic)
- Implemented `PLop3` encoding for AMD RDNA2 backend. NVIDIA's native `PLOP3`
  instruction (3-input predicate logic via truth-table LUT) is decomposed into
  AMD SOP2/SOP1 scalar operations on VCC: `S_AND_B32`, `S_OR_B32`, `S_XOR_B32`,
  `S_ANDN2_B32`, `S_ORN2_B32`, `S_NAND_B32`, `S_NOR_B32`, `S_NOT_B32`, `S_MOV_B32`.
- Unblocks RDNA2 compilation of shaders using logical AND/OR/NOT on predicate
  values (e.g., `if (a >= b || c >= d) { return; }`).
- Removed `#[ignore]` from `deformed_wavefunction_f64_rdna2` — HFB wavefunction
  shader now compiles for RDNA2.
- Removed `#[ignore]` from `e2e_spawned_binary_jsonrpc_and_tarpc` — stale gate
  (binary built by `cargo test`).
- Test count: 3,699 passed (was 3,695 + 6 ignored, now 3,699 + 4 ignored).

#### Evolved (G68 L1: Platform Links)
- `create_local_symlink()` in `transport.rs`: non-Unix stub now uses
  `std::os::windows::fs::symlink_file` on Windows instead of returning
  `Unsupported`. Falls back gracefully on targets without link support.
  Silicon deism eliminated from capability-domain discovery links.
- `primal-rpc-client/transport.rs`: unified `connect_local()` clippy
  compliance for Windows (`unused_async` allowed with documented reason).

#### Evolved (G68 IPC: Transport-Agnostic Discovery + Ecosystem)
- **`ecosystem/mod.rs`**: entire module evolved from UDS-only to
  `TransportEndpoint`-based. `spawn_registration()`, `send_jsonrpc_line()`,
  `heartbeat_loop()`, `send_capability_register()`, `send_primal_announce()`,
  and `send_ipc_heartbeat()` all use `connect_transport()` directly.
  Registration works on non-Unix platforms via TCP.
- **`TransportEndpoint::from_bind_string()`**: new canonical parser for
  bind strings (`unix://`, `/absolute/path`, `tcp://host:port`, `host:port`).
  Lives in `transport.rs` for lib+bin accessibility.
- **`btsp.rs` discovery**: `discover_by_capability()` and
  `discover_security_socket()` return `TransportEndpoint` instead of `PathBuf`.
  `check_discovery_file_for_method()` now checks TCP and `jsonrpc.bind`
  fallbacks when UDS socket doesn't exist.
- **`btsp_client.rs`**: `handshake_on_stream_sync()` and `provider_rpc()`
  accept `&TransportEndpoint` instead of `&Path`.
- **`service/provenance.rs`**: `CRYPTO_SIGN_ENDPOINT` (was `CRYPTO_SIGN_SOCKET`)
  caches `TransportEndpoint`. `try_sign()` uses `connect_transport_sync()`
  directly.
- **Pre-existing clippy fixes**: `protocol_negotiation.rs` items-after-statements
  (3 tests), `tolerances.rs` assertions-on-constants (12 tests).

#### G68 Audit Results (coralReef)
- **45 legitimate platform abstractions** — same thing done differently per platform.
- **18 silicon deism sites** identified and evolved.
- **L1 (Links)**: `create_local_symlink()` — evolved to G68.
- **L2 (Permissions)**: zero `PermissionsExt`/`set_mode` usage.
- **L3 (Device backends)**: zero `rustix`/`libc` direct usage.
- **IPC deism**: eliminated from ecosystem registration, BTSP discovery,
  provenance signing, and security provider handshake.
- Remaining `#[cfg(unix)]` is concentrated in `transport.rs` — the G66
  substrate layer where platform gates belong.

### Wave 156s: G66 Transport Abstraction (2026-08-06)

#### Added
- **G66 transport abstraction** (silicon-agnostic IPC): `TransportStream` enum
  (`Unix` + `Tcp`) with `AsyncRead + AsyncWrite` delegation, `TransportListener`
  with `accept() → TransportStream`, `connect_transport()` bridge function, and
  `TransportEndpoint::platform_default()` / `from_env_or_default()` for
  environment-injected transport selection.
- 13 new tests: `TransportStream` UDS/TCP roundtrips, `TransportListener` accept,
  `connect_transport` error cases, `platform_default` behavior, debug formatting.
- Test count: 3,689 → 3,702 (+13)

#### Changed
- Refactored G65 accept loop: `dispatch_connection()`, `handle_g65_connection()`,
  `handle_brace_connection()` all operate on `TransportStream` — transport-agnostic
  protocol negotiation and JSON-RPC dispatch.
- Refactored BTSP client: `security_rpc()` and `create_btsp_session()` use
  `connect_transport()` instead of direct `UnixStream::connect()`. Removed
  `#[cfg(unix)]` gates from these functions.
- Evolved `local_transport::connect_local()` to return `TransportStream` via
  `connect_transport()`. Evolved `bind_local()` to return `TransportListener`.
- Evolved tarpc local server to accept `TransportStream` from `TransportListener`.
- **Silicon deism eliminated**: `tokio::net::UnixStream`/`UnixListener` confined
  to `transport.rs` and the `#[cfg(unix)]` server bind. Zero unconditional Unix
  imports in IPC business logic.

### Wave 156q: C3 Health Shim Verification (2026-08-06)

#### Added
- **C3 verification**: 3 G65 E2E integration tests proving `health.liveness`
  works through the negotiated socket:
  - `test_g65_negotiate_jsonrpc_then_health_liveness` — full G65 handshake
    (`PROTOCOLS: jsonrpc\n` → `PROTOCOL: jsonrpc\n`) then health.liveness.
  - `test_g65_backward_compat_health_liveness` — plain JSON-RPC (no
    negotiation) health.liveness (C3 backward-compat path).
  - `test_g65_negotiate_tarpc_preferred_falls_back` — tarpc+jsonrpc
    negotiation with health verification on the selected protocol.
- Test count: 3,686 → 3,689 (+3)

### Wave 156p: G65 Protocol Negotiation (2026-08-06)

#### Added
- **G65 protocol negotiation** (Phase 3 cephalization): single-socket protocol
  selection between tarpc and JSON-RPC via `PROTOCOLS:` / `PROTOCOL:` wire
  handshake on the UDS listener. Backward-compatible — legacy JSON-RPC clients
  work with zero changes (no `PROTOCOLS:` line = JSON-RPC fallback).
- New module `ipc_protocol.rs`: `IpcProtocol` enum (`JsonRpc`, `Tarpc`) with
  wire-name parsing, `Display`, serde support, and 7 unit tests.
- New module `protocol_negotiation.rs`: `ProtocolRequest`/`ProtocolResponse`
  wire types, `select_protocol()` (client preference wins), byte-by-byte
  `read_negotiation_line_after_p()`, `negotiate_server_after_p()` server-side
  handler, and 14 unit tests including duplex tarpc/jsonrpc/malformed scenarios.
- `handle_tarpc_negotiated()` in `tarpc_transport.rs`: serves tarpc on an
  already-negotiated stream via `LengthDelimited` + bincode framing.
- Test count: 3,644 → 3,686 (+42)

#### Changed
- Restructured UDS accept loop in `unix_jsonrpc.rs`: first byte dispatches to
  G65 (`P`), BTSP (`{`), or guard (other). Two-stage timeout (100ms G65 +
  remaining for BTSP) preserves backward compatibility.

### Wave 156m: Dispatch Refactor & Adapter Inference Tests (2026-08-06)

#### Added
- 24 unit tests for `compile.rs` internal functions: adapter-aware architecture
  inference (`infer_arch_from_adapter` — 9 tests covering NVIDIA SM70-SM120,
  AMD RDNA2-3, unknown vendors/models), `resolve_arch` (3 tests — explicit,
  inferred, fallback), `wave_size_for` (2 tests), `dispatch_hint_from_precision_advice`
  (3 tests), `binary_format_for` (2 tests), `bytes_to_spirv_words` (2 tests),
  `parse_fma_policy` (3 tests).
- Test count: 3,596 → 3,644 (+48)

#### Changed
- Extracted `to_json` and `handler_result` helpers from `newline_jsonrpc.rs`,
  eliminating 14 identical `serde_json::to_value(...).map_err(...)` patterns
  (423 → 382 LOC, -41 lines).
- Simplified `bytes_to_spirv_words` in `compile.rs`: replaced manual loop +
  dead-code error path with iterator chain (validated `% 4 == 0` guarantees
  infallible `try_into`).

### Wave 156l: Cast/Conversion Coverage & Visibility Narrowing (2026-08-06)

#### Added
- `tests_cast_ops.rs` — 16 E2E tests covering type conversion translation
  (`translate_cast` in `func_ops.rs`). Tests exercise i32→f32, u32→f32 (I2F),
  f32→i32, f32→u32 (F2I), bitcast (f32↔u32, i32→f32, vec2), identity casts
  (i32↔u32), bool→u32 via select, vector conversions (vec3 u32→f32, vec2
  f32→i32), mixed int/float arithmetic, and relational all/any on vec2<bool>.
- Test count: 3,580 → 3,596 (+16)

#### Changed
- Narrowed `func_math_interp::translate` visibility from `pub` to `pub(super)`,
  consistent with all other math sub-module translate functions.
- Narrowed `TexQueueSimulationState` visibility from `pub` to `pub(super)` in
  `calc_instr_deps/types.rs` — only used within the module.

### Wave 156j (cont.): Memory + Binary Ops Coverage & Code Debt Cleanup (2026-08-06)

#### Added
- `tests_memory_ops.rs` — 15 E2E tests covering `func_mem.rs` (381 LOC, previously
  zero dedicated tests). Tests exercise global load/store, vec4 memory, shared memory
  with barriers, atomics (add/max/exchange/CAS), dynamic array indexing, struct field
  access, uniform buffers, local variables, local arrays, and arrayLength.
- `tests_binary_ops.rs` — 23 E2E tests covering `expr_binary.rs` (692 LOC, previously
  zero dedicated tests). Tests exercise f32/i32/u32 arithmetic, bitwise ops (AND/OR/XOR),
  shifts, float/int comparisons, logical AND/OR, vector ops, and f32 modulo.
- Test count: 3,542 → 3,580 (+38)

#### Changed
- Removed redundant `copy_src_ref()` function from `opt_copy_prop` — was manually
  reimplementing `SrcRef::clone()`. Two callsites replaced with `.clone()`.

#### Audited (no code changes needed)
- **Hardcoded primal names**: Zero other-primal names in production code. `BEARDOG_SOCKET`
  is a documented legacy env var alias with `btsp_provider_socket()` as preferred replacement.
- **External dependencies**: All deps pure Rust. `libc` only transitive via tokio/getrandom.
- **Mocks/stubs**: No mocks in production. `coral-reef-stubs` are complete pure-Rust impls.
  `Cpu`/`Npu` compile targets are intentional future extension points.
- **`.unwrap()` in library code**: Zero production unwraps confirmed.
- **TODO/FIXME/HACK**: Zero instances in committed `.rs` code.
- **Files >800 LOC**: All under 800 LOC.

### Wave 156j: C2 Dual-Socket Convention & Import Cleanup (2026-08-06)

#### Changed
- Adopted C2 dual-socket naming convention: tarpc sockets now use `.tarpc.sock`
  extension instead of `-tarpc.sock` dash-prefix (matching songBird/petalTongue pattern).
  Updated `default_tarpc_bind()`, `resolve_uds_binds()`, `primal_tarpc_socket_name()`,
  and discovery test fixtures.
- Cleaned 6 stale unused imports (`ComputeShaderInfo`, `ShaderIoInfo`, `ShaderStageInfo`)
  from test modules in `legalize`, `lower_f64`, `lower_fma`, `sm70_encode`, `opt_bar_prop`.
  Zero test compilation warnings.

#### Added
- `config::primal_tarpc_socket_name()` — canonical tarpc socket filename per C2 convention.
- 2 config tests: C2 `.tarpc.sock` extension assertion, socket name pair coherence.
- Test count: 3,540 → 3,542 (+2)

### Wave 156i: SPIR-V Module Extraction & Control Flow Test Coverage (2026-08-06)

#### Changed
- Extracted SPIR-V functions (`wgsl_to_spirv`, `module_to_spirv`, `parse_wgsl_to_naga`,
  `build_spirv_backend_options`) from `lib.rs` (820 LOC → 717 LOC) to new `spirv.rs`
  module (117 LOC). Public API unchanged via re-exports.

#### Added
- `tests_control_flow.rs`: 15 E2E control flow translation tests covering if-only,
  if/else with phis, nested if/else, loop with break, loop with continue, for loop,
  while loop, switch with valued cases, switch default-only, combined if-in-loop,
  loop-in-if, multi-variable phis, switch-in-loop, and early return dead code.
  Exercises `func_control.rs` (670 LOC, previously zero dedicated tests).
- Test count: 3,525 → 3,540 (+15)

### Wave 156g: Deep Debt — Alloc Elimination, Test Hardening & Error Reclassify (2026-08-05)

#### Changed
- `CompileResponse.status`: `Option<String>` → `Option<Cow<'static, str>>` — eliminates
  heap allocation per compile response; 5× `STATUS_SUCCESS.to_owned()` → `Cow::Borrowed`
- `GpuDeviceDescriptor.source`: `String` → `Cow<'static, str>` — eliminates per-device
  heap alloc for known `"ecosystem"` / `"drm-scan"` values
- Reclassified 9 CFG invariant errors (`break outside loop`, `continue outside loop`,
  `loop stack empty`) from `CompileError::NotImplemented` → `CompileError::Internal`
  (ICE — not user-facing feature gaps)

#### Added
- SM20 f64 legalize tests: 7 smoke-only tests now verify source reference preservation,
  dst integrity, fabs stripping, imm retention, and pred src invariants

### Wave 156e: Deep Debt — Registry Drift, Fossil Cleanup & SM30 Coverage (2026-08-05)

#### Changed
- `capability_registry.toml`: added missing `shader.compile.multi` method and operation,
  added consumed capabilities `primal.announce` and `crypto.sign`, removed stale NVIDIA
  architectures (sm50, sm60, sm90) not present in manifest or `NvArch` enum
- `WHATS_NEXT.md`: marked 6 unchecked diesel-stack items as EXCISED (coral-driver, UVM
  dispatch, PMU firmware — all delegated to toadStool since Sprint 9)
- Cleaned stale imports (`ShaderIoInfo`, `ComputeShaderInfo`, `ShaderStageInfo`) from
  `opt_out.rs` and `opt_prmt.rs` test modules

#### Added
- `sm30_instr_latencies.rs`: 13 direct unit tests — latency tables, exec latency,
  Kepler-A vs Kepler-B branching, scheduling byte patterns (TexDepBar 0xc2, Sync 0x00,
  base 0x20/0x40, delay clamping 1–32)

### Wave 156b: Deep Debt — Deduplication, Allocation & Test Hygiene (2026-08-03)

#### Changed
- `ShaderInfo::compute()` constructor added to `shader_info.rs` — replaced 14 verbose
  construction sites (~220 LOC) across naga_translate, test_shader_helpers, opt_bar_prop,
  legalize, opt_prmt, opt_out, lower_fma, lower_f64, sm70_encode, spill_values
- `infer_arch_from_adapter` returns `&'static str` instead of `String` — eliminates
  8 heap allocations per adapter inference in the IPC compile path
- Cleaned stale imports (`ComputeShaderInfo`, `ShaderIoInfo`, `ShaderStageInfo`) from
  test_shader_helpers.rs, spill_values/fixtures.rs, spill_values/cases_a.rs

#### Removed
- `codegen_coverage_saturation.rs` (551 LOC, 30 tests) — 100% duplicated by
  `codegen_coverage_sat_part01.rs` (20 tests) + `codegen_coverage_sat_part02.rs` (10 tests);
  parts 02/03 also contain 19 unique tests not in the monolith

### Wave 156a: Deep Debt — Test Extraction & Coverage (2026-08-03)

#### Changed
- `ipc/btsp.rs`: extracted 99-line inline test module to `btsp/btsp_guard_tests.rs` (747 → 648 LOC)
- `service/types.rs`: extracted 41-line `identity_tests` module to `types_identity_tests.rs` (753 → 712 LOC)

#### Added
- `env_keys.rs`: 2 unit tests — CORAL prefix invariant + SCREAMING_SNAKE_CASE validation
- `tolerances.rs`: 7 unit tests — constant range invariants, cross-constant ordering, hardware-spec anchoring

### Wave 155j: NUCLEUS Achieved + Lifecycle Readiness (2026-07-30)

#### Added
- `--bind` alias for `--port` in CLI (`coralreef server --bind <PORT>`) — biomeOS CLI flag standardization (Chain 1 item 5), matching rhizoCrypt and loamSpine

#### Validated (NUCLEUS composition)
- coralReef operational in first NUCLEUS composition on strandGate (8/9 healthy, 1,742 caps, 674 IPC methods)
- All 11 health/meta JSON-RPC methods responding on NUCLEUS instance (port 41511)
- WGSL compile (sm_86, 64 bytes, 44.1ms) and GEMM compile (26,907 bytes, 0.1ms) confirmed
- glibc-linked binary validated (PID 3376482, 11+ hours uptime, dynamic-linked to libm/libc)
- Windows P1 fix already shipped (`339eeb73`) — sporeGate can rebuild `coralreef.exe`

### Wave 155i: strandGate Live Validation + Deep Debt Execution + Windows Readiness (2026-07-29)

#### Fixed (Windows cross-compilation)
- `ipc/mod.rs` re-exports of `default_unix_socket_path`, `start_unix_jsonrpc_server`, `unix_socket_path_for_base` now platform-gated with non-Unix stubs returning `Unsupported`
- `ipc/btsp.rs` `use crate::env_keys` cfg-gated to `#[cfg(unix)]` (only used in Unix-gated functions)
- `ipc/btsp.rs` `b64_encode()` cfg-gated to `#[cfg(unix)]`
- `primal-rpc-client/transport.rs` non-Unix `connect_local` — `unused_async` allowed with reason
- `local_transport.rs` non-Unix `connect_local` — `unused_async` allowed with reason
- `ipc/btsp_client.rs` — `duplicated_attributes` allowed (parent module also gates `dead_code`)
- `ecosystem/mod.rs` `spawn_registration` — `needless_pass_by_value` allowed (ownership needed on Unix)
- `service/provenance.rs` `try_sign` — `missing_const_for_fn` allowed (Unix variant does I/O)
- `cargo check --target x86_64-pc-windows-gnu --all-features` now passes with zero errors/warnings
- `cargo clippy --target x86_64-pc-windows-gnu --all-features -- -D warnings` now passes

#### Validated
- All 18 JSON-RPC dispatch methods live-validated against running coralReef instance on strandGate (TCP :45071)
- BTSP Phase 2→3 chain verified end-to-end with live security-domain provider (`btsp.session.create` → `btsp.negotiate` — null cipher fallback correct for unauthenticated test session)
- RTX 3090 (sm_86) WGSL shader compilation confirmed (64 bytes, 13.3ms compile time, provenance hash generated)
- Multi-target compilation (sm_86 + sm_89 + sm_120): 3/3 success from single WGSL source
- GEMM compilation for sm_86 (1024×1024×1024 f32): 26,907 bytes
- Capability-domain symlink (`shader.sock → coralreef-core-default.sock`) active
- Discovery file (`coralreef-core.json`) correct with provides/requires/transports
- WireGuard mesh connectivity to golgiBody hub verified (37ms RTT)

#### Evolved (capability-based abstraction)
- `beardog_socket()` → `security_provider_legacy_socket()` — primal-name-free API
- `"BEARDOG_FAMILY_SEED"` → `env_keys::BTSP_FAMILY_SEED` — capability-based constant
- `"FAMILY_SEED"` → `env_keys::FAMILY_SEED` — centralized env key constant
- Added `BTSP_FAMILY_SEED` env key in `env_keys.rs`

#### Added
- `write_ptx!` / `writeln_ptx!` macros in `ptx_emit/macros.rs` — infallible String write wrappers
- 463 `.expect("write to String")` calls replaced across 16 PTX emitter files (-363 lines net)

#### Improved
- f64 lowering clone density reduced: `func_math_exp_log.rs` dispatch by `&SSARef` reference (-7 clones), `newton.rs` last-use move (-1 clone), `opt_copy_prop` copy-type source ref helper (-2 clones)
- Zero `.expect("write to String")` remaining in PTX emitter

#### Identified
- Glibc depot rebuild needed from sporeGate — no `x86_64-unknown-linux-gnu` depot binary exists yet (cellMembrane P0 code shipped, rebuild pending)
- Unix socket stale (Connection refused) — TCP transport operational, no impact

### Wave 155f: strandGate Deep Debt Execution (2026-07-28)

#### Fixed
- 10 compile errors in `coralreef-core` (missing `config::beardog_socket()`, missing `config::compile_timeout()`, private visibility on `btsp::discover_security_socket` and `btsp::discover_by_capability`, missing `unix_jsonrpc::handle_connection`)
- `default_unix_socket_path()` now delegates to canonical 4-tier `socket_base_dir()` resolution (`BIOMEOS_SOCKET_DIR` > `XDG_RUNTIME_DIR` > `/run/{ns}` > `$TMPDIR`)
- 4 previously failing integration tests (`unix_jsonrpc_default_socket_path_env`) now pass
- Clippy `assertions_on_constants` in `coral-reef-isa/latency.rs`
- Formatting drift across workspace
- ~50 clippy pedantic/nursery violations across both crates (infallible casts, doc backticks, redundant closures, `div_ceil`, needless collect, dead code annotations)

#### Added
- `config::security_provider_legacy_socket()` — composition launcher alias for security-domain provider (originally `beardog_socket()`, evolved in 155i)
- `config::compile_timeout()` — env-configurable compile deadline (`CORALREEF_COMPILE_TIMEOUT_SECS`)
- `unix_jsonrpc::handle_connection()` — BTSP Phase 3 encrypted transport handler with ChaCha20-Poly1305 AEAD frame loop
- 7 new JSON-RPC dispatch routes: `shader.compile.multi`, `shader.compile.gemm`, `health.version`, `btsp.negotiate`, `auth.check`, `auth.mode`, `auth.peer_info`
- `capabilities.list` alias for `capability.list`
- `BEARDOG_SOCKET` env key in `env_keys.rs`

#### Changed
- Repository URL updated from GitHub to Forgejo (`git.primals.eco`)
- `btsp::discover_security_socket` and `btsp::discover_by_capability` visibility: `fn` → `pub(crate) fn`
- `newline_jsonrpc` re-exports `config::compile_timeout` for tarpc transport
- Test count: 3527 passed, 0 failed, 6 ignored (was 3665+4 failing)
- Clippy pedantic+nursery: zero warnings across all targets

### Wave 155b: Deep Debt — Test Extraction & File Size (2026-07-27)

#### Changed
- `amd/encoding.rs`: extracted 362-line test module to `encoding_tests.rs` (795 → 436 LOC)
- `ir/op_misc/mod.rs`: extracted 237-line test module to `op_misc_tests.rs` (747 → 513 LOC)

### Wave 152: Deep Debt — Deduplication & File Size + Doc Refresh (2026-07-26)

#### Added
- `require_math_arg()` helper in PTX emit module: centralizes 18 `arg.ok_or_else(|| NotImplemented("func without argN"))` patterns across `math.rs`, `math_ext.rs`, `math_ext_trig.rs`
- `assert_ok_or_not_implemented()` shared helper in `compiler_integration/main.rs`: eliminates 26 repeated assertion patterns across `pipeline.rs`, `sm70.rs`, `stress.rs`
- `dataflow_tests.rs`: extracted 478-line test module from `dataflow.rs` (768 → 293 LOC)

#### Changed
- 5 codegen coverage test files now import from canonical `codegen_sat/helpers.rs` via `#[path = ...]` instead of duplicating `opts_for`, `compile_for`, `compile_fixture_all_nv`
- Test count reconciled to 3669 (3665 passing, 4 ignored)
- All 13 root docs aligned to Wave 152: README, STATUS, WHATS_NEXT, CONTEXT, EVOLUTION, ABSORPTION, CONTRIBUTING, START_HERE, sporeprint/validation-summary, genomebin/README, genomebin/manifest.toml, specs/CORALREEF_SPECIFICATION, CHANGELOG

#### Fixed
- Broken cross-reference in `specs/CORALREEF_SPECIFICATION.md`: `specs/SOVEREIGN_MULTI_GPU_EVOLUTION.md` → `docs/archive/SOVEREIGN_MULTI_GPU_EVOLUTION.md`

### Wave 151b: BTSP Client Handshake — Standard Evolution (2026-07-26)

#### Added
- `btsp_client` module: synchronous BTSP `ClientHello → ServerHello → ChallengeResponse → HandshakeComplete` wire protocol per `BTSP_PROTOCOL_STANDARD` v1.0
- `BtspSession` struct: authenticated session result with `session_id` + `cipher`
- `BtspClientError` typed errors via `thiserror` (Io, Json, Protocol)
- `provider_rpc()`: security provider JSON-RPC helper for `btsp.session.create` / `btsp.session.verify`
- Byte-by-byte wire I/O (`read_json_line`, `write_json_line`) avoiding `BufReader` buffering interference
- 14 new tests: session structs, wire error parsing, JSON-RPC line I/O, provider connectivity

#### Changed
- `provenance.rs`: `try_sign()` now performs BTSP handshake before `crypto.sign` RPC when `FAMILY_ID` is set (production mode); development mode unchanged
- `btsp.rs`: `discover_security_socket()` elevated to `pub` for cross-module client handshake use
- Uses songBird-standard params: `family_seed_ref: "env:FAMILY_SEED"`, `role: "client"` (aligned with `BTSP_PROTOCOL_STANDARD`)

### Wave 146: Silicon Atheism Phase 2 — Server-Side Transport Abstraction (2026-07-16)

#### Added
- `local_transport` server-side: `bind_local()`, `prepare_local_bind()`, `install_capability_symlink()` centralize all socket bind/cleanup/discovery logic — matching client-side `connect_local()` pattern
- New tests: `bind_local_to_tempdir_succeeds`, `prepare_local_bind_creates_parent_and_removes_stale`, symlink lifecycle tests

#### Changed
- `BoundAddr::Unix` → `BoundAddr::Local` — variant always compiled on all platforms, no more `#[cfg(unix)]` on the enum
- `unix_jsonrpc.rs`: module de-cfg-gated — `handle_connection` and path functions compile on all platforms; `start_unix_jsonrpc_server` returns `Unsupported` on non-Unix via `local_transport::bind_local`
- `tarpc_transport.rs`: `start_tarpc_unix_server` de-cfg-gated — uses `local_transport::prepare_local_bind` + `bind_local`; non-Unix returns `Unsupported`
- `ipc/mod.rs`: `mod unix_jsonrpc` and all re-exports de-cfg-gated; `default_tarpc_bind()` always returns `unix://` path (callers handle non-Unix gracefully)
- `main.rs`: **all `#[cfg(unix)]` / `#[cfg(not(unix))]` blocks removed** from `cmd_server` orchestration — unified `Option<PathBuf>` flow handles UDS/Both/TCP on all platforms via runtime error handling
- Test modules: `make_response` import path changed from `unix_jsonrpc` to `newline_jsonrpc` (module restructuring)

#### Removed
- 12 `#[cfg(unix)]` / `#[cfg(not(unix))]` annotations from server orchestration code

### Wave 145: Deep Debt — Error Handling, De-hardcoding, Deduplication (2026-07-16)

#### Removed
- **`BEARDOG_SOCKET`** env var and `security_provider_socket_legacy()` — hardcoded primal name excised; pure capability-based `$BTSP_PROVIDER_SOCKET` is the sole path

#### Changed
- `provenance.rs`: all `.ok()` calls in `try_sign()` now emit `tracing::warn` with context before discarding errors; timeouts extracted to `CRYPTO_SIGN_READ_TIMEOUT` / `CRYPTO_SIGN_WRITE_TIMEOUT` named constants
- `btsp_negotiate.rs`: mutex poison on session/key registries now logged with `tracing::warn` instead of silently downgrading
- `main.rs`: collapsed duplicate `cmd_server` (tarpc / no-tarpc) into single unified function (788→627 LOC, net -169 lines)
- `service/mod.rs`: `IDENTITY_ADVERTISED` stores `Arc<IdentityGetResponse>` — JSON-RPC `identity.get` avoids per-call clone
- `tarpc_transport.rs`: `identity_get` handler explicitly clones from Arc (tarpc requires owned return)

### Wave 144: Silicon Atheism Phase 2 — Transport Abstraction (2026-07-16)

#### Added
- `local_transport` module: centralized `connect_local()` (async) and `connect_local_sync()` platform-dispatched transport — Unix UDS, non-Unix returns `Unsupported`
- `primal-rpc-client` internal `connect_local()` helper replacing duplicated `#[cfg(unix)]`/`#[cfg(not(unix))]` stubs

#### Changed
- `ecosystem/mod.rs`: `socket_is_alive()` and `send_jsonrpc_line()` now use `local_transport` dispatch instead of raw `UnixStream`
- `ipc/btsp.rs`: `create_btsp_session()` uses `connect_local()` instead of raw `UnixStream::connect`
- `service/provenance.rs`: `try_sign()` uses `connect_local_sync()` instead of raw `std::os::unix::net::UnixStream`
- `primal-rpc-client/transport.rs`: `unix_roundtrip()` and `unix_line_roundtrip()` unified — no more duplicated cfg blocks

### Wave 143: Deep Debt — File Splits, Namespace-Agnostic Paths (2026-07-15)

#### Changed
- Split 3 test files >800 LOC into 6 focused modules: `codegen_coverage_extended` (926→540) + `codegen_coverage_crossarch` (422), `spring_absorption` (925→601) + `spring_absorption_advanced` (349), `codegen_coverage_targeted` (858→431) + `codegen_coverage_ops` (431)
- Extract `btsp.rs` inline tests to `btsp/tests_btsp.rs` (797→416 LOC production code)
- `socket_base_dir()` now uses `ecosystem_namespace()` for `/run/{ns}` and `{ns}-runtime` paths — full `$BIOMEOS_ECOSYSTEM_NAMESPACE` override support
- Removed 4 unused imports: `service`, `Bytes` (tests_tarpc), `DeviceTarget` (service/tests), `super::*` (main_tests/discovery)

### Wave 141a: Cross-Architecture Adoption (2026-07-09)

#### Changed
- `#[cfg(unix)]` / `#[cfg(not(unix))]` guards on all Unix-specific code: `transport.rs`, `ecosystem/mod.rs`, `btsp.rs`, `btsp_negotiate.rs`, `provenance.rs`, `main.rs`, `service/mod.rs`
- `cargo check --target x86_64-pc-windows-gnu` now succeeds with zero errors and zero warnings
- `unix_roundtrip()` returns `ErrorKind::Unsupported` on non-Unix platforms

### Wave 133b: Convergence Pattern Hardening (2026-07-07)

#### Added
- `rust-toolchain.toml`: explicit stable channel with `rustfmt`, `clippy`, `llvm-tools-preview`
- `.cargo/config.toml`: ecosystem cross-compilation targets (musl, Android) and convenience aliases

#### Changed
- Verified `PRIMAL_BIND_MODE=tcp_only` correctly skips all UDS attempts

### Wave 133a: Android UDS Adaptation (2026-07-07)

#### Fixed
- **CORALREEF-ANDROID-01**: UDS fatal on Android (grapheneGate) — `socket_base_dir()` now uses 4-tier resolution with temp-dir fallback when `/run/biomeos` does not exist (Android, Termux, constrained environments)
- **tarpc TCP fallback**: tarpc server bind failure on Unix sockets now falls back to TCP (`127.0.0.1:0`) instead of exiting fatally — allows startup on platforms where UDS paths are unwritable
- Updated socket resolution tests to be platform-aware (handle both `/run/biomeos`-present and temp-dir-fallback scenarios)
- Doc comments updated from "3-tier" to "4-tier" resolution across `config.rs`, `unix_jsonrpc.rs`, `ipc/mod.rs`

### Wave 126: SM120 Blackwell Edge Cases (2026-06-28)

#### Fixed
- **Loop break/continue control flow**: `break` now emits `bra` to loop exit label instead of `ret;`; `continue` branches to loop header. Fallback (break outside loop) adds `membar.sys` before `ret` for Blackwell readback safety (GAP-HS-115 closure)
- **Subgroup reduce multiply**: `SubgroupOperation::Mul` in `CollectiveOperation::Reduce` now uses shuffle-based warp reduction instead of emitting invalid `redux.sync.add` (PTX `redux.sync` has no `.mul` opcode)
- **NumSubgroups/SubgroupId multi-dim**: `NumSubgroups` now computes `ceil(ntid.x * ntid.y * ntid.z / 32)` instead of `ntid.x / WARP_SZ`. `SubgroupId` linearizes thread index across all dimensions before dividing by warp size
- **SubgroupSize literal**: uses `mov.u32 r, 32` instead of referencing `WARP_SZ` symbol, ensuring JIT compatibility

#### Added
- 6 new SM120 PTX emitter tests: break-uses-label, break-outside-loop-membar, subgroup-size-literal-32, num-subgroups-all-dims, subgroup-id-linearized, loop-break-no-bare-ret
- 5 new batch compile tests: single SPIR-V job, mixed WGSL/SPIR-V/GLSL batch, invalid base64 SPIR-V, SM120 batch compile, SPIR-V batch helper
- Stale documentation footers updated (3284/Wave 68 → 3649/Wave 126, sporeprint "0 ignored" corrected to "4 ignored (hardware-gated)")

### Wave 125: shader.compile.multi — Mixed-Input Batch Compilation (2026-06-23)

#### Added
- `shader.compile.multi` JSON-RPC method: accepts array of compilation jobs with mixed input types (WGSL, SPIR-V base64, GLSL) and independent target architectures in a single RPC call
- `BatchCompileRequest`, `BatchCompileJob`, `BatchCompileJobResult`, `BatchCompileResponse` wire types with caller-provided `label` for job correlation
- tarpc `compile_multi` method mirrors JSON-RPC for high-perf binary transport
- 17 new tests: handler tests (single WGSL, single GLSL, mixed, cross-vendor, partial failure, unsupported input type, empty jobs, labels, index order, serde roundtrip, FMA policy, case-insensitive input_type) + dispatch tests (WGSL job, GLSL job, mixed, empty rejected, invalid params)
- SM120 Blackwell codegen verified: 17 dedicated tests confirm PTX emission with `.target sm_120` — no fallback to SM70

### Wave 124: Code Size Compliance — File Splits + Named Constants (2026-06-22)

#### Changed
- `op_conv.rs` (801 LOC) split into `op_conv.rs` (365 LOC, conversion/move ops) + `op_shuffle.rs` (448 LOC, permute/select/shuffle/predicate/reduction ops) — semantic cohesion preserved, both re-exported via `mod.rs`
- `sm75_instr_latencies/gpr.rs` (814 LOC) split into `gpr.rs` (376 LOC, enum + op_category + RAW) + `gpr_hazards.rs` (467 LOC, WAW/WAR/pred hazard tables) — restricted visibility `pub(in ...)` maintains encapsulation
- Capability advertisement metadata extracted to 8 named constants: `LATENCY_WGSL_NV_P50_MS`, `LATENCY_WGSL_NV_P99_MS`, `LATENCY_WGSL_AMD_P50_MS`, `LATENCY_WGSL_AMD_P99_MS`, `LATENCY_SPIRV_NV_P50_MS`, `LATENCY_SPIRV_NV_P99_MS`, `MAX_CONCURRENT_COMPILES`, `MAX_MULTI_TARGETS` — zero magic numbers in `self_description()`

#### Added
- `PrmtSelByte::is_valid()` public API for hardware nibble validity checking — replaces private field access pattern

### Wave 123: Artifact Provenance Evolution — Signing + sporePrint Hash (2026-06-22)

#### Added
- `provenance` module: extracted artifact provenance logic from `CompileResponse::with_provenance()` into dedicated `service::provenance` module
- `crypto.sign` discovery: runtime discovery of crypto-domain provider via ecosystem discovery files; best-effort signing of artifact content hashes (Ed25519 over NDJSON Unix socket)
- `sporeprint_hash` field on `ArtifactProvenance`: BLAKE3 content hash for Nest provenance integration (content-addressed storage indexing without re-hash)
- `blake3` dependency (v1.8, `pure` feature — zero C, zero ASM)
- `crypto.sign` added to `genomebin/manifest.toml` consumed capabilities
- BTSP discovery helpers promoted to `pub(crate)` for cross-module capability scanning

#### Changed
- `CompileResponse::with_provenance()` now delegates to `provenance::build_provenance()` — same SHA-256 hash + gate + compiler version, now also populates BLAKE3 sporePrint hash and attempts crypto.sign signing
- BTSP discovery flake fix: `discover_security_socket_returns_none_in_clean_env` test now guards against live discovery files on host

#### Fixed
- Environmental test flake in `discover_security_socket_returns_none_in_clean_env` (was hitting a real `btsp.session.create` provider on the build host)

### Wave 120: Deep Primal Self-Knowledge — Full Ecosystem Name Scrub (2026-06-21)

#### Changed
- Complete primal-name scrub: evolved all remaining ecosystem component references across test files and comments to capability-domain language (tensor-dispatch, neural-compute, materials-compute, health-domain, bio-statistical pipeline)
- Deprecated env alias doc: `PRIMALSPRING_AUTH_MODE` comment now uses "legacy ecosystem naming" instead of referencing source primal
- Transport wire-compat doc: `sourdough_core::TransportEndpoint` → "ecosystem canonical `TransportEndpoint`"
- Test fixtures evolved: discovery test data uses capability-domain identifiers (`compute-dispatch`, `security-provider`, `storage-provider`) instead of primal names
- Test function names evolved: `mesh_registration_payload_is_songbird_compatible` → `mesh_registration_payload_is_discovery_compatible`, `discover_from_ecosystem_toadstool_compute_dispatch` → `discover_from_ecosystem_compute_dispatch_provider`

#### Added
- `primal.announce` added to `genomebin/manifest.toml` consumed capabilities (matches actual startup behavior)

### Wave 119: Deep Debt Evolution — Health Readiness & Derived Capabilities (2026-06-19)

#### Changed
- `health.readiness` evolved from stub to track actual startup state via `STARTUP_INSTANT` `OnceLock`
- `sm_target` in compile capabilities dynamically derived from `NvArch::ALL.last()` instead of hardcoded `"sm_120"`
- `ecosystem.rs` refactored to directory module: production code in `mod.rs` (343 LOC), tests extracted to `tests/tests_ecosystem.rs`

### Wave 118: Deep Debt Evolution — Primal Self-Knowledge (2026-06-19)

#### Changed
- Primal self-knowledge compliance: scrubbed all peer-primal names from production docs and comments (capability-domain language throughout)
- Ray-query honesty: all `RayQueryFunction` variants now return `CompileError::NotImplemented` instead of emitting incorrect PTX stubs
- `btsp.rs` test extraction: inline tests (~310 lines) moved to `btsp/tests/tests_btsp_session.rs` (file 1178 → 779 LOC)
- `save_graphviz` diagnostic function gated under `#[cfg(test)]` (was `#[expect(dead_code)]`)
- Named constants: `NONCE_BYTES`, `MIN_CLIENT_NONCE_BYTES`, `POLY1305_TAG_BYTES`, `MIN_FRAME_BYTES` (btsp_negotiate), `NVIDIA_DEFAULT_WARP_SIZE` (compile)

#### Removed
- `RayIntersectionRegs` struct (unused after ray-query NotImplemented evolution)
- Hardcoded primal names from doc comments: `barraCuda`, `toadStool`, `bearDog`, `Songbird`, `sourDough`, `neuralSpring`, `wetSpring/rhizoCrypt`

#### Fixed
- Ray-query test assertions updated to expect `CompileError::NotImplemented`
- Clippy: `&mut self` → `&self` on ray-query functions (no longer mutating)
- Clippy: removed `feature = "diagnostics"` cfg condition (undeclared feature)

### Wave 113: riboCipher Signal Compliance (2026-06-15)

#### Added
- Bare `health` JSON-RPC method (guideStone HEALTH-01 schema: `{status, primal, version, uptime_s}`)
- `service::mark_startup()` uptime tracking via `OnceLock<Instant>`
- `RIBOCIPHER_PREFIX` constant (`[0xEC, 0x01]`) for ecosystem signal protocol

#### Fixed
- riboCipher signal acceptance: consume full 2-byte prefix on UDS and TCP sockets (was consuming only 1 byte, leaving `0x01` in stream → parse error)
- `health` added to `PUBLIC_METHODS` gate (probe passes without auth)

### Wave 109: Standard Primal Startup Envelope (2026-06-11)

### Wave 107: PRIMAL-SOCKET-CLEANUP (2026-06-10)

#### Fixed
- `default_tarpc_bind()` fallback: `std::env::temp_dir()` → `config::socket_base_dir()` (3-tier resolution)
- `unix_socket_path_for_base()` fallback: `std::env::temp_dir()` → `config::socket_base_dir()`
- Zero `/tmp` usage in any production socket path — enables `ProtectSystem=strict` systemd hardening

### Wave 101: Deep Debt — Server Lifecycle Extraction (2026-06-08)

#### Added
- `server_lifecycle.rs`: extracted `write_discovery_file`, `remove_discovery_file`, `write_pid_file`, `remove_pid_file`, `wait_for_shutdown_signal` from `main.rs`
- Named constants: `TCP_PEEK_TIMEOUT`, `DEFAULT_HEARTBEAT_INTERVAL_SECS`, `PCI_VENDOR_NVIDIA`, `PCI_VENDOR_AMD`, `INTEL_DEFAULT_WAVE_SIZE`, cost/latency hint constants

#### Changed
- `main.rs` reduced from 827 to 704 lines
- `naga` dependency hoisted to `[workspace.dependencies]`
- Eliminated duplication between per-crate naga version declarations

### Wave 100: Transport Evolution — TRANSPORT_ENDPOINT Injection (2026-06-08)

#### Added
- `ipc::transport` module: `TransportEndpoint` enum (Uds/Tcp/MeshRelay), `ResolvedBind` enum, `resolve_bind()` function
- Ecosystem wire-compatible `#[serde(tag = "transport")]` format — zero new deps
- `TRANSPORT_ENDPOINT` env var accepted at startup (launcher/Tower Atomic injection)
- 19 new transport tests (wire format, resolution, error paths)

#### Changed
- `cmd_server` uses `resolve_bind()` for dynamic transport setup based on env injection
- `log_composition_env()` now logs `TRANSPORT_ENDPOINT`

### Wave 99: capabilities.list IPC Compliance (2026-06-08)

#### Added
- `capabilities.list` alias in newline JSON-RPC dispatch (plural form probed by ecosystem)
- `capabilities.list` added to `SERVED_METHODS` and `capability_registry.toml`
- 2 new dispatch tests: `dispatch_capability_list_singular`, `dispatch_capabilities_list_plural_alias`

#### Fixed
- `default_unix_socket_path()` now delegates to `config::default_socket_path()` for canonical 3-tier resolution

### Wave 79: Headless Fix — Default Members (2026-06-05)

#### Fixed
- VPS deployment regression: `cargo build --release` no longer builds `tools/amd-isa-gen`
- Added `default-members` to workspace `Cargo.toml` excluding `tools/amd-isa-gen`
- Flaky `discover_returns_none_when_no_socket` test isolated via temp dir

#### Metrics
- 3304 tests, 0 failures, 0 clippy warnings

### Wave 78: Mesh Propagation & SPIR-V End-to-End Verification (2026-06-04)

#### Added
- `mesh_registration_payload_is_songbird_compatible` test: validates `capability.register` payload serialization, transport advertisement, SPIR-V metadata presence
- `discovery_peers_response_matches_shader_compile_schema` test: verifies peers see correct output_formats (spirv, native_binary), SPIR-V version list, provenance flag
- `test_spirv_end_to_end_compile_provenance_output` test: full pipeline (WGSL → native + SPIR-V → provenance → naga re-validation → entry point assertion)
- `spv-in` feature added to naga dev-dependency for SPIR-V roundtrip validation in tests

#### Changed
- Removed unused imports from `service/tests.rs` and `service/tests_serde.rs` (hygiene)

#### Metrics
- 3307 tests, 0 failures, 0 clippy warnings

### Wave 77: Deep Debt Sweep — Smart Refactoring & Full Audit (2026-06-03)

#### Changed
- `expr_eval.rs` (834L→340L): Extracted image/texture/surface evaluation into new `expr_image.rs` (492L) — cohesive PTX image load, sample, query, gather operations
- `math.rs` (809L→646L): Moved `Tanh`/`Sinh`/`Cosh` implementations into `math_ext_trig.rs` (428L→592L) where trig/hyperbolic ops belong
- Formatting normalized across workspace via `cargo fmt`

#### Audit Results (all clean)
- **Unsafe code**: All isolated to test files (env var mutation, Rust 1.85+), all with SAFETY docs + mutex serialization. All prod crates `#![forbid(unsafe_code)]`
- **External dependencies**: 100% pure Rust — zero C/C++, zero `*-sys`, zero openssl/ring/vendor SDKs
- **Hardcoded values**: All paths use 3-tier resolution (env override → XDG → fallback). Zero primal name coupling
- **Production mocks**: None — `coral-reef-stubs` is legitimate compiler IR, not a mock
- **NotImplemented stubs**: All are legitimate architecture boundaries (mesh/task shaders, hardware-specific PTX features) or defensive error paths

#### Metrics
- 3303 tests, 0 failures, 0 clippy warnings, 0 unsafe in production
- Zero production files over 800 lines (excluding tests and ISA-generated tables)

### Wave 76: SPIR-V Portable Output & Mesh Capability (2026-06-03)

#### Added
- `SpirVOptions` struct: configurable SPIR-V version targeting (`(1,3)`, `(1,5)`, `(1,6)`), `zero_init_workgroup_memory`, `force_loop_bounding`
- `CompileOptions.spirv` field for SPIR-V backend control
- `CompileWgslRequest.emit_spirv` — opt-in SPIR-V output alongside native binary
- `CompileWgslRequest.spirv_version` — target specific SPIR-V version `[major, minor]`
- Capability metadata now advertises `output_formats: ["native_binary", "spirv"]` and `spirv_output` details
- 3 provenance unit tests: `test_provenance_attached_on_with_provenance`, `test_provenance_serde_roundtrip`, `test_provenance_hash_deterministic`
- SPIR-V output validation tests: naga validates emitted SPIR-V, entry point preservation, version targeting, atomics, shared memory, complex control flow
- Service tests: `test_compile_wgsl_no_spirv_when_emit_false`, `test_compile_wgsl_spirv_version_targeting`

#### Changed
- `wgsl_to_spirv()` now respects `CompileOptions.spirv` for version/flags (was hardcoded defaults)
- `handle_compile_wgsl` SPIR-V emission is now conditional on `emit_spirv` request field (was always-on)
- Mesh capability readiness confirmed: Songbird propagation fixed upstream, `shader.compile` registers correctly

#### Metrics
- 3301 tests, 0 failures, 0 clippy warnings, 0 unsafe blocks

### Wave 74: Evolution Sweep — Composition, Coverage, Self-Knowledge (2026-06-03)

#### Added
- **3x3 matrix inverse** (`emit_inverse3x3`): Cofactor-based adjugate/det inverse for 3x3 matrices via PTX
- **`config::socket_base_dir()`**: Canonical 3-tier socket resolution — single source of truth
- **`config::default_socket_path()`**: Canonical primal socket path for bind + announce
- **`config::shutdown_timeout()`** / **`config::registry_timeout()`**: Env-configurable via `$CORALREEF_SHUTDOWN_TIMEOUT_SECS` / `$CORALREEF_REGISTRY_TIMEOUT_SECS`
- **`service::SERVED_METHODS`**: Single `pub const` eliminating duplication between capability.list and primal.announce

#### Fixed
- **Socket path divergence** (composition bug): ecosystem announced wrong path when `BIOMEOS_SOCKET_DIR` set — now both bind and announce use `config::default_socket_path()`
- **`ANNOUNCED_METHODS` duplication**: Removed from ecosystem.rs — now references `service::SERVED_METHODS`
- **AMD `tanh` error clarity**: Precise "should lower to Exp2+Rcp+FMul" (defensive guard)

#### Changed
- math_pack.rs refactored (904→662), service/tests.rs refactored (974→589)
- Ray query stub evolved (fail-dangerous → fail-safe)
- All ipc/btsp socket resolution delegates to `config::socket_base_dir()`
- `clippy::pedantic` + `clippy::nursery` pass clean

#### Metrics
- 3284 tests, 0 failures, 0 clippy warnings
- Zero unsafe, zero C deps, zero production unwrap()
- Socket path: single canonical resolution across all modules

### Wave 68: SM120 Barrier Fix, Sovereign SPIR-V, Math Pack/Unpack, Module Hardening (2026-06-02)

#### Added
- **Sovereign SPIR-V emission** (GAP-HS-124): `wgsl_to_spirv()` public API emits valid SPIR-V binary via `naga::back::spv::write_vec()`. `CompileResponse.spirv_binary: Option<Bytes>` populated for WGSL compile paths — toadStool can pass directly to `vkCreateShaderModule`
- **13 math pack/unpack builtins** (PTX SM100+): `Pack4x8unorm`, `Pack4x8snorm`, `Unpack4x8unorm`, `Unpack4x8snorm`, `Pack2x16float`, `Unpack2x16float`, `Pack2x16unorm`, `Pack2x16snorm`, `Unpack2x16unorm`, `Unpack2x16snorm`, `Transpose` (2x2/3x3/4x4), `Determinant` (2x2/3x3/4x4), `Inverse` (2x2)
- New module `crates/coral-reef/src/codegen/nv/ptx_emit/math_pack.rs` — dedicated PTX emission for data packing, matrix, and struct-returning math
- `resolve_entry_point()` hardened: explicit compute-stage enforcement, improved error messages with available entry point list
- 39 new tests: 11 math pack/unpack PTX, 5 module hardening, 3 SPIR-V emission, 2 service SPIR-V, 1 membar verification, + coverage improvements

#### Fixed
- **SM120 membar.sys barrier** (GAP-HS-115): PTX emitter now inserts `membar.sys` before `ret;`/`exit;` for SM120+ targets. SASS does this via `insert_exit_system_membar()` automatically but PTX does not — root cause of Blackwell zero readback in ReduceScalarPipeline
- **tarpc bincode serialization**: Removed `#[serde(skip_serializing_if)]` from `spirv_binary` field — bincode is positional and `skip_serializing_if` caused `UnexpectedEof` on deserialization

#### Changed
- `CompileResponse` gains `spirv_binary: Option<Bytes>` field (set to `None` for SPIR-V input and GEMM compiles)
- `eval_math()` catch-all now routes through `eval_math_pack()` before falling back to `NotImplemented`

#### Metrics
- 3284 tests, 0 failures, 0 clippy warnings, 0 unsafe
- coral-reef lib: 79.82% line coverage, 85.36% function coverage

#### FRAGOs
- `FRAGO_CORALREEF_SM120_BARRIER_FIX_WAVE68_JUN02_2026.md` — hotSpring: rebuild + re-test ReduceScalarPipeline on RTX 5060
- `FRAGO_CORALREEF_SPIRV_EMISSION_WAVE68_JUN02_2026.md` — hotSpring/toadStool: use `spirv_binary` for `vkCreateShaderModule`

---

### Wave 67b: hotSpring Gap Resolution — Arch Routing & Copy Prop Fix (2026-06-01)

#### Fixed
- **GAP-CR-001**: `resolve_arch()` — adapter-aware architecture inference. When callers pass an `AdapterDescriptor` without explicit arch, coralReef now infers the correct SM target from hardware identity (e.g. RTX 5060 → sm_120, RTX 4090 → sm_89). Response `arch` field now reflects effective target, not just the default
- **GAP-CR-002**: `opt_copy_prop` panic on multi-component SSA — assertion `entry_ssa.comps() == 1` changed to a guard (`continue` on multi-component sources). Fixes crash on `subgroupBallot` which returns `uvec4` (4 components)
- **GAP-CR-003 (documented)**: `pow(f64, f64)` is rejected by naga's WGSL parser per spec. IR-level f64 pow (via `OpF64Log2 + OpDMul + OpF64Exp2`) works through SPIR-V. Polyfill pattern: `exp2(y * log2(x))`. Test coverage added for both paths
