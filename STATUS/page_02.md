# STATUS — page 2 of 2

| Item | Status | Detail |
|------|--------|--------|
| `legalize.rs` smart refactor | ✅ | 772 LOC → `legalize/mod.rs` (engine + tests) + `legalize/helpers.rs` (LegalizeBuildHelpers trait + helpers); clean API/engine separation |
| `bytemuck::bytes_of` unsafe elimination | ✅ | `diag.rs` `from_raw_parts` → `bytemuck::bytes_of`; Pod+Zeroable derives on NouveauSubchan/NouveauChannelAlloc |
| `drm_ioctl_named` for new UAPI | ✅ | `new_uapi.rs` 4 wrappers switched from `drm_ioctl_typed` → `drm_ioctl_named` for informative error messages |
| 34 naga_translate unit tests | ✅ | exp/exp2/log/log2/pow, sinh/cosh/tanh/asinh/acosh/atanh, sqrt/inverseSqrt, ceil/round/trunc/fract, dot/cross/length/normalize/distance, countOneBits/reverseBits/firstLeadingBit/countLeadingZeros/firstTrailingBit, fma/sign/mix/step/smoothstep, min/max, local_invocation_id/workgroup_id/num_workgroups/local_invocation_index |
| SM89 DF64 validation tests | ✅ | 3 tests: Yukawa DF64, isolated transcendentals, Verlet integrator — Ada Lovelace sovereign path validation |
| 5 deformed HFB shaders absorbed | ✅ | hotSpring deformed Hamiltonian, wavefunction, density/energy, gradient, potentials — 9 passing, 1 ignored (RDNA2 encoding gap) |
| `quick-xml` 0.37→0.39 | ✅ | `amd-isa-gen` dependency updated, `unescape()→decode()` API migration |
| Test expansion | ✅ | 1562 → 1608 passing (+46), 54 → 55 ignored (+1 RDNA2 HO recurrence) |

### Iteration 35: FirmwareInventory + ioctl Evolution (Mar 11 2026)

| Item | Status | Detail |
|------|--------|--------|
| `FirmwareInventory` struct | ✅ | Structured probe for ACR/GR/SEC2/NVDEC/PMU/GSP firmware subsystems per GPU chip |
| `compute_viable()` | ✅ | Reports dispatch viability: requires GR + (PMU or GSP) |
| `compute_blockers()` | ✅ | Human-readable list of missing components blocking compute |
| `firmware_inventory()` re-exports | ✅ | `FirmwareInventory`, `FwStatus`, `firmware_inventory` accessible via `nv::ioctl` |
| `drm_ioctl_typed` eliminated | ✅ | All 7 call sites migrated to `drm_ioctl_named`; dead function removed |
| `drm_ioctl_named` migration | ✅ | `nouveau_channel_alloc/free`, `gem_new/info`, `pushbuf_submit`, `gem_cpu_prep`, `diag_channel_alloc` |
| 4 new tests | ✅ | `firmware_inventory_nonexistent_chip`, `firmware_inventory_compute_viable_logic`, `fw_status_is_present`, `firmware_check_returns_entries` (existing) |
| Test expansion | ✅ | 1608 → 1616 passing (+8), 55 ignored (unchanged) |
| Unsafe reduction | ✅ | 29 → 24 unsafe blocks (drm_ioctl_typed + bytemuck elimination) |

### Iteration 36: UVM Sovereign Compute Dispatch (Mar 11 2026)

