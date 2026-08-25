# Git Repository Normalization Plan — 2026-08-25

## Safety boundary

This is a future-operation plan only. No project was initialized, moved, merged, deleted, cloned, fetched, pulled, or normalized during this pass. Exact live default-branch SHAs were observed read-only. Every operation below begins with preservation and identity confirmation.

## A. Already correct and synchronized

| Project | Current evidence | Exact eventual operation |
|---|---|---|
| blAIne AV Studio | Clean local feature branch; prior live branch exact | `KEEP_EXISTING_REPO`; retain Root B and review branch policy separately. |
| Career Knowledge Framework | Root B HEAD/live `6f1939c05cd2` | `KEEP_EXISTING_REPO`. |
| Gameplay Media Production and Control System | Root B HEAD/live `ef0a90d56f27` | `KEEP_EXISTING_REPO`. |
| Human Capability Project | Root B HEAD/live `c867081535fa` | `KEEP_EXISTING_REPO`. |
| Personal Engineering Intelligence System | Root B HEAD/live `4614134504db`; A HEAD is ancestor by three commits | `KEEP_EXISTING_REPO`; separately triage meaningful A runtime evidence. |
| Project Cleanup | Pre-audit HEAD/live `d1acd0484a22` | `KEEP_EXISTING_REPO`; commit and push this audit only. |

## B. Existing Git repo needing simple synchronization

No project was placed here after direct ancestry checks. The clean Engineering RAG and profile repositories initially looked like simple synchronization cases, but their main branches are diverged.

## C. Existing Git repo containing unique local history

| Project | Evidence | Exact eventual operation |
|---|---|---|
| Knowledge Governance Infrastructure | Root A `chat_sorter` has 13 commits through `993fabce1e82`; Root B/GitHub is a different three-commit line after common `be59e06` | `RECOVER_UNIQUE_HISTORY_FIRST`: create preservation refs/bundle, fetch both tips, compare trees, then merge/cherry-pick with owner review. |
| Engineering RAG Corpus | Local main `a69f3f70a101` and remote main `ae8c8feb8d26` diverge 3/2; the three local-line commits are protected on `origin/recovery/local-pre-reconciliation-20260823` | Preserve the recovery ref, fetch, compare the two lines, then `RECONCILE_EXISTING_REPO`; do not absorb CICS corpus by implication. |
| `blainesmith33` profile (non-standalone) | Local main `96d36229e40f` and remote main `9bcf89a1f58f` diverge 1/10; the local commit is protected on the remote recovery branch | Preserve the recovery ref, then reconcile main histories. |
| Historical `mod-compainion` copy (subsystem) | Older local copy reports commits absent from its own remotes but present in the newer/GitHub-backed history | Preserve until commit reachability is reverified, then reclassify as historical subsystem copy. |

## D. Existing Git repo with dirty/uncommitted work

| Project | Evidence | Exact eventual operation |
|---|---|---|
| TownStar Console | 23 modified, 29 untracked; local/live tips differ | Snapshot/hash dirty work, screen content, commit to a preservation branch, fetch, then `RECONCILE_EXISTING_REPO`. |
| Movie Library | One modified, five untracked; local/live tips differ | Preserve dirty work first, determine Storage Audit ownership, fetch, then reconcile. |
| Professional Services Framework | Two untracked governance docs; local/live tips differ | Preserve docs on a review branch, fetch, then reconcile. |
| blaineai.me Website | Two untracked plans plus separate Root A site/raw-chat tree | Preserve plans and Root A evidence, then reconstruct intended site history before reconciliation. |

## E. Non-Git project that matches an existing GitHub repo

| Project | Match | Exact eventual operation |
|---|---|---|
| ALIP | High-confidence content match to `ai_lab_and_infrastructure_program`; exact A/B copy | Compare dedicated remote tree, decide umbrella ownership, then `ATTACH_EXISTING_REPO_TO_GITHUB`. |
| CICS | Confirmed content match to `chat_intelligence_and_continuity_system` | Merge Root A copies first; inspect remote tree; reconstruct a clean project worktree and attach only after manifest review. |
| Fire TV Custom OS | Strong content match to `fire_tv_custom_os` | Inventory upload-safe files, compare remote, then attach/reconstruct; keep firmware outside Git unless intentionally approved. |
| Governed Azure AI Lab | Normalized-name/purpose match | Compare all 16 local files with remote, then attach rather than initialize blindly. |
| Gods and Men | Normalized-name match; local placeholder has no substantive bytes | Prefer later remote checkout into canonical root; preserve placeholder provenance. |
| TrueTrace | Empty exact-name placeholder | Inspect DMIPI relationship and remote content; replace placeholder only after decision. |
| DAIDP (provisional) | Architecture match to `deterministic_ai_operations_platform` | `MANUAL_IDENTITY_REVIEW_REQUIRED`; attach only after rename/identity approval. |
| AFGI/DAFOS (provisional) | Architecture match to `governed_financial_operations_system` | `MANUAL_IDENTITY_REVIEW_REQUIRED`; attach only after alias chain is approved. |

