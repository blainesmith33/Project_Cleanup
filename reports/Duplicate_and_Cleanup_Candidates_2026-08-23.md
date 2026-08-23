# Duplicate and Cleanup Candidates — 2026-08-23

## Safety rule

Nothing in this report was deleted, moved, renamed, reset, cleaned, checked out, committed, fetched, or pushed. “SAFE-LOOKING” means only that a path resembles reproducible or redundant material. It is **not** authorization to remove it. Any candidate containing dirty work, local-only commits, runtime state, databases, firmware, archives, or uncertain ownership requires manual reconciliation.

Eight duplicate candidate groups were identified. Candidate groups overlap: the broad outer/nested AzerothCore workspace candidate contains several narrower repository-copy candidates.

## Duplicate candidate register

### 1. Outer and nested AzerothCore workspaces — LIKELY_DUPLICATE, HIGH RISK

Paths:

- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/`

Evidence:

- Both contain the same 12 named top-level areas: `control-plane`, `deployments`, `governance`, `intake`, `linux`, `platform`, `private`, `records`, `reference`, `repositories`, `shared`, and `windows`.
- The outer workspace additionally contains `azerothcore-staging` and the nested `azerothcoreb` itself.
- Multiple mirrored repositories and intake trees have identical HEADs and working-tree manifests.
- The outer workspace has about 2.2 GB in `repositories` and 18 GB in `private`; the nested workspace has about 16 GB in `repositories`, 34 GB in `linux`, and 80 GB in `private`. The nested workspace totals about 129 GB and is materially more developed/current in several areas.
- The nested governance clone contains a unique local commit. The nested faction-free clone contains dirty port work. The nested environment includes creators, derived variants, runtime prefixes, databases, and build caches not safe to treat as disposable.

Most complete/current appearance: the nested `azerothcoreb` environment has the larger and newer operational state. However, the outer workspace has unique `azerothcore-staging` and may have other unique files. **Neither is canonical based on this audit.**

Recommended later action: construct a path-level manifest and ownership map, excluding known runtime/cache material only after classification. Do not compare solely by directory size or name.

### 2. `blaine-azerothcore` governance clones — LIKELY_DUPLICATE, HIGH RISK

Paths:

- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/governance`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/governance`

Evidence:

- Same origin: `git@github.com:blainesmith33/blaine-azerothcore.git`.
- Outer clone: clean `main` at live-current `fe8b078de121`.
- Nested clone: clean `main` at `5edf4d5a65c6`, one commit ahead of live remote.
- The nested commit adds four lines to `GOVERNANCE.md` and a 335-line `ai-integration-model-and-agent-governance.md`.
- Full non-`.git` manifest hashes differ, as expected from that commit: outer `efdd78012dea7ef4211dc553177bdf7abcb069c04fb98a5934e604d9bcbd8b88`; nested `153a8b5c5c73ae450caaee09d4687f5a0563e19fa95fc4e47da44f9102ebdfce`.

Most complete/current appearance: nested clone, because it contains the additional commit. It must not be removed or overwritten.

### 3. ConsolePort intake copies — CONFIRMED_DUPLICATE, HIGH RISK

Paths:

- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/private/intake/20260716/addons/raw/ConsolePort`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260720/client-tools/consoleport/backups/20260720-073514/addons/ConsolePort`

Evidence:

- Same origin, branch, HEAD (`b1f97e7e94bb`), local refs, and 277 unstaged tracked changes.
- Full non-`.git` manifest hashes are identical: `ace71ea27c9d6eaa4be0618ca20907a108ac2208a54a48e584b8d94b69468e21`.
- The live `master` SHA is newer (`a3e311cc2376`), but its object was not fetched, so exact divergence is unknown.

Most complete/current appearance: neither; they are byte-identical outside `.git`. Despite confirmed duplication, the dirty state and different intake/backup roles require manual reconciliation.

### 4. WorldOfWarcraftInterface intake copies — CONFIRMED_DUPLICATE, HIGH RISK

Paths:

- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/private/intake/20260716/addons/raw/WorldOfWarcraftInterface`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260716/addons/raw/WorldOfWarcraftInterface`

Evidence:

- Same Azure origin, branch, HEAD (`7d9278cc9ceb`), refs, and 1,242 unstaged tracked changes.
- The live `Behemoth-3.3.5` branch exactly equals local HEAD.
- Full non-`.git` manifest hashes are identical: `6b64bc2a8f1dfd432c61cee0b7c32c5296a4e974817d2c60cf46583a38af340e`.

Most complete/current appearance: neither; byte-identical outside `.git`. Dirty work makes deletion unsafe until provenance and intended consumer paths are established.

### 5. AzerothCore core clones and derived variants — CONFIRMED DUPLICATE HISTORY, MANUAL RECONCILIATION REQUIRED

Eight repositories point to `https://github.com/azerothcore/azerothcore-wotlk.git`:

- two `repositories/upstream/azerothcore-wotlk` copies (outer and nested)
- five nested active derived variants: `arac`, `compainion` (filesystem origin instead), `faction-free`, `ultimate`, `vanilla`, and `wargoblin` (the network-origin count excludes the filesystem-origin compainion but it shares the core HEAD)
- one quarantined invalid wargoblin derived copy

All inspected core copies are based at `34a8bd6655c0`; the two upstream copies have identical non-`.git` manifest hash `34f4ce0696906d8cecae9a4f7c419cd7a340a4500165ac084afbcbb653b8de01`. Most derived copies are clean at the same tracked commit, but their directory roles are intentionally different. The faction-free copy is dirty, the vanilla copy contains an untracked replaced-module repository, and the compainion copy has a broken filesystem origin.

Classification: the upstream pair is a confirmed byte-for-byte duplicate. The broader derived family has confirmed duplicate history but is **not safe-looking for deletion** because variants represent deployment/integration roles and may differ through nested repositories, untracked files, ignored build output, runtime data, or databases.

Most current upstream appearance cannot be determined without a later fetch; live HEAD is `ca8e6d78dee1`, absent locally.

### 6. `mod-ah-bot-plus` module clones — CONFIRMED_DUPLICATE, MEDIUM RISK

Six nested module repositories have the same origin, detached HEAD (`1822d96072a5`), clean status, local `master`, remote-tracking refs, and tracked history. Each is two commits behind the live remote HEAD `f685832994c8` based on objects already present locally.

They occur under the quarantined wargoblin copy and the active `arac`, `faction-free`, `ultimate`, `vanilla`, and `wargoblin` derived cores. They look like intentionally repeated dependencies. Replacing them with a shared copy could break build/deployment isolation, so no instance is declared canonical.

### 7. `mod-compainion` module copies — LIKELY_DUPLICATE/SUPERSET, MEDIUM RISK

Paths:

- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-compainion`

Evidence:

- Origin-backed copy is clean at `1175ac3840ec`, exactly equal to GitHub `main`.
- No-remote copy is clean at `ae3c79a52f35`; it reports two local-only commits solely because it has no remote.
- The older HEAD is an ancestor of the newer HEAD; the origin-backed copy is six commits ahead and therefore contains the older history.
- The origin-backed copy retains a `vanilla-local` tracking ref at the older SHA, though the configured filesystem URL points at the missing old root.

Most complete/current appearance: origin-backed compainion-derived copy. Still retain both until module consumer paths and the broken local-remote configuration are understood.

### 8. amonet clone and extracted release tree — POSSIBLE_DUPLICATE, MEDIUM RISK

Paths:

- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/fire-tv-sloane-offline-kit/amonet-sloane`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/fire-tv-sloane-offline-kit/amonet-v1.1/amonet`

The first is a clean Git clone at the live `mt8173-sloane` SHA. The second is a non-Git extracted package tree. A recursive comparison produced 25 differences: the clone has licenses, metadata, source/build scripts, payload directories, and other files absent from the extracted tree; the extracted tree has `bin` and a `brom-payload/build` subtree absent from the clone. They are related versions/artifacts, not confirmed redundant copies.

Most complete/current source appearance: the Git clone. The extracted package may be required as release/provenance evidence and is not safe to remove.

## Not duplicates

- The asserted `/run/media/deck/blAIne-476GB-SAM/blAIne/Project_Cleanup` and the canonical `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Project_Cleanup` are **NOT_DUPLICATE** because the former does not exist. The existing canonical directory is a collision target, not a second verified copy.
- `engineering-rag-corpus` and `rag-data` are **NOT_DUPLICATE** on present evidence: one is a 19-tracked-file Git project containing scripts/config/docs/tests, while the other is a 52 MB data/experiment workspace with a nested source snapshot. Their ownership boundary needs review.
- `governed-azure-ai-lab` and `umb-governance-stack/ai-lab-infrastructure-program` are **NOT_DUPLICATE / POSSIBLE OVERLAP**. The names, missions, and structures differ; do not merge by acronym similarity.
- `fire-tv-sloane-offline-kit` is a wrapper/offline evidence bundle; its nested `amonet-sloane` clone is a dependency, not a duplicate of the wrapper.
- The derived AzerothCore variants (`arac`, `compainion`, `faction-free`, `ultimate`, `vanilla`, `wargoblin`) are not declared mutually disposable even when their outer tracked core commit is identical.

## SAFE-LOOKING cleanup candidates — still not authorized

These names commonly indicate reproducible output, but they must be checked against project documentation and ignored/tracked status during a later mutation pass:

- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blAIne_Townstar_Console/node_modules`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blAIne_Townstar_Console/dist`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blAIne_Townstar_Console/.tooling`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blAIne_av_studio/build`
- `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/StarCraft/build`
- `__pycache__` under StarCraft tools, KGI scripts, and movie-library scripts
- AzerothCore `var/build`, Docker/buildkit caches, and compiler temporary directories

The empty `.git` directories under `Project_Cleanup` and `StarCraft` are cleanup-looking invalid markers, but they may be placeholders created intentionally. Removing them is not authorized and would still be a mutation.

## Manual-reconciliation-only cleanup candidates

- Any of the eight duplicate groups above.
- Dirty repositories, especially the two replicated dirty intake pairs and `blAIne_Townstar_Console`.
- AzerothCore runtime Proton prefixes, MySQL databases, logs, build caches, client profiles, derived server trees, quarantine, intake, and replaced-module directories.
- Firmware/OS images and download archives in `fire-tv-sloane-offline-kit` (about 893 MB); these may be irreplaceable or governed by redistribution constraints.
- `professional-services-framework/archive`, `governed-azure-ai-lab/archive`, website archives, gameplay production archives, KGI archive records, and UMB chat/snapshot/quarantine folders. “Archive” is evidence, not trash.
- `Azerothcore/azerothcoreb/private/quarantine/wargoblin-invalid-20260719-015926`: explicitly quarantined evidence with nested Git repositories.
- `Azerothcore/.../replaced-modules/mod-ah-bot-wrong-20260717-161915`: replacement provenance with a valid Git repository.
- All content in non-Git `Project_Cleanup`, `StarCraft`, `governed-azure-ai-lab`, `rag-data`, and the empty TrueTrace placeholder until repository ownership is decided.

## Misplacement and integrity risks

1. The requested source `Project_Cleanup` path is absent, while the canonical destination already exists. A future blind move would collide.
2. The canonical `Project_Cleanup` and `StarCraft` directories contain empty `.git` markers that can mislead tools and humans into assuming they are repositories.
3. One derived core origin and one module `vanilla-local` remote reference `/run/media/deck/blAIne-476GB-SAM/Azerothcore/...`, which does not exist.
4. Four addon symlinks also point at the missing old AzerothCore root. There are 57 broken symlinks total; most remaining failures are unavailable device/socket links in Proton/MySQL runtime trees.
5. Permission was denied in 45 database/log subtrees, so their exact contents are not fully audited.
6. Seven owner repositories have checked-out branch SHAs different from live GitHub while local tracking refs report stale `0/0`: Townstar, CKF, KGI, movie library, PEIS, professional services, and UMB.
7. Root-level build/cache/runtime material is intermingled with source repositories, especially inside the 151+ GB AzerothCore workspace. Cleanup based on names alone could destroy working server state.

## Evidence supporting later decisions

- Raw repeated-origin groups: five.
- Broader candidate groups in this report: eight.
- Confirmed identical dirty full-tree pairs: ConsolePort and WorldOfWarcraftInterface.
- Confirmed identical clean upstream full-tree pair: two `azerothcore-wotlk` upstream clones.
- Proven unique duplicate-side history: nested governance clone, one commit ahead of GitHub.
- Proven superset relationship: origin-backed `mod-compainion` contains the no-remote copy’s HEAD plus six commits.