| Item | Status | Detail |
|------|--------|--------|
| `docs/UVM_COMPUTE_DISPATCH.md` | ✅ | Architecture doc: RM hierarchy, dispatch pipeline, reusable components |
| `NV_ESC_RM_CONTROL` wrapper | ✅ | Generic `rm_control<T>()` for RM control calls on any object |
| GPU UUID query | ✅ | `query_gpu_uuid()` via `NV2080_CTRL_CMD_GPU_GET_GID_INFO` |
| `register_gpu_with_uvm()` | ✅ | Chains UUID query → `UVM_REGISTER_GPU` |
| `alloc_vaspace()` | ✅ | `FERMI_VASPACE_A` (0x90F1) GPU virtual address space |
| `alloc_channel_group()` | ✅ | `KEPLER_CHANNEL_GROUP_A` (0xA06C) TSG |
| `alloc_system_memory()` | ✅ | `NV01_MEMORY_SYSTEM` (0x3E) RM memory allocation |
| `alloc_gpfifo_channel()` | ✅ | `VOLTA_CHANNEL_GPFIFO_A` / `AMPERE_CHANNEL_GPFIFO_A` |
| `alloc_compute_engine()` | ✅ | `VOLTA_COMPUTE_A` / `AMPERE_COMPUTE_A` bind to channel |
| `NvUvmComputeDevice` | ✅ | Full `ComputeDevice` impl: alloc/free/upload/readback/dispatch/sync |
| `coral-gpu` UVM wiring | ✅ | `nvidia-drm` auto-tries UVM before DRM-only fallback |
| `rm_alloc_typed<T>()` | ✅ | Generic RM_ALLOC helper eliminates per-class boilerplate |
| `rm_alloc_simple()` | ✅ | Parameterless RM_ALLOC for class-only objects (compute engine) |
| `NvChannelAllocParams` | ✅ | Full `NV_CHANNEL_ALLOC_PARAMS` #[repr(C)] (NV_MAX_SUBDEVICES=8) |
| `NvVaspaceAllocParams` | ✅ | VA space alloc struct |
| `NvChannelGroupAllocParams` | ✅ | Channel group alloc struct |
| `NvMemoryAllocParams` | ✅ | System memory alloc struct |
| `UvmMapExternalAllocParams` | ✅ | UVM_MAP_EXTERNAL_ALLOCATION struct |
| Hardware tests | ✅ | 7 new `#[ignore]` tests: register_gpu, vaspace, channel, compute_bind, device_open, alloc_free |
| Size assertions | ✅ | `NvRmControlParams` (32B), `Nv2080GpuGetGidInfoParams` (268B), `NvMemoryDescParams` (24B) |
| Clippy clean | ✅ | Zero warnings on coral-driver + coral-gpu |
| Workspace green | ✅ | All tests pass (1616+ passing, 0 failed) |

### Iteration 37: Gap Closure + Deep Debt Evolution (Mar 12 2026)

| Item | Status | Detail |
|------|--------|--------|
| `bytemuck::Zeroable` unsafe elimination | ✅ | 5 UVM structs: `NvMemoryDescParams`, `NvChannelAllocParams`, `NvMemoryAllocParams`, `UvmGpuMappingAttributes`, `UvmMapExternalAllocParams` — `unsafe { std::mem::zeroed() }` → safe `Self::zeroed()` |
| PCI vendor constants centralized | ✅ | `PCI_VENDOR_NVIDIA` (0x10DE), `PCI_VENDOR_AMD` (0x1002), `PCI_VENDOR_INTEL` (0x8086) in `nv/identity.rs` |
| AMD architecture detection | ✅ | `GpuIdentity::amd_arch()` — PCI device ID → architecture string (gfx9/rdna1/rdna2/rdna3) |
| `raw_nv_ioctl` helper extraction | ✅ | Repeated unsafe ioctl pattern in `rm_client.rs` → single reusable helper |
| Compute class constant unification | ✅ | `pushbuf.rs` re-exports from `uvm/mod.rs` — single source of truth |
| `NV_STATUS` code documentation | ✅ | Error constants refactored into `nv_status` module with per-constant doc comments |
| `uvm.rs` smart refactor | ✅ | 727 LOC monolith → `uvm/mod.rs` (897) + `uvm/structs.rs` (592) + `uvm/rm_client.rs` (987) |
| GPFIFO submission + USERD doorbell | ✅ | `submit_gpfifo()` writes GPFIFO entry + updates GP_PUT doorbell register via CPU-mapped USERD |
| GPFIFO completion polling | ✅ | `poll_gpfifo_completion()` polls GP_GET from USERD until catch-up or timeout |
| `NvUvmComputeDevice` dispatch complete | ✅ | Full pipeline: upload shader → build QMD (v2.1/v3.0 by GpuGen) → upload QMD → construct PushBuf → submit GPFIFO → doorbell |
| `NvDrmDevice` stub → delegator | ✅ | Now holds `Option<NvUvmComputeDevice>`, delegates all `ComputeDevice` ops to UVM backend |
| `KernelCacheEntry` serialization API | ✅ | `serde`-derived struct for on-disk kernel caching; `to_cache_entry()` / `from_cache_entry()` |
| `GpuContext::dispatch_precompiled()` | ✅ | Dispatch raw binary with explicit metadata (gpr_count, shared_mem, workgroup) |
| `GpuTarget::arch_name()` | ✅ | Canonical string identifier per architecture (e.g., `"sm86"`, `"rdna2"`) for cache keys |
| Capability-based discovery evolution | ✅ | `discovery.rs` uses `probe_gpu_identity()` + `amd_arch()` for dynamic AMD detection |
| Test expansion | ✅ | 1635 passing (+19), 63 ignored (+8 new hardware-gated) |

