# Local History Preservation Pass 1 — 2026-08-23

## Purpose and limits

This pass preserved proven unique local owner history on non-force GitHub recovery branches before repository reconciliation. It did not merge, rebase, cherry-pick, reset, clean, move, rename, delete, rewrite commits, modify target project files, or change any owner repository's `main` branch.

The three target repositories were handled independently. The two repositories that lacked remotes received only the specified `origin`; each target was then fetched without pulling. Current local HEADs were pushed directly to recovery refs, not to `main`, and local `main` was not configured to track a recovery branch.

## Preflight and content screening

All targets existed at their expected absolute paths, resolved to themselves as Git toplevels, were on `main`, matched their audited HEADs, and had clean working trees before mutation.

The current tracked trees, tracked filenames, local commit file lists, and reachable local blobs were inspected for obvious credentials, passwords, API keys, private keys, access tokens, machine secrets, accidental generated/runtime paths, and unexpectedly large binaries. No suspicious filenames or secret-pattern matches were found, no blobs over 5 MiB were found anywhere in the pre-fetch reachable histories, and the current trees were small text/code/documentation sets:

- `blaine-azerothcore` governance: 103 tracked files, 624,792 bytes.
- `blainesmith33`: one tracked file, 2,746 bytes.
- `engineering-rag-corpus`: 19 tracked files, 228,448 bytes.

This was a targeted obvious-risk screen, not a claim of perfect secret detection.

## Preservation results

| Repository | Local path | Pre-preservation local HEAD | Fetched `origin/main` | Merge-base | Relationship | Local-only / remote-only commits | Recovery branch | Verified recovery SHA |
|---|---|---|---|---|---|---:|---|---|
| `blainesmith33/blaine-azerothcore` | `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/governance` | `5edf4d5a65c6f07c10eb0e12ede0c3dd3f7d1fa0` | `fe8b078de121c48bf450817aac6eed210f444fc6` | `fe8b078de121c48bf450817aac6eed210f444fc6` | Local ahead; remote `main` is an ancestor | 1 / 0 | `recovery/local-pre-reconciliation-20260823` | `5edf4d5a65c6f07c10eb0e12ede0c3dd3f7d1fa0` |
| `blainesmith33/blainesmith33` | `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blainesmith33` | `96d36229e40f7cb2d84f68ea8137565b5cc8a5bf` | `9bcf89a1f58f01e24233b42583b1561aceb97375` | None | Unrelated histories | 1 / 10 | `recovery/local-pre-reconciliation-20260823` | `96d36229e40f7cb2d84f68ea8137565b5cc8a5bf` |
| `blainesmith33/engineering-rag-corpus` | `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/engineering-rag-corpus` | `a69f3f70a10190ed19fb4952a799751e58c09b27` | `ae8c8feb8d26697620f81bfb10845ea6f8cc9359` | None | Unrelated histories | 3 / 2 | `recovery/local-pre-reconciliation-20260823` | `a69f3f70a10190ed19fb4952a799751e58c09b27` |

The exact recovery name was absent from all three remotes, so no suffix was required. Each push created a new branch without force. Verification succeeded in both ways required:

1. the local remote-tracking ref resolved to the intended pre-reconciliation HEAD; and
2. live `git ls-remote` inspection returned the same SHA for the recovery ref.

Post-push live inspection also reconfirmed the unchanged owner `main` SHAs shown in the table. `blaine-azerothcore` local `main` remains configured to track `origin/main` and is one commit ahead. The other two local `main` branches still have no upstream; they were not made to track the recovery refs.

## Unique commits now protected remotely

Five unique local commits were protected:

### blaine-azerothcore governance (1)

- `5edf4d5a65c6f07c10eb0e12ede0c3dd3f7d1fa0` — `governance: establish AI integration policy`

This commit modifies `GOVERNANCE.md` and adds `docs/governance/ai-integration-model-and-agent-governance.md` (339 inserted lines total).

### blainesmith33 profile (1)

- `96d36229e40f7cb2d84f68ea8137565b5cc8a5bf` — `profile: establish blAIne mission`

The local one-commit history and the ten-commit remote `main` history have no merge-base.

### engineering-rag-corpus (3)

- `bb6d691574372dd9eeb14dcc5015e2dd213cb99b` — `Register official AzerothCore Wiki snapshot`
- `32b7d0c3602f0114624dba8b32b883b2a70de491` — `Implement AzerothCore wiki chunking pilot`
- `a69f3f70a10190ed19fb4952a799751e58c09b27` — `Calibrate AzerothCore retrieval abstention`

The local three-commit history and the two-commit remote `main` history have no merge-base.

## Mod-compainion read-only ancestry verification

No `mod-compainion` repository was mutated.

- Older no-remote copy: `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-compainion` at `ae3c79a52f35d96c1ccdd40a56a25616b606ce65`.
- Newer origin-backed copy: `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion` at `1175ac3840ecb51eea2c8153f6580653027e38b1`.
- Merge-base: `ae3c79a52f35d96c1ccdd40a56a25616b606ce65`.
- Left/right count (`older...newer`): `0 / 6`.
- Result: the older HEAD remains an ancestor of the newer HEAD. Its apparent local-only history is already contained in the newer origin-backed history, so no recovery push was required.

Both copies remain in place.

## Blocked repositories and unexpected conditions

No target was blocked. No target became dirty, changed branch, or changed HEAD during this pass. The remote additions and fetches completed normally, all three recovery branch names were available, and all live recovery-ref verifications succeeded.

## Remaining unresolved reconciliation work

- Decide how the one governance commit should relate to `blaine-azerothcore/main`; this pass intentionally did not merge or change `main`.
- Reconcile the unrelated local and remote histories for `blainesmith33` without replacing either history.
- Reconcile the unrelated local implementation history and remote README history for `engineering-rag-corpus`.
- Determine canonical placement and lifecycle for the two `mod-compainion` copies; neither was deleted.
- Continue duplicate, dirty-tree, directory-normalization, and broader portfolio reconciliation only in later evidence-driven passes.
