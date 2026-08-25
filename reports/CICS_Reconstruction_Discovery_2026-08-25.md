# CICS Reconstruction Discovery — 2026-08-25

Status: **PHASE 1 DISCOVERY COMPLETE / RECONSTRUCTION NOT PERFORMED**

Logical project: **CICS — Chat Intelligence & Continuity System**
Canonical GitHub repository: `blainesmith33/chat_intelligence_and_continuity_system`
Intended eventual local path: `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/chat_intelligence_and_continuity_system/`

The intended path was absent before and after this pass. No CICS Git repository was initialized or attached; no implementation content was copied, moved, renamed, deleted, committed, or published.

## Executive conclusion

There is enough evidence to authorize a separate reconstruction phase, but no existing tree is a safe whole-tree base. The recommendation is **D — construct a new clean tree from multiple sources**.

The recovered implementation has three complementary lineages: 20 unique project-source files in the `cics` artifact workflow plus its alternate historical parser, 19 unique project-tooling files across the retrieval/corpus-control scripts and launcher, and 14 unique direct documentation/config/schema/test-candidate hashes (33 non-source hashes when tooling is included). Nine additional unique CICS raw governance/architecture chat records are authoritative historical evidence but are not direct Git publication candidates.

Corpora, chunks, embeddings, Qdrant data, checkpoints, logs, virtual environments, source snapshots, and acquired repositories must remain outside Git. `rag-data` is Engineering RAG-owned on current evidence and must not be reassigned to CICS.

## Scope and method

- Read-only evidence roots:
  - `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/`
  - `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/rag-data/`
- Authorized write target: Project_Cleanup reports and compact manifests only.
- Ordinary files in the four principal trees were deterministically ordered and SHA-256 hashed, except content inside detected nested Git worktrees. Those worktrees were represented by Git identity/status records to avoid redundant hashing.
- Status inspection used `GIT_OPTIONAL_LOCKS=0`/`git --no-optional-locks` so imported indexes were not refreshed.
- Full manifests are local, deterministic `gzip` streams with timestamp zero. `gzip -t` and independent SHA-256 recomputation passed for all four.

## Preflight

### Filesystems and capacity

| Evidence area | Filesystem | Total bytes | Used bytes | Available bytes | Use |
|---|---:|---:|---:|---:|---:|
| Root A (`/home`) | ext4 | 1,982,522,322,944 | 966,448,001,024 | 1,016,057,544,704 | 49% |
| Root B / Project_Cleanup (`/dev/sdb1`) | ext4 | 502,921,060,352 | 184,354,594,816 | 292,944,248,832 | 39% |

The four Root A principal trees were readable. The imported Root A evidence was effectively non-writable to the current process: 54,064 nodes in `cics`, 788,328 in `cics_v2`, 302,450 in `rag_project/cics`, and 55,119 in `rag_sources` evaluated non-writable. This protects the evidence but means Phase 2 must reconstruct into the separate canonical storage volume.

Two `cics_v2` Helm test-fixture symlinks are broken by design (`invalid-symlink` and a Windows absolute target). They do not represent missing CICS dependencies. Four `rag_project/cics` symlinks are virtual-environment Python/lib links. The other `cics_v2` symlinks occur in third-party source snapshots.

No principal tree has a project-level `.git`. Fourteen nested markers are invalid/incomplete imported Git markers; they are listed in the compact nested-Git manifest. No invalid marker is evidence of a user-owned CICS repository.

## CICS-bearing paths found

Thirteen top-level or supplemental CICS-bearing path records were established by names plus project content/path references. Nested subfamilies are itemized in the disposition CSV.