### Iteration 38: Deep Debt Solutions + Idiomatic Evolution (Mar 12 2026)

| Item | Status | Detail |
|------|--------|--------|
| `cargo fmt` drift fixed | ✅ | ~10 files with formatting drift resolved |
| Clippy evolution (6 fixes) | ✅ | `map_external_allocation` → `ExternalMapping` struct, `on_alloc` → `RmAllocEvent` struct, `dispatch_precompiled` → accepts `KernelCacheEntry`, 2× redundant closure → method refs, collapsible if → let-chain |
| Intra-doc links fixed | ✅ | 4 broken links: `RmObserver`, `register_gpu_with_uvm`, `GpuKnowledge`, `RmClient` |
| `naga_translate_tests.rs` smart refactor | ✅ | 1486 LOC → 3 domain files: `tests_parse_translate.rs` (568) + `tests_math_coverage.rs` (651) + `tests_interpolation_builtins.rs` (288) |
| `rm_client.rs` smart refactor | ✅ | 1031 LOC → 997 production + `rm_client_tests.rs` (271) + `rm_status_name` → `nv_status::status_name` |
| `op_conv.rs` test extraction | ✅ | 1047 LOC → 796 production + `op_conv_tests.rs` (224) |
| `// SAFETY:` comment added | ✅ | `uvm/mod.rs` test unsafe block documented |
| Zero-copy evolution | ✅ | `primal-rpc-client` roundtrip: `Vec<u8>` → `bytes::Bytes` |
| Coverage expansion (+22 tests) | ✅ | 15 new `unix_jsonrpc` tests (dispatch, make_response, error paths), 7 new `op_conv` tests (PrmtSelByte, OpF2F, OpPrmt, Foldable, DisplayOp) |
| File size compliance | ✅ | Zero files over 1000 LOC (3 violations resolved) |
| Test expansion | ✅ | 1657 passing (+22), 63 ignored (stable) |

### Iteration 39: FECS GR Context + UVM Alignment + Safe Evolution (Mar 12 2026)

| Item | Status | Detail |
|------|--------|--------|
| FECS GR context init (Gap 3) | ✅ | `sw_ctx.bin` content stored in `GrFirmwareBlobs` (was discarded), `PushBuf::gr_context_init()` builds FECS method submission, `NvDevice::open_from_drm()` submits GR init before first dispatch |
| UVM CBUF descriptor alignment (Gap 2) | ✅ | UVM dispatch evolved from direct CBUF binding to descriptor-table-in-CBUF-0 model — matches nouveau path and compiler codegen (`c[0][binding * 8]`) |
| hotSpring dispatch fixes absorbed | ✅ | Commit `a691023` verified (QMD fields, CBUF descriptors, syncobj sync), `NvUvmComputeDevice` re-exported |
| Unsafe evolution | ✅ | 4 missing `// SAFETY:` comments added (syncobj_create/destroy/wait, exec_submit_with_signal), Send/Sync impl documented, `copy_nonoverlapping` → safe `slice::copy_from_slice` |
| Hardcoding evolution | ✅ | AMD VA base/stride extracted to named constants (`AMD_USER_VA_BASE`, `AMD_VA_STRIDE`), zero cross-primal references in production code |
| Formatting drift fixed | ✅ | `cargo fmt` applied post-rebase (2 files) |
| Dead code fix | ✅ | `open_nv_sm70` annotated with `#[expect(dead_code)]`, `hw_nv_nouveau.rs` |
| Test coverage (+10 tests) | ✅ | `legacy_parse_retains_ctx_data`, `missing_ctx_produces_empty`, `gr_context_init_structure`, `gr_context_init_empty_methods`, `sm_to_chip_mapping`, `compute_class_selection`, `gpfifo_entry_encoding`, `gpfifo_entry_zero_length`, `gpu_gen_sm_roundtrip` |
| File size compliance | ✅ | All files under 1000 LOC (largest: `rm_client.rs` at 997) |
| Test expansion | ✅ | 1667 passing (+10), 64 ignored |

### Iteration 40: BAR0 Absorption + Deep Debt Evolution + Error Recovery (Mar 12 2026)