## F. Non-Git project requiring a new repository

| Project | Evidence | Exact eventual operation |
|---|---|---|
| StarCraft Map Reconstruction | Coherent source/maps/scripts; no project GitHub match | Define binary/build policy, then `INITIALIZE_NEW_LOCAL_GIT_REPO` and `CREATE_NEW_GITHUB_REPO_LATER`. |
| Storage Audit | Coherent audit/recovery work across four A paths; no repo found | Merge copies and settle Movie Library/DMIPI boundaries, then initialize at `B/storage-audit` and create a remote later. |
| DMIPI | Locked project identity; no proven dedicated repo | Decide TrueTrace relationship; if distinct, create canonical local repo and `CREATE_NEW_GITHUB_REPO_LATER`. |

## G. Multiple local copies requiring reconciliation

- CICS: `cics`, `cics_v2`, `rag_project/cics`, `rag_sources`, and audit/support paths are divergent/partial.
- KGI: Root A implementation history and Root B/GitHub README history diverged after `be59e06`.
- DAIGRI/UMB: A and B core content overlaps heavily, but A retains DAIDP logs and B contains Git wrapper files.
- DAIDP: A umbrella copy, A legacy AI Computer Diagnostician, and B umbrella copy require a three-way content manifest.
- PEIS: B tracked history is newer; A holds runtime/output evidence.
- blaineai.me: A older portfolio implementation/raw chats and B newer site/prototype are related but not a directory copy.
- Storage Audit: four partial A locations.
- AzerothCore: outer/nested workspace roles and repeated histories remain intentionally unresolved.

For each: `MERGE_LOCAL_PROJECT_COPIES_FIRST` or `RECOVER_UNIQUE_HISTORY_FIRST`; no deletion before a file/commit preservation proof.

## H. GitHub repo with no proven local project

The live repositories are: `adaptive_game_optimizer`, `ai_chat_migration_protocol`, `business_governance_framework`, `clearvoice_assistive_ai`, `governed_artifact_continuity_protocol`, `karaoke_arrangement_production_and_performance_system`, `music_analysis_reconstruction_and_reinterpretation_system`, `phone-display-streaming-work`, `private_server_management_system`, and `virtual_tabletop_and__campaign_orchestration_platform`; plus unresolved candidate mappings `deterministic_ai_operations_platform`, `governed_financial_operations_system`, and `mod_ultimate`.

Exact operation: keep them in the remote-only/identity-ambiguous register; later inspect remote content and routed historical evidence before creating a local canonical checkout.

## I. Subsystems/dependencies that should not receive separate user repositories

- The 246 valid repositories in `A/acquire` are acquisition/corpus dependencies.
- CICS/RAG copies of WeakAuras2, Ace3, ConsolePort, WorldOfWarcraftInterface, BigWigs, WoW UI sources, and BlizzardInterfaceResources are source snapshots/corpora.
- Root B AzerothCore upstream cores/modules are dependencies or intentional deployment variants unless a user-owned module remote already exists.
- StormLib, mpyq, pwexplode, amonet-sloane, the AzerothCore wiki snapshot, and vendored llama.cpp are dependencies/snapshots.
- `rag-data` is presently an experiment/data subsystem, not a proven standalone product.
- D&D ODT files and shared chat/handoff folders are source/historical evidence.

Exact operation: `THIRD_PARTY_DEPENDENCY_NO_USER_REPO_NEEDED` or `RECLASSIFY_AS_ARCHIVE`; retain provenance and consumer links.

## J. Identity unresolved

Owner decisions are required for:

1. DAIDP / AI Computer Diagnostician / DIADP versus `deterministic_ai_operations_platform`.
2. AFGI / DAFOS / Imperium Aletheiae versus `governed_financial_operations_system`.
3. DMIPI / Aletheia Forensis versus TrueTrace or a new repository.
4. Storage Audit as standalone versus Movie Library/DMIPI subsystem.
5. Private Server Management System versus the AzerothCore workspace boundary.
6. `mod_ultimate` versus integrated AzerothCore derived work.
7. Which CICS Root A tree is the reconstruction base.