| # | Exact path | Preliminary relationship | Evidence |
|---:|---|---|---|
| 1 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/CICS/` | CICS_CORE_CANDIDATE | CICS query launcher invoking the chat retrieval script |
| 2 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/cics/` | CICS_CORE_CANDIDATE | artifact lifecycle modules, policies, imports, corpus, and Qdrant state |
| 3 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/cics_v2/` | CICS_CORPUS | 27.73 GB expanded technical corpus; no top-level source implementation |
| 4 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/rag_project/cics/` | CICS_CORE_CANDIDATE | later retrieval/project-identity pipeline mixed with generated/runtime data |
| 5 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/rag_project/cics_v2/` | CICS_CORE_CANDIDATE | deterministic hashing/manifest/schema/control tooling; its corpus directory is empty |
| 6 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/rag_sources/` | CICS_CORPUS | legacy acquisition/clean-ingest staging and corpus inventories |
| 7 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/steamdeck-cics-venv/` | CICS_RUNTIME_STATE | 7.69 GB machine-specific Python runtime environment |
| 8 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/acquire/` | CICS_THIRD_PARTY_DEPENDENCY | 246 acquired third-party repositories feeding technical corpus work |
| 9 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/Classification_Pass_Pipeline.txt` | CICS_HISTORICAL_EVIDENCE | CICS coding-corpus classification conversation |
| 10 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/rag_sources_tree_final.txt` | CICS_HISTORICAL_EVIDENCE | byte-identical duplicate of the inventory inside `rag_sources` |
| 11 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/rag_project/chunks/` | CICS_GENERATED_STATE | legacy chunk output referenced by recovered configuration |
| 12 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/rag_project/artifact_input.py` | CICS_HISTORICAL_EVIDENCE | exact duplicate of `cics/artifact_input.py` |
| 13 | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/rag_project/parse_and_write.py` | CICS_HISTORICAL_EVIDENCE | divergent predecessor/sibling of `cics/parse_and_write.py` |

`Chat_Audit` had no CICS-bearing ordinary file in the inspected shallow support scope. Storage-audit paths are another project. General filesystem tree dumps mention CICS but are shared audit evidence rather than CICS-bearing project content.

## Principal tree sizes

Counts do not follow symlinks. “Ordinary bytes” sums ordinary file sizes. Manifest rows are lower where nested dependency trees were recorded once rather than hashed file-by-file.

| Principal tree | Ordinary files | Directories | Symlinks | Ordinary bytes | Manifest rows |
|---|---:|---:|---:|---:|---:|
| `cics` | 45,310 | 8,754 | 0 | 4,420,566,210 | 20,210 |
| `cics_v2` | 672,937 | 115,281 | 112 | 27,730,830,331 | 669,395 |
| `rag_project/cics` | 289,403 | 13,043 | 4 | 1,640,862,934 | 288,959 |
| `rag_sources` | 46,537 | 8,582 | 0 | 4,072,550,051 | 20,975 |

Supplemental measurements: `acquire` has 913,559 files/37,748,582,306 bytes; `steamdeck-cics-venv` has 33,693 files/7,691,901,490 bytes; `rag_project/cics_v2` has 66 files/1,417,561 bytes; the separate `rag_project/chunks` has 18,217 files/22,249,491 bytes.

## Deterministic manifest evidence

| Tree | Local manifest | Bytes | SHA-256 |
|---|---|---:|---|
| `cics` | `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Project_Cleanup/recovery/cics/manifests/full/cics_manifest.tsv.gz` | 921,505 | `6cade2d4b7626ff6373a37c4988a9f55ece29a278eeb824cdf409ae139a4f4e0` |
| `cics_v2` | `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Project_Cleanup/recovery/cics/manifests/full/cics_v2_manifest.tsv.gz` | 33,614,091 | `002f6f12ce7d5786f2042de4f2d1eac50c00caca2b4bb9cfc089755b3f05cccb` |
| `rag_project/cics` | `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Project_Cleanup/recovery/cics/manifests/full/rag_project_cics_manifest.tsv.gz` | 12,706,791 | `6a9571240d5eb2e265f8dd1325edb758c1fc498afe03d5009d77dc67dca5e3fd` |
| `rag_sources` | `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Project_Cleanup/recovery/cics/manifests/full/rag_sources_manifest.tsv.gz` | 951,578 | `741d906f8627671786a7e62161eb583bbf7b473f733c2a3cf74a017ca81d0364` |

The full manifests are intentionally ignored by Git and retained locally. The committed compact nested-Git inventory is 69,496 bytes with SHA-256 `f896a887e5339ea444b569b94f14697aca93cedae8455f5f659de8de16c57f88`.

## Copy relationships and conflicts

- `cics` versus `rag_project/cics`: 82 same-path byte-identical rows, one same-path content conflict, 20,127 `cics`-only rows, and 288,876 `rag_project/cics`-only rows.
- `rag_sources` versus `cics/corpora/coding/sources`: all 20,021 hash-covered rows from the latter are identical in `rag_sources`, with 954 additional rows in `rag_sources`.
- `rag_sources` versus `rag_project/cics/corpora/coding/sources`: all 968 hash-covered rows from the latter are identical in `rag_sources`, with 20,007 additional rows.
- `cics_v2` is not a simple successor copy: only six same-path hash-covered rows match `rag_sources`; it has 669,389 other rows. Its 55 source families are dominated by hardware systems, AI diagnostician material, cloud documentation, AzerothCore documentation, databases, and other external engineering references.
- `rag_project/cics/cics_v2` is an empty placeholder. The sibling `rag_project/cics_v2` holds the deterministic control tooling.

Major code conflicts:

1. `scripts/create_embeddings.py`: the `cics` version is a 927-byte placeholder-hash pipeline; `rag_project/cics` is a 13,072-byte resumable SentenceTransformer/memmap implementation. The later version is the evidence-backed successor, subject to Phase 2 tests.
2. `parse_and_write.py`: the `cics` version adds `artifact_paths.resolve_path`; the `rag_project` version directly resolves paths and hard-codes `/home/kimberly`. Preserve the resolver-aware behavior and test it before retiring the alternate.

Exact duplicates include the renamed chunk script, both `paths.json` files, both `artifact_input.py` files, and both `rag_sources_tree_final.txt` inventories.

## Unique project-content counts

Counts use unique SHA-256 values across the reviewed project-controlled pockets, not timestamps.

| Class | Paths reviewed | Unique hashes | Notes |
|---|---:|---:|---|
| PROJECT_SOURCE | 20 | **20** | 19 flat artifact modules from `cics` plus the divergent historical parser; exact duplicate `rag_project/artifact_input.py` does not add a hash |
| PROJECT_TOOLING | 20 | 19 | one renamed exact duplicate chunk script |
| PROJECT_DOCUMENTATION | 1 | 1 | `COMMANDS.md` direct candidate |
| PROJECT_CONFIGURATION | 3 | 3 | paths, roots policy, deterministic control config |
| PROJECT_SCHEMA | 2 | 2 | entity and metadata schemas |
| PROJECT_TEST candidates | 9 | 8 | prototype workflow files; two `example.py` copies are identical |
| Raw CICS document evidence | 9 | 9 | governance/architecture/execution chat records; external pending privacy/authority extraction |

Therefore the required strict counts are **20 unique project-source files** and **33 unique project documentation/configuration/schema/test/tool files**. If raw CICS conversation documents are counted as document evidence rather than direct project documents, the latter evidence count is 42; the nine-file difference is deliberately not Git-bound.

## Third-party dependency review

The compact inventory covers 291 nested Git markers: 277 valid worktrees and 14 invalid markers. This includes 246 valid repositories under `acquire`, 44 markers in the four principal trees, and one Engineering RAG wiki snapshot in `rag-data`.

Repeated corpus families include WeakAuras2, Ace3, ConsolePort, WorldOfWarcraftInterface, BigWigs, BlizzardInterfaceResources, and WoW UI sources. Additional families include vendored `llama.cpp`, the YAML specification, and 246 acquisition repositories spanning language, cloud, infrastructure, AI, database, search, hardware, and operating-system sources.

Dirty status is corpus/dependency state, not user-authored CICS implementation:

- repeated `cics` worktrees currently show 11 Ace3, 278 ConsolePort, 1,242 WorldOfWarcraftInterface, 25 BigWigs, 16 WeakAuras2, and 40 BlizzardInterfaceResources changes;
- `cics_v2` vendored `llama.cpp` shows 2,032 changes;
- `rag_sources` copies show 277 ConsolePort, 1,242 WorldOfWarcraftInterface, and 40 BlizzardInterfaceResources changes;
- six valid/unborn `rag_project/cics` worktrees have large index/worktree divergence and must be treated as imported snapshots;
- `acquire/axolotl` and `acquire/elasticsearch` are dirty; status timed out read-only for `acquire/azure_docs` and `acquire/linux-tools`, so those two remain `UNKNOWN`.

Do not clean/reset/fetch these trees. Do not vendor them. Future CICS should carry source registry entries, remote URLs, pinned revisions, acquisition instructions, license/authority metadata, and transformation manifests.

## Runtime and large-data boundary

Outside Git:

- raw and normalized conversations, especially mixed-project/personal imports;
- `rag_sources` and all source snapshots/acquisition worktrees;
- the 27.73 GB `cics_v2` technical corpus;
- generated chunks and per-chunk metadata;
- embedding matrices and model downloads;
- Qdrant collections, WAL, memory maps, vector indexes, and payload stores;
- checkpoints, logs, audit outputs, caches, `.venv`, `__pycache__`, trash, and model/runtime files;
- third-party repository worktrees and dirty transformed corpus snapshots.

Git-bound after Phase 2 review: recovered source, portable configuration/policies, schemas, tests reconstructed from fixtures, deterministic tooling, compact source registries/manifests, acquisition instructions, and reviewed documentation extracted from raw evidence.

## Cross-project boundary

- **Engineering RAG:** `rag-data` contains only `engineering-rag/...` substantive paths, including an AzerothCore wiki acquisition record and chunking/abstention experiment products. It matches the canonical Engineering RAG policy that raw snapshots/generated payloads remain external. Classification: ENGINEERING_RAG_OWNED, not CICS.
- **PEIS:** `rag_project/peis` and Root A `PEIS` are excluded. No planning/execution runtime was assigned to CICS.
- **KGI:** KGI code/history is excluded. The artifact lifecycle and authoritative-registry code is located under CICS and refers to CICS paths, so it remains a CICS candidate, but its evidence-to-knowledge governance overlap requires an explicit Phase 2 ownership confirmation.
- **Shared raw evidence:** ALIP, Aletheia/DMIPI, DAI, ExosWoW, UMB, non-project, and personal directories inside imports are CICS source evidence only; they are not CICS implementation and do not transfer ownership from their projects.
- **Engineering references in `cics_v2`:** these are historical CICS acquisitions/external corpus, not CICS source code and not automatically Engineering RAG implementation.
- **Handoff templates:** two templates under `rag_project/cics/analysis/handoff_templates` may be shared governance or AI Chat Migration Protocol evidence; ownership is unresolved.

No KGI, PEIS, Engineering RAG, or other project file was modified.

## GitHub baseline

Read-only `git ls-remote` confirmed live `main` is still `3d449b7a34c269739be103af45279455afd2e2a0`, matching the independently verified pre-task SHA. The task-supplied baseline identifies the tracked tree as README-only. Because the repository is private, unauthenticated raw-content access returned HTTP 404 and the stop condition prohibited creating a local CICS checkout merely to inspect the blob. This limitation is recorded rather than hidden.

No principal local candidate has a root `README.md`; therefore there is no discovered same-path local README conflict. Phase 2 must retain the remote README byte-for-byte before importing implementation.

## Publication and secret screen

The targeted screen covered the proposed Git-bound source/tool/config/schema set, not the giant corpus.

- No password, credential, API/access token, private key, or high-confidence secret pattern was found.
- No oversized binary/database/model file belongs in the proposed Git-bound set.
- Publication blockers requiring Phase 2 correction: hard-coded `/home/kimberly`, `/home/deck`, `~/cics`, stale Windows `D:` paths, SSH user `kimberly`, and private LAN host `192.168.1.253`.
- These machine-bound values are configuration defects/privacy-sensitive deployment details, not detected authentication secrets.
- Raw conversation evidence was intentionally excluded from the Git-bound scan and requires explicit per-document privacy/ownership review before any publication, even to a private repository.

## Static validation of candidate implementation

- Python AST parse: 37 of 38 reviewed files passed.
- Known defect: `rag_project/cics/scripts/build_authoritative_registry.py` has `unexpected indent` at line 276 (`authority_level = "authoritative"`). This is pre-existing evidence, not an integration defect.
- JSON parse: all five reviewed configs/schemas passed.
- Bash syntax: all three reviewed shell scripts passed `bash -n`.
- No repository-provided test suite exists in a project-level Git tree; no runtime/integration test was run during this forensic phase.

## Ownership questions remaining

1. Confirm whether the CICS artifact lifecycle and authoritative-registry modules stay in CICS or whether selected governance primitives should be shared with KGI. Location and path references favor CICS, but architectural ownership must be explicit.
2. Decide whether the two handoff templates are CICS documentation, shared governance evidence, or AI Chat Migration Protocol material.
3. Classify each raw conversation directory for privacy and source ownership before external-data normalization.
4. For dirty third-party snapshots, decide whether transformations are reproducible and can be represented as patches/manifests; do not interpret them as CICS source.
5. Decide a stable, path-independent document-ID policy because the recovered control layer derives IDs from absolute paths and declares moves identity-changing.

These do not prevent building a clean integration branch with unresolved material excluded; they do prevent blind whole-tree import.

## Exact next operation

Run a separately authorized Phase 2 reconstruction:

1. Create byte-exact preservation packages for the selected Git-bound donors and a donor path/SHA/disposition ledger.
2. Create the canonical checkout from existing GitHub history at the intended path; preserve remote `README.md` without editorial changes.
3. Build an integration branch using the `cics` artifact modules, later `rag_project/cics` retrieval tools, and `rag_project/cics_v2` deterministic controls.
4. Resolve the two code conflicts by tests and evidence; parameterize all absolute paths/user/host values; fix the line-276 syntax defect.
5. Add schemas, portable policies/config, compact source registry, acquisition instructions, external-data contract, `.gitignore`, and reconstructed tests.
6. Do not copy corpus/runtime/dependency payloads. Reference the future external CICS data root and existing manifests/hashes.
7. Run syntax/schema/unit/determinism/no-secret/no-large-file validation, publish only an integration branch for review, then promote without rewriting the README-only history.

## Phase 1 artifacts

- `reports/CICS_Reconstruction_Discovery_2026-08-25.md`
- `reports/CICS_Local_Content_Disposition_2026-08-25.csv`
- `reports/CICS_Local_Copy_Comparison_2026-08-25.csv`
- `reports/CICS_Proposed_Canonical_Tree_2026-08-25.md`
- `recovery/cics/manifests/CICS_Principal_Manifest_Summary_2026-08-25.csv`
- `recovery/cics/manifests/CICS_Nested_Git_Repository_Inventory_2026-08-25.csv`

The August 25 portfolio audit remains unchanged as historical evidence.