| Item | Status | Detail |
|------|--------|--------|
| BAR0 breakthrough absorbed | ✅ | Team commits `23ed6f8`, `e160d89`, `996b7c1` — sovereign BAR0 MMIO GR init, address-aware firmware split, phased device open (BAR0 → VM_INIT → CHANNEL_ALLOC → FECS) |
| BUG: `sm_version()` fix | ✅ | Was deriving SM from `compute_class` match (wrong for Turing/Ampere) — now returns stored `sm_version` field |
| BUG: `pushbuf::class` portability | ✅ | Was unconditionally importing from `uvm` module (breaks nouveau-only builds) — now imports from `ioctl` constants |
| Hardcoding evolution (nv/mod.rs) | ✅ | Sync timeout → `SYNCOBJ_TIMEOUT_NS`, page mask → `GPU_PAGE_MASK`, local mem window → `LOCAL_MEM_WINDOW_VOLTA` / `LOCAL_MEM_WINDOW_LEGACY`, syncobj deadline → `syncobj_deadline()` helper |
| Hardcoding evolution (pushbuf.rs) | ✅ | Cache invalidation → `method::INVALIDATE_INSTR_AND_DATA`, pushbuf capacity → `DEFAULT_PUSHBUF_WORDS` |
| Hardcoding evolution (coral-gpu) | ✅ | SM fallbacks → `DEFAULT_NV_SM` / `DEFAULT_NV_SM_NOUVEAU`, FNV hash → `FNV1A_OFFSET_BASIS` / `FNV1A_PRIME` with documentation |
| Chip mapping dedup | ✅ | `run_open_diagnostics` now uses `sm_to_chip()` instead of duplicated match |
| Error logging improved | ✅ | `try_fecs_channel_init` now logs firmware parse errors instead of silent discard |
| Gap 6: Error recovery | ✅ | Dispatch refactored to `dispatch_inner` pattern — temp buffers freed on error instead of leaking |
| Method address validation | ✅ | `gr_context_init` adds `debug_assert!(addr <= 0x7FFC)` for push buffer encoding limit |
| Doc warning fixed | ✅ | `bar0.rs` module doc link to private `firmware_parser` → plain text reference |
| Dead code fix (re-applied) | ✅ | Team's commits overwrote our `#[expect(dead_code)]` — re-applied |
| Quality gates | ✅ | Zero clippy warnings, zero fmt drift, zero doc warnings |
| Test expansion | ✅ | 1669 passing (+2), 64 ignored |

### Iteration 41: VFIO Sovereign GPU Dispatch (Mar 12 2026)

| Item | Status | Detail |
|------|--------|--------|
| VFIO core module | ✅ | `coral-driver/src/vfio/` — types, ioctls, DMA buffer, VfioDevice (container/group/device fd, BAR mapping) |
| NvVfioComputeDevice | ✅ | `nv/vfio_compute.rs` — full `ComputeDevice` impl: alloc/free/upload/readback/dispatch/sync via VFIO BAR0 + DMA |
| GPFIFO direct dispatch | ✅ | DMA-backed GPFIFO ring + USERD doorbell via BAR0, pushbuf + QMD reuse from existing builders |
| Feature gate | ✅ | `--features vfio` on both `coral-driver` and `coral-gpu`, zero impact on default builds |
| DriverPreference updated | ✅ | `vfio` > `nouveau` > `amdgpu` > `nvidia-drm` in sovereign mode |
| VFIO GPU discovery | ✅ | Scans `/sys/bus/pci/drivers/vfio-pci/` for NVIDIA vendor ID, auto-detects SM from PCI device ID |
| from_descriptor support | ✅ | `("nvidia", Some("vfio"))` path in `GpuContext::from_descriptor_with_path` |
| 35 new tests | ✅ | 27 unit tests (types, DMA, ioctl layout) + 8 integration tests (GPFIFO encoding, constants, device open) |
| 5 HW integration tests | ✅ | Ignored by default, require `CORALREEF_VFIO_BDF` env var + VFIO-bound GPU |
| wateringHole handoff | ✅ | toadStool hardware contract: VFIO bind, IOMMU, permissions, eventfd |

### Iteration 42: VFIO Sync + barraCuda API (Mar 12 2026)

| Item | Status | Detail |
|------|--------|--------|
| VFIO sync() — GPFIFO GP_GET polling | ✅ | `poll_gpfifo_completion()` reads GP_GET from USERD DMA page via volatile read, spin-loop + 5s timeout — matches UVM path pattern exactly |
| USERD GP_PUT write in submit | ✅ | `submit_pushbuf()` now writes GP_PUT to USERD DMA page before BAR0 doorbell — GPU can track put pointer |
| USERD module constants | ✅ | `userd::GP_PUT_OFFSET` (0x00) and `userd::GP_GET_OFFSET` (0x04) — named constants replace magic offsets |
| `GpuContext::from_vfio(bdf)` | ✅ | Public convenience API: auto-detects SM from sysfs, opens VFIO device — unblocks barraCuda `CoralReefDevice::from_vfio_device()` |
| `GpuContext::from_vfio_with_sm(bdf, sm)` | ✅ | Explicit SM override for testing or when sysfs unavailable |
| Sync/poll constants | ✅ | `SYNC_TIMEOUT` (5s) and `POLL_INTERVAL` (10µs) — extracted from inline values |
| `#[expect(dead_code)]` cleanup | ✅ | Removed stale `dead_code` annotation from `userd` field (now actively used by sync) |
| All tests pass | ✅ | 1669 default + 35 VFIO, 0 failed, 64+5 ignored |

