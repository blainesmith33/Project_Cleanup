# Unprotected Local Project Work — 2026-08-25

## Meaning of “unprotected”

This register includes work not yet demonstrated to be represented in its intended repository and remote history. A second local copy lowers immediate loss probability but does not resolve repository ownership. Generated caches and reproducible dependencies are omitted unless they obscure unique work or an invalid repository state.

## CRITICAL

| Project / work | Path(s) | Protection class | Evidence | Future preservation action |
|---|---|---|---|---|
| KGI implemented workflow and history | `A/chat_sorter` | LOCAL_ONLY_BUT_GIT_COMMITTED | 13 commits after stored `origin/main`; HEAD `993fabce1e82`; B/live `196f3de1d127`; histories diverge after `be59e06`; 87+ A-only workflow/evidence paths | Create preservation refs/bundle before fetching; reconcile histories deliberately. |
| CICS implementation and state | `A/cics`, `A/cics_v2`, `A/rag_project/cics`, `A/rag_sources` | LOCAL_ONLY_NON_GIT / UNKNOWN | Project-level scripts, imports, corpora, manifests, vector/runtime state; no project Git; copies diverge | Produce content manifests, separate runtime/corpus/source, then reconstruct canonical project tree. |
| TownStar dirty implementation | `B/blAIne_Townstar_Console` | LOCAL_ONLY_UNCOMMITTED | 23 modified and 29 untracked paths; local/live tips differ | Hash and preserve on a review branch before any fetch/merge. |
| Storage Audit | Four Root A storage-audit paths | LOCAL_ONLY_NON_GIT | Device inventory, SMART/failure recovery, duplicate/media audits; no GitHub repo found | Merge copies and assign ownership before initialization. |
| Movie Library dirty work | `B/movie_library` and related Storage Audit evidence | LOCAL_ONLY_UNCOMMITTED | One modified and five untracked; live tip differs | Preserve work; decide which audit artifacts belong to Movie Library. |

## HIGH

| Project / work | Path(s) | Protection class | Evidence | Future preservation action |
|---|---|---|---|---|
| DAIDP runtime and legacy evidence | Root A DAIDP and `ai-computer-diagnostician/ai-agent` | LOCAL_ONLY_NON_GIT / PROTECTED_IN_ANOTHER_LOCAL_COPY | A/B tracked core largely same, but A has 27 run/transcript/vendor differences and legacy snapshots; project is not its own Git repo | Manifest unique logs/snapshots, exclude reproducible venv/model/build material, settle DAIOP mapping. |
| DAIGRI/UMB program delta | `A/Ai_Lab_Minstitution` versus `B/umb-governance-stack` | PROTECTED_IN_ANOTHER_LOCAL_COPY / LOCAL_ONLY_NON_GIT | 30 recursive differences excluding models/builds; A retains governance-chat and DAIDP runtime items | Reconcile against fetched umbrella history later. |
| blaineai.me legacy site and planning | Root A `Website`; Root B nested website | LOCAL_ONLY_NON_GIT / LOCAL_ONLY_UNCOMMITTED | Root A has distinct March/April site/project pages and raw chats; Root B has two untracked plans | Preserve both content lines before website history reconstruction. |
| Professional Services governance docs | `B/professional-services-framework` | LOCAL_ONLY_UNCOMMITTED | Two untracked governance documents; live tip differs | Commit to preservation branch before synchronization. |
| StarCraft reconstruction | `B/StarCraft` | LOCAL_ONLY_NON_GIT | Maps, extraction source/tooling, reference data, outputs; project `.git` invalid | Define source/binary boundary and preserve source/docs first. |
| Governed Azure AI Lab | `B/governed-azure-ai-lab` | LOCAL_ONLY_NON_GIT / UNKNOWN | 16 substantive files; likely matching GitHub repo but remote tree not inspected | Compare hashes to remote before attachment. |
| Fire TV offline kit | `B/fire-tv-sloane-offline-kit` | LOCAL_ONLY_NON_GIT / UNKNOWN | 893 MB firmware/docs/hashes/logs/downloads outside project Git | Inventory sensitivity/licensing; preserve metadata and user-authored docs separately. |
| PEIS runtime/output evidence | `A/rag_project/peis`, `A/PEIS` | PROTECTED_IN_ANOTHER_LOCAL_COPY / LOCAL_ONLY_NON_GIT | B contains A tracked HEAD and is three commits newer, but A has data/example outputs and reconstruction evidence | Retain meaningful results; discard nothing until runtime-state review. |
| Shared raw chats and audit products | Root A `Chat_Audit`, `KGI`, `Website/.../RAW chat`, `HandOffs` | LOCAL_ONLY_NON_GIT / UNKNOWN | Cross-project source and processed evidence has no single repository owner | Route by evidence ownership; keep immutable originals. |
| `rag-data` experiments/corpus | `B/rag-data` | LOCAL_ONLY_NON_GIT | 52 MB experiment/data workspace with nested wiki snapshot | Decide CICS versus Engineering RAG ownership and large-file policy. |

## MEDIUM / LOW

