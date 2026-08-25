# CICS Proposed Canonical Tree — 2026-08-25

Status: **PHASE 1 DISCOVERY COMPLETE; NOT RECONSTRUCTED**

Intended future repository: `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/chat_intelligence_and_continuity_system/`

That path did not exist during discovery and was not created. This layout is a reconstruction specification, not an implemented tree.

## Reconstruction model

Use option **D: construct a new clean tree from multiple sources**. No existing local tree contains all three recovered implementation lineages:

1. artifact lifecycle/governance modules in `cics/`;
2. later retrieval, project-identity, embedding, and Qdrant tooling in `rag_project/cics/scripts/`;
3. deterministic corpus manifest/control tooling in `rag_project/cics_v2/`.

`cics_v2/` and `rag_sources/` are corpus evidence, not repository bases. `rag_project/cics/` is the best implementation donor but contains 1.64 GB of mixed source, raw conversations, generated chunks/metadata, a virtual environment, logs, runtime checkpoints, trash, and vector state.

## Proposed Git-bound tree

| Proposed path | Recovered source | Class | Preserve mode | Known conflict or condition | Required validation |
|---|---|---|---|---|---|
| `README.md` | live GitHub main `3d449b7a34c269739be103af45279455afd2e2a0` | PROJECT_DOCUMENTATION | Direct remote preservation | Remote is the only baseline; do not editorially rewrite during reconstruction | Confirm byte identity with remote before and after integration |
| `src/cics/` or an equivalently reviewed Python package boundary | top-level Python modules in `cics/`; later `parse_and_write.py` evidence in `rag_project/` | PROJECT_SOURCE | Reconstructed from byte-exact donors | `parse_and_write.py` has two variants; use the `cics/` resolver-aware behavior unless tests disprove it, and retain the alternate hash in the reconstruction record | AST/import checks, unit tests for staging/promotion/path policies, package install check |
| `scripts/` | `cics/scripts/`, `rag_project/cics/scripts/`, `rag_project/cics_v2/*.py`, and `CICS/cics_query.sh` | PROJECT_TOOLING | Merge by content hash and purpose | `chunk_documents.py` equals `chunk_coding_corpus.py`; `create_embeddings.py` has a major implementation conflict; launcher and many tools have machine-specific paths | Syntax, CLI help, deterministic fixture runs, no-network smoke tests |
| `config/` | `cics/config/paths.json`, `cics/policies/roots.json`, `rag_project/cics_v2/canonical_control_layer_config.json` | PROJECT_CONFIGURATION | Reconstructed/parameterized | Stale Windows, `/home/deck/...`, and `/home/kimberly/...` paths; current control layer requires absolute paths and path-derived IDs | JSON parse, environment override tests, path-independence tests, deterministic ID policy review |
| `policies/` | `cics/policies/roots.json` and recovered behavior in artifact modules | PROJECT_CONFIGURATION | Direct semantics with portable values | Do not retain machine-specific absolute values as defaults | Policy validation and negative-path tests |
| `schemas/` | `rag_project/cics/schemas/entity_schema.json`, `rag_project/cics_v2/metadata_schema_v1.json` | PROJECT_SCHEMA | Direct preservation after schema review | Two independently evolved schemas serve different layers | JSON Schema validation against approved fixtures |
| `tests/` | test-like `.py` files under `cics/artifacts/`, `cics/committed/`, and `cics/staging/` | PROJECT_TEST | Reconstructed from prototype behavior | Existing files are workflow outputs/fixtures rather than an organized suite; zero-byte `schemas/test` is excluded | Unit tests must prove recovered behavior; do not claim old outputs are a passing suite |
| `docs/recovered/` | nine `cics/imports/raw/CICS/*.txt` records | RAW_CONVERSATION_EVIDENCE to PROJECT_DOCUMENTATION | Extract only after privacy and authority review | Raw chat form includes model narration and may contain private context; do not copy wholesale into Git | Manual provenance/privacy review, link check, authority labeling |
| `manifests/sources/` | `rag_project/cics_v2/sources_manifest.jsonl`, acquisition identities, deterministic full-manifest summaries | PROJECT_MANIFEST_OR_INDEX | Reconstructed portable registry | Existing sample contains `/home/kimberly`; never vendor source trees merely because they were acquired | Schema validation, URL/pin verification, path-free serialization test |
| `.gitignore` | derived directly from observed generated/runtime families | PROJECT_CONFIGURATION | Reconstructed | Must cover `.venv`, `__pycache__`, chunks, embeddings, Qdrant/vector state, logs, checkpoints, models, databases, and local data roots | Negative test that representative runtime artifacts remain untracked |

The package boundary is marked for review because the recovered artifact modules are flat files, not an established Python package. Phase 2 should choose the smallest working layout and record every relocation from its byte-exact donor.

## Conflict rules for Phase 2

### `create_embeddings.py`

- Legacy donor: `cics/scripts/create_embeddings.py`, 927 bytes, SHA-256 `d78fd93f126be84a68aa6966244d73d6dde0a0845ac334815658ca516ac1e326`.
- Later donor: `rag_project/cics/scripts/create_embeddings.py`, 13,072 bytes, SHA-256 `61730deefdfc57042d6c52a1f31b81976789220bf818c59d9e1c7cd749bdbc98`.
- Evidence-based disposition: the later implementation is the functional successor because it performs real SentenceTransformer embedding, checkpoint validation, batch fallback, and memory-mapped output; the legacy file produces placeholder hashes. Preserve the legacy hash/disposition record, then validate the later implementation after path parameterization.