### Iteration 45: Deep Audit + Refactor + Coverage Expansion (Mar 14 2026)

| Item | Status | Detail |
|------|--------|--------|
| Full codebase audit | ✅ | specs, wateringHole standards (UniBin, ecoBin, genomeBin, IPC protocol, semantic naming), sovereignty, AGPL3 |
| `vfio/channel.rs` smart refactor | ✅ | 2894 LOC → 5 modules (`mod.rs` 269, `registers.rs` 187, `page_tables.rs` 334, `pfifo.rs` 236, `diagnostic.rs` 1988) — production files under 1000 LOC |
| `eprintln!` → `tracing` migration | ✅ | `pfifo.rs`, `mod.rs`, `vfio_compute.rs`, `device.rs` — structured logging in production; `eprintln!` retained in `diagnostic.rs` for HW debugging |
| IPC chaos/fault tests | ✅ | 6 new tests in `tests_chaos.rs`: concurrent JSON-RPC, malformed requests, rapid connect/disconnect, oversized payloads, concurrent tarpc, invalid methods |
| coralreef-core unit tests | ✅ | New tests for config (error variants, display, defaults), health (display, clone), lifecycle (display, error), capability (display, error) |
| coral-driver unit tests | ✅ | 30+ new tests: error variants/display, QMD encoding, pushbuf, PM4, identity parsing, knowledge base queries |
| Doctest fixes | ✅ | 5 ignored doctests fixed: `coral-gpu`, `coral-reef`, `coral-reef-isa` → `no_run`; `nak-ir-proc` → `text` |
| Unsafe evolution | ✅ | `// SAFETY:` comments on all unsafe blocks (`bar0.rs`, `new_uapi.rs`, `rm_client.rs`), mmap null check, `debug_assert!` → `assert!` for DMA slices |
| Clippy pedantic | ✅ | `map_unwrap_or` → `map_or` (3 sites), `identity_op` resolved, `cast_possible_truncation` with `#[expect]` |
| Test expansion | ✅ | 1721 passing (+52), 0 failed, 61 ignored (−13 from fixed doctests + test consolidation) |
| Coverage | ✅ | 65.74% line, 73.48% function (up from 64%) |

### Iteration 74: Deep Debt Execution — Lint Evolution + Coverage + Refactoring (Apr 4, 2026)

| Item | Status | Detail |
|------|--------|--------|
| `.cargo/config.toml` build optimization | ✅ | LTO=thin, codegen-units=1, strip=symbols (release); split-debuginfo (dev) |
| coral-gpu workspace lint inheritance | ✅ | `[lints] workspace = true` + all 33 pedantic/nursery findings fixed |
| `#[allow]` → `#[expect]` evolution | ✅ | coral-ember error.rs, SAFETY comment on vfio ioctl gap |
| ORC license component | ✅ | LICENSE-ORC added, LICENSE updated with scyBorg trio section |
| Unsafe code evolution | ✅ | `DmaBufferBytes` abstraction, Send/Sync type docs on 6 types, SAFETY audit (3 gaps fixed) |
| Smart refactoring | ✅ | `pci_discovery.rs` (966→7 files), `uvm_compute.rs` (969→5 files) — cohesive submodules |
| Hardcoding evolution | ✅ | `CORALREEF_EMBER_TCP_HOST`, `CORALREEF_NEWLINE_TCP_HOST` env overrides |
| Coverage expansion | ✅ | +89 tests: coral-driver (gsp, linux_paths, identity, qmd + 3 integration), coral-glowplug (error, sec2_bridge), coral-ember (handlers_journal, error), doctests (4 crates) |
| External dependency analysis | ✅ | cudarc only C/FFI (optional), libc via tokio tracked, deny.toml sound |
| Clone reduction analysis | ✅ | SSARef has Box variant (not Copy) — clones structurally required; arena/interning for future |
| Debris cleanup | ✅ | tests.rs.bak removed, stale doc references updated |
| Test expansion | ✅ | 4318 → 4407 passing (+89), 153 ignored (stable) |