- Root A `gods_and_men` is only three zero-byte placeholder files; preserve provenance but no substantive work is present.
- Root A D&D ODT files are unique local source/reference material, not proven user implementation.
- Root A `Applications`, LinkedIn material, Pictures, loose templates, trees, and import logs are unique historical/personal evidence whose project routing is unresolved.
- Dirty third-party CICS corpus worktrees are preservation concerns for the corpus, not evidence that the upstream projects are user-owned standalone projects. Root A has four ConsolePort copies with 277/278 tracked changes, four WorldOfWarcraftInterface copies with 1,242 each, three BlizzardInterfaceResources copies with 40 each, and individual WeakAuras2/Ace3/BigWigs copies with 16/11/25. Two vendored llama.cpp copies each report 2,032 tracked changes. Root B has two ConsolePort copies with 277 each and two WorldOfWarcraftInterface copies with 1,242 each.
- Root B AzerothCore derived variants also include one tracked change in `azerothcore-wotlk-faction-free` and one untracked nested path in `azerothcore-wotlk-vanilla`. Status inspection of one quarantined wargoblin core timed out; its working-tree state remains `UNKNOWN`, so it is not a cleanup candidate.

## Existing GitHub Repository Missing Local Official Work

This section distinguishes confirmed missing work from cases needing a remote-tree comparison. “Histories related: unknown” means no fetch was performed.

| Logical project | Local official-work path | Matching GitHub repository | Identity basis | Significant work absent or not represented in the proven live local Git tree | Local path Git? | Histories related? | Risk | Recommended future reconciliation |
|---|---|---|---|---|---|---|---|---|
| Knowledge Governance Infrastructure | `A/chat_sorter` | `blainesmith33/knowledge-governance-infrastructure` | Configured remote, KGI charter, common history | 13 commits and the processed 15-chat workflow/evidence set | YES | YES; diverged after `be59e06` | CRITICAL | Preserve refs/bundle, fetch, tree-compare, then merge/cherry-pick with review. |
| TownStar Console | `B/blAIne_Townstar_Console` | `blainesmith33/blaine-townstar-console` | Configured remote and application metadata | 23 modified and 29 untracked paths cannot be in any remote commit in their current form | YES | UNKNOWN without fetch | CRITICAL | Commit a screened preservation branch, then fetch/reconcile. |
| Movie Library | `B/movie_library` | `blainesmith33/movie_library` | Configured remote/name | Modified script plus five untracked project artifacts | YES | UNKNOWN without fetch | CRITICAL | Preserve dirty work, fetch, reconcile. |
| blaineai.me Website | Root A site/raw chats; Root B two plans | `blainesmith33/blaineai.me_website` | Root B configured remote; Root A purpose/content match | Root A legacy site/project pages and two Root B plans are absent from live `b761f1bfc8a2` tree | A NO; B YES | Root A none; B YES | HIGH | Archive/route raw evidence, preserve plans, then reconstruct site history. |
| Professional Services Framework | `B/professional-services-framework` | same | Configured remote/name | Two untracked Phase 3 governance docs | YES | UNKNOWN without fetch | HIGH | Preserve on review branch, fetch, reconcile. |
| Personal Engineering Intelligence System | A data/output evidence | same (historical `PEIS` URL) | Remote redirect and same Git ancestry | Meaningful runtime/example outputs are not tracked in the live canonical tree | YES plus nontracked evidence | YES for tracked history | MEDIUM | Keep B Git; selectively preserve evidence after review. |
| CICS | Root A CICS trees | `blainesmith33/chat_intelligence_and_continuity_system` | Explicit expansion of CICS in project index and purpose match | Local scripts/corpora/state are outside any project Git; remote-tree equality is unverified | NO at project level | UNKNOWN | CRITICAL | Inspect remote tree, build manifests, merge local copies, reconstruct. |
| Governed Azure AI Lab | `B/governed-azure-ai-lab` | `blainesmith33/governed_azure_ai_lab` | Normalized name and purpose | Sixteen local files are outside Git; remote-tree equality is unverified | NO | UNKNOWN | HIGH | Hash-compare remote contents before attachment. |
| Fire TV Custom OS | Offline kit | `blainesmith33/fire_tv_custom_os` | Device/codename/purpose match | Firmware package, operational docs, hashes, and logs are outside project Git; remote-tree equality is unverified | Wrapper NO | UNKNOWN | HIGH | Screen content and compare manifests; do not bulk-upload binaries. |
| DAIDP / proposed DAIOP | Root A/B DAIDP implementation | likely `blainesmith33/deterministic_ai_operations_platform` | Architecture match only | Substantial implementation exists in umbrella/legacy trees; exact dedicated-remote identity remains unapproved | Nested only | UNKNOWN | CRITICAL | Owner identity decision, then three-way tree/repository reconstruction. |
| AFGI/DAFOS / proposed GFOS | Root A/B AFGI plus website architecture | likely `blainesmith33/governed_financial_operations_system` | Architecture match only | Locked local state/architecture may not be in dedicated remote; exact identity remains unapproved | Nested only | UNKNOWN | HIGH | Approve alias chain, inspect remote, then reconcile. |