### `parse_and_write.py`

- `rag_project/parse_and_write.py`, SHA-256 `aea50e4ecd7ac02e67a55d8f142c358e4e0d87f37bf551878e7ee9b518d0a7c4`, directly resolves a user path and hard-codes `/home/kimberly` on `sys.path`.
- `cics/parse_and_write.py`, SHA-256 `e54f54b0228cb4a426d8ecb7fba29aa315e501cd13651167c7549ea5bbf8a03f`, delegates to `artifact_paths.resolve_path` and uses `~/cics`.
- Evidence-based disposition: preserve the resolver-aware implementation as the likely successor, remove machine-specific import manipulation during packaging, and create behavior tests before discarding the alternate logic.

### Exact duplicates

- `cics/scripts/chunk_documents.py` equals `rag_project/cics/scripts/chunk_coding_corpus.py`; keep one canonical name and record the alias.
- `rag_project/artifact_input.py` equals `cics/artifact_input.py`; use the coherent `cics/` module set.
- both `config/paths.json` copies are identical; reconstruct one portable configuration.
- the loose and nested `rag_sources_tree_final.txt` files are identical; retain only one external evidence copy after a later preservation operation authorizes movement.

## Proposed external data root

Proposed future path (do not create in Phase 1): `/run/media/deck/blAIne-476GB-SAM/blAIne/cics-data/`

| External path | Current evidence | Class | Git policy |
|---|---|---|---|
| `sources/immutable/` | `acquire/`, `rag_sources/`, `cics_v2/corpora/coding/sources/`, source snapshots under other CICS copies | SOURCE_CORPUS / THIRD_PARTY_SOURCE_SNAPSHOT | Never commit snapshots; registry and pinned identities only |
| `evidence/raw-conversations/` | `cics/imports/raw/`, `rag_project/cics/imports/raw/` | RAW_CONVERSATION_EVIDENCE / SHARED_EVIDENCE | Explicit privacy/ownership classification required; never bulk-publish |
| `corpus/normalized/` | normalized import and clean-ingest families | DERIVED_CORPUS | External; regenerate from immutable sources and recorded pipeline |
| `corpus/chunks/` | `rag_project/cics/chunks/`, `rag_project/chunks/`, chat/coding chunk families | DERIVED_CORPUS | External and reproducible |
| `embeddings/` | `.npy` matrices and embedding families | EMBEDDINGS | External; record model, dimension, source-manifest hash, and generation parameters |
| `indexes/qdrant/` | `cics/vector_store/qdrant/`, residual state under `rag_project/cics/vector_store/` | VECTOR_INDEX / DATABASE_OR_RUNTIME_STATE | External; back up separately, never Git |
| `runtime/checkpoints/` | `rag_project/cics/runtime/*.json` | CHECKPOINT_OR_RESUME_STATE | External mutable state |
| `runtime/logs/` | embedding logs and execution transcripts | LOG_OR_TRANSCRIPT | External with retention/privacy policy |
| `runtime/models/` | model caches and `steamdeck-cics-venv/` package/model payloads | THIRD_PARTY_RUNTIME_DEPENDENCY | Recreate from lock files; do not copy environments into Git |
| `manifests/full/` | deterministic byte manifests and acquisition inventories | PROJECT_MANIFEST_OR_INDEX | Compact summaries may be Git-bound; large manifests remain external and checksummed |

## Cross-project exclusions

- `rag-data/engineering-rag/` is Engineering RAG-owned. Its source acquisition manifests and experiments already follow the canonical Engineering RAG external-data policy.
- `rag_project/peis/` and `PEIS/` are PEIS evidence and are excluded.
- KGI implementation/history is excluded. CICS artifact lifecycle and authoritative-registry modules have semantic overlap with KGI, so ownership must be explicitly confirmed before Phase 2 publishes those modules.
- Engineering references inside CICS corpora remain evidence of historical CICS acquisition, not proof they should be owned or vendored by CICS.
- ALIP, Aletheia/DMIPI, DAI, ExosWoW, UMB, and personal chat directories inside CICS imports are shared raw source evidence, not those projects' implementation and not direct CICS Git content.
- the two handoff templates under `rag_project/cics/analysis/handoff_templates/` may belong to AI Chat Migration Protocol/shared governance; ownership is unresolved.

## Phase 2 acceptance gate

Canonical reconstruction may proceed only if it:

1. creates byte-exact preservation evidence for the selected donors before copying;
2. creates the canonical checkout from existing GitHub history and retains remote `README.md`;
3. imports only reviewed Git-bound files with a donor-path/hash ledger;
4. parameterizes all machine paths, usernames, and private LAN endpoints;
5. fixes the known `build_authoritative_registry.py:276` indentation defect;
6. records the external corpus/data roots without moving them;
7. resolves or explicitly defers KGI/shared-handoff ownership;
8. runs schema, syntax, unit, deterministic-manifest, no-secret, and no-large-file checks on an integration branch before promotion.