### Iteration 44: USERD_TARGET + INST_TARGET Runlist Fix (Mar 13 2026)

| Item | Status | Detail |
|------|--------|--------|
| USERD_TARGET in runlist DW0 | ✅ | Bits [3:2] = SYS_MEM_COHERENT (2) — tells PBDMA where to read the USERD page. Was 0 (VRAM), causing PBDMA to never see host GP_PUT writes |
| INST_TARGET in runlist DW2 | ✅ | Bits [5:4] = SYS_MEM_NCOH (3) — tells PBDMA where the instance block lives. Was missing |
| TARGET_SYS_MEM_NCOH constant | ✅ | Value 3 for PCCSR/PFIFO/Runlist encoding (distinct from PBDMA encoding) |
| pfifo::RUNLIST_BASE/RUNLIST wired | ✅ | Replaced literal 0x2270/0x2274 with named constants |
| Clippy warnings resolved | ✅ | identity_op in device.rs, assertions_on_constants in tests |
| Formatting drift fixed | ✅ | `cargo fmt` applied across ioctl, qmd, vfio_compute, channel, device |
| 2 new runlist encoding tests | ✅ | DW0 USERD_TARGET encoding, DW2 INST_TARGET encoding (replaces 1 old test) |
| All tests pass | ✅ | 1669 default + 48 VFIO, 0 failed, 66+8 ignored |

### Iteration 43: PFIFO Channel Init + Cross-Primal Rewire (Mar 13 2026)

| Item | Status | Detail |
|------|--------|--------|
| PFIFO channel creation via BAR0 | ✅ | `vfio/channel.rs` — full Volta PFIFO channel init: RAMFC population (GPFIFO base, USERD, signature, engine config), instance block with V2 MMU page tables, TSG+channel runlist, PCCSR channel bind/enable, PFIFO runlist submission |
| V2 MMU page tables (5-level) | ✅ | Identity-mapped PD3→PD2→PD1→PD0→PT covering 2 MiB IOVA range; PDE/PTE encoding per NVIDIA `dev_ram.ref.txt`; SYS_MEM_COHERENT aperture for VFIO DMA buffers |
| RAMUSERD offset correction | ✅ | GP_GET at 0x88 (dword 34), GP_PUT at 0x8C (dword 35) — corrected from incorrect 0x00/0x04 offsets per NVIDIA `dev_ram.ref.txt` Volta RAMUSERD specification |
| USERMODE doorbell | ✅ | NV_USERMODE_NOTIFY_CHANNEL_PENDING at BAR0 + 0x810090 — writes channel ID (replaces incorrect BAR0 + 0x0090 GP_PUT write); per NVIDIA `dev_usermode.ref.txt` |
| Subcontext PDB setup | ✅ | SC_PDB_VALID(0) + SC_PAGE_DIR_BASE(0) populated — FECS compute subcontext 0 active |
| toadStool S150-S152 acknowledged | ✅ | All 12 software gaps resolved (dispatch pipeline, VFIO bind/unbind, thermal safety, cross-gate pooling, mock hardware for CI) |
| barraCuda VFIO-primary acknowledged | ✅ | `dispatch_binary`/`dispatch_kernel` wired, Gap 1 (coral cache→dispatch) closed, `from_vfio_device` can use `GpuContext::from_vfio()` once PFIFO channel works on HW |
| VFIO HW validation results absorbed | ✅ | 6/7 tests pass on biomeGate Titan V; `vfio_dispatch_nop_shader` FenceTimeout → root cause: missing PFIFO channel (now implemented) |
| 12 new channel unit tests | ✅ | PDE/PTE encoding, PCCSR/PFIFO register offsets, IOVA layout validation, RAMUSERD offsets, runlist base encoding |
| All tests pass | ✅ | 1693 default + 47 VFIO, 0 failed, 71 ignored |

### Pure Rust Sovereign Stack — Dependency Tracking

| Component | Status | Detail |
|-----------|--------|--------|
| `rustix` backend | `linux_raw` | Confirmed: depends on `linux-raw-sys`, zero `libc` |
| `ring` | **Eliminated** | `jsonrpsee` fully removed (Iter 83); `primal-rpc-client` pure Rust for tests + production |
| `jsonrpsee` | **Eliminated** | Iter 83: replaced with pure `serde_json` NDJSON dispatch (ecosystem standard) |
| `async-trait` | **Eliminated** | Was transitive via `jsonrpsee`; removed with it |
| `libc` (transitive) | Tracked | `tokio`→`mio`→`libc` (mio#1735), `socket2`→`libc`, `signal-hook-registry`→`libc`, `getrandom`→`libc`. Both coexist: Tokio uses mio (libc), coral-driver/ember/glowplug use rustix directly (linux_raw) |
| `libc` canary | Tracked | `libc` is transitive only — zero direct imports in coralReef. mio#1735 (rustix migration) DECLINED upstream; permanent coexistence documented |
| Our code → `libc` | **Zero** | No workspace crate has direct `libc` dependency |

### Phase 10 Remaining / Phase 11 Roadmap

| Task | Priority | Detail |
|------|----------|--------|
| Nouveau UAPI E2E validation | **P0** | Pipeline fully wired: `VM_INIT → CHANNEL_ALLOC → VM_BIND → EXEC` auto-detected in `NvDevice::open_from_drm`. Needs hotSpring hardware validation on Titan V (GV100 kernel 6.17) |
| UVM GPFIFO + dispatch validation | **P0** | Full dispatch pipeline implemented (GPFIFO submission + USERD doorbell + completion polling) — needs RTX 5060 hardware validation (RTX 3090 decommissioned) |
| Hardware validation (AMD) | ✅ | **E2E verified** — RX 6950 XT, WGSL compile + dispatch + readback |
| Hardware validation (NVIDIA nouveau) | P1 | Titan V: UAPI migration unblocks dispatch. hotSpring Exp 051: 16/16 firmware present, NVK Vulkan works, legacy UAPI EINVAL on all channel classes |
| Hardware validation (NVIDIA nvidia-drm) | P1 | RTX 5060 (SM89): Full UVM dispatch pipeline implemented — `NvDrmDevice` delegates to `NvUvmComputeDevice`. Needs on-site hardware validation (RTX 3090 decommissioned) |
| Intel backend | P3 | Placeholder |

## Checks

| Check | Status |
|-------|--------|
| `cargo check --workspace` | PASS |
| `cargo test --workspace` | PASS (3967 total: 3963 passing, 0 failed, 4 ignored hardware-gated) |
| `cargo llvm-cov` | ~84% line coverage |
| `cargo clippy --all-features -- -D warnings` | PASS (0 warnings) |
| `cargo fmt --check` | PASS |
| `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps` | PASS (0 warnings) |

## Hardware — On-Site (ironGate)

| GPU | Architecture | f64 | VRAM | Role |
|-----|-------------|-----|------|------|
| NVIDIA RTX 5070 | Blackwell SM120 (GB20x) | 1/64 | 12 GB | GPU compute (ironGate) |

## Spring Absorption

| Pattern | Source | Applied |
|---------|--------|---------|
| BTreeMap for deterministic serialization | groundSpring V73 | health.rs |
| Silent-default audit | groundSpring V76 | program.rs |
| Cross-spring provenance doc-comments | CROSS_SPRING_SHADER_EVOLUTION | lower_f64/ |
| Unsafe code eliminated | groundSpring CONTRIBUTING | builder/mod.rs |
| Capability-based discovery | groundSpring CAPABILITY_SURFACE | capability.rs |
| No hardcoded primal names | groundSpring primal isolation | workspace-wide |
| Result propagation | groundSpring error handling | pipeline |
| Three-tier precision (f32/DF64/f64) | barraCuda Fp64Strategy | gpu_arch.rs |
| 13-tier tolerance constants | groundSpring V73 | tol.rs |
| WGSL shader corpus (cross-spring) | 6 springs (93 shaders, 84 compiling SM70) | `tests/fixtures/wgsl/corpus/` |
| GLSL compute frontend | naga `glsl-in` feature | `compile_glsl()` public API, 5 GLSL fixtures |
| SPIR-V roundtrip testing | naga `spv-out` → `compile()` | 10 roundtrip tests (10 passing, 0 ignored) |
| FMA control / NoContraction | wateringHole NUMERICAL_STABILITY_PLAN | FmaPolicy |
| Safe syscalls via libc | groundSpring CONTRIBUTING | drm.rs, gem.rs |
| `Cow<'static, str>` error fields | Rust idiom: zero-alloc static paths | DriverError, CompileError, GpuError, PrimalError |
| `#[expect]` with reasons | Rust 2024 idiom | workspace-wide (replaces `#[allow]`) |
| `FxHashMap` in hot paths | Performance internalization | naga_translate/func.rs, func_ops.rs |
| Sealed FFI boundary | wateringHole sovereignty | `drm_ioctl_named` pub(crate) (sole wrapper), `BufferHandle` pub(crate) |
| `shader.compile.*` semantic naming | wateringHole PRIMAL_IPC_PROTOCOL | JSON-RPC + tarpc |
| Differentiated IPC error codes | wateringHole PRIMAL_IPC_PROTOCOL | jsonrpc.rs |
| `#[deny(unsafe_code)]` safety boundary | Rust best practice | 8/9 crates (all except coral-driver) |
| Ioctl struct layout tests | Kernel ABI correctness | 14 tests in amd/ioctl.rs |
| Constructor-validated invariants | Rust defensive programming | ShaderModelInfo::new asserts sm >= 20 |
| Configurable debug paths | wateringHole agnostic config | CORAL_DEP_GRAPH_PATH env var |
| Domain-based module split | Smart refactoring principle | cfg.rs → cfg/{mod,dom}.rs |
| `TypedBitField<OFFSET, WIDTH>` | Compile-time bit field safety | coral-reef-bitview |
| `InstrBuilder<N>` | Fixed-size instruction word builder | coral-reef-bitview |
| `derive(Encode)` proc-macro | `#[enc(offset, width)]` → `encode()` method | nak-ir-proc |
| AMD full IR encoding | FLAT memory, control flow, comparisons, int, type conv, sys values | codegen/amd/ |
| `wave_size()` + `total_reg_file()` | ShaderModel vendor-agnostic occupancy | ir/shader_info.rs |
| Nouveau full DRM | Channel, GEM, pushbuf, QMD dispatch | coral-driver/nv/ |
| coral-gpu auto-detect | DRM render node probing → vendor device | coral-gpu/src/lib.rs |
| groundSpring V95 push buffer fix | `mthd_incr` field order fix → pushbuf.rs | coral-driver/nv/pushbuf.rs |
| groundSpring V95 NVIF constants | ROUTE/OWNER alignment to Mesa nvif/ioctl.h | coral-driver/nv/ioctl.rs |
| groundSpring V95 QMD CBUF wiring | Full 64-word QMD v2.1/v3.0 with binding layout | coral-driver/nv/qmd.rs |
| groundSpring V95 fence sync | gem_cpu_prep for GPU idle wait | coral-driver/nv/ioctl.rs |
| `compile_wgsl_full` API | Returns CompiledBinary with GPR/shared/barrier metadata | coral-reef/src/lib.rs |
| `bytemuck` safe transmutation | Replaces unsafe u32→u8 casts | coral-driver/{amd,nv} |
| FxHashMap in CFG | Hot-path optimization | coral-reef-stubs/cfg |
| Consolidated ioctl unsafe surface | Safe wrapper pattern: `amd_ioctl` + `amd_ioctl_read` | amd/ioctl.rs |
| Dead variant removal | `DriverError::Unsupported` unused in production | error.rs |
| `#[expect]` with reasons (round 2) | Rust 2024 idiom: 9 more `#[allow]` migrated | workspace-wide |
| Cross-spring corpus expansion | +2 hotSpring MD shaders (VACF dot, Verlet copy) | tests/fixtures/wgsl/ |
| `Fp64Strategy` enum | Three-tier precision strategy in CompileOptions | lib.rs |
| Built-in df64 preamble | Dekker/Knuth pair arithmetic auto-prepended | df64_preamble.wgsl |
| `prepare_wgsl()` preprocessing | Auto df64 preamble + `enable f64;` stripping | lib.rs |
| kl_divergence reserved keyword fix | `shared` → `wg_scratch` | kl_divergence_f64.wgsl |
| Statement::Switch lowering | Chain-of-comparisons IR lowering | naga_translate/func_control.rs |
| NV MappedRegion RAII | Unsafe reduction: safe slice access + Drop | nv/ioctl.rs, nv/mod.rs |
| clock_monotonic_ns consolidation | Single-site unsafe for absolute timestamps | amd/ioctl.rs |
| Diagnostic panic messages | 14 lower_copy_swap panics with src/dst context | lower_copy_swap.rs |
| AMD safe slices | `ptr::copy_nonoverlapping` → `copy_from_slice` via MappedRegion | amd/gem.rs |
| Typed DRM wrappers | `gem_close()`, `drm_version()` eliminate call-site unsafe | drm.rs |
| Inline var pre-allocation | Callee locals pre-allocated in `inline_call` | func_ops.rs |
| SSA dominance repair | `fix_entry_live_in` + `repair_ssa` for builder violations | repair_ssa.rs, pipeline.rs |

---

*Grade scale: A (production) → F (not started)*
