# KGI Historical Implementation Preservation

Date: 2026-08-25

Status: **PRESERVED, NOT RECONCILED**

This report records two preservation layers for the historical Chat Sorter implementation of Knowledge Governance Infrastructure (KGI): a byte-exact local bundle and a sanitized GitHub recovery branch. It does not select a winning history or authorize reconciliation with `main`.

## Original state

| Item | Verified state |
|---|---|
| Root A historical implementation | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/chat_sorter/` |
| Root A Git toplevel | `/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/chat_sorter` |
| Root A branch and state | `main`; clean; 13 commits ahead of its pre-operation stored `origin/main` |
| Original Root A HEAD | `993fabce1e82836b9651c6b92cfc368e535b47fb` |
| Root B current repository | `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/knowledge-governance-infrastructure/` |
| Root B branch and state | `main`; clean and synchronized with its stored `origin/main` |
| Root B HEAD | `196f3de1d1277901c2912a895aa0a387e86a4da7` |
| Canonical GitHub repository | `git@github.com:blainesmith33/knowledge-governance-infrastructure.git` |
| Live GitHub `main` | `196f3de1d1277901c2912a895aa0a387e86a4da7` |
| Common ancestor of the original Root A and GitHub-main histories | `be59e06c76c0f16b03032a7f4d4b4bed41892140` (`Define KGI charter`) |
| Original Root-A-only commits | 13 |
| Current-main-only commits | 3 |
| Relationship | Diverged after `be59e06c76c0f16b03032a7f4d4b4bed41892140` |

Identity was reconfirmed from `docs/KGI_CHARTER.md`, the KGI governance terminology and workflow, the evidence-to-artifact structures, the original remote configuration, and the shared Git ancestor with current KGI `main`.

## Byte-exact local preservation

| Item | Value |
|---|---|
| Bundle | `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Project_Cleanup/recovery/kgi/KGI_chat_sorter_original_history_2026-08-25_993fabce.bundle` |
| Size | 173,177 bytes |
| SHA-256 | `77c37f6d7adddb496a77b9b0e40cc5b8530ff2631a65ee2ffba7041a6b3dbcd0` |
| Verification | PASS — `git bundle verify` reported that the bundle is okay and records a complete history |
| Included refs | Original `main`, original stored `origin/main`, `mvs-pilot-validated`, and `HEAD` |

The bundle contains the original byte-exact reachable Root A history. It intentionally retains the generated Python bytecode blob described below. The bundle is local preservation evidence only and was not added to Project_Cleanup Git history or pushed to the KGI GitHub repository.

## Generated-cache inventory

The complete original reachable history contained exactly one generated interpreter-cache file:

| Path | Object | First introduced | Reachability |
|---|---|---|---|
| `scripts/__pycache__/validate_artifact.cpython-313.pyc` | blob `b193f1187f9d05777badbcade8096ea22f7baf73` (11,463 bytes) | `524ce44d3c7fb2f4c075b3200509b2a2d87c40c7` (`Pilot workflow validated`) | Present from the first commit through original Root A HEAD |

The associated tree object was `4f6dd6f4686a75ebb4d558b7e6f996f32de0a16c` at `scripts/__pycache__`. No other committed `__pycache__` content, `*.pyc`, or `*.pyo` path was found. No broader generated-artifact removal was performed.

## Sanitization

### Reason

Python bytecode is generated runtime cache, not authoritative KGI source, and was not suitable for GitHub publication. The original history remains intact in Root A and in the verified byte-exact bundle; only an isolated copy was rewritten for remote preservation.

### Method

`git-filter-repo` was not installed. A clone was created from the verified local bundle at an isolated temporary path, and Git's deterministic `filter-branch` index filter removed only the exact discovered file from every commit:

```text
git filter-branch --force \
  --index-filter 'git rm --cached --ignore-unmatch scripts/__pycache__/validate_artifact.cpython-313.pyc' \
  --tag-name-filter cat -- --all
```

No commit was combined or squashed. Commit subjects and ordered ancestry were preserved. All 16 commits on the historical line were rewritten because the cache blob existed from the initial commit onward.

| Item | SHA |
|---|---|
| Original Root A HEAD | `993fabce1e82836b9651c6b92cfc368e535b47fb` |
| Rewritten sanitized HEAD before ignore-rule commit | `88cab501667db721a70e9298dd2248c2e0844016` |
| Separate recurrence-protection commit | `e7e256ee1fc5473c1a804d7ce81c05e0eeb1266d` (`Ignore generated Python bytecode`) |
| Final sanitized HEAD | `e7e256ee1fc5473c1a804d7ce81c05e0eeb1266d` |

The original `.gitignore` already contained `__pycache__/` and `*.pyc`. The final preservation commit added only `*.pyo`.

### Verification

- No path containing `__pycache__` is reachable from the final sanitized HEAD.
- No `*.pyc` path is reachable from the final sanitized HEAD.
- No `*.pyo` path is reachable from the final sanitized HEAD.
- The sanitized pre-ignore tip and original Root A tip have identical file modes, paths, and blob IDs after excluding the generated cache path and `.gitignore` from the comparison.
- The pre-ignore sanitized `.gitignore` is byte-identical to the original `.gitignore`.
- The final sanitized tip differs additionally only by the separately committed `*.pyo` ignore rule.
- There are no unexplained project-content differences.

## Remote preservation

| Item | Verified state |
|---|---|
| Recovery branch | `recovery/chat-sorter-sanitized-pre-reconciliation-20260825` |
| Recovery branch SHA | `e7e256ee1fc5473c1a804d7ce81c05e0eeb1266d` |
| Push mode | New branch, normal non-force push |
| Live remote verification | PASS — `git ls-remote` returned the final sanitized HEAD for the recovery ref |
| Live GitHub `main` after recovery push | `196f3de1d1277901c2912a895aa0a387e86a4da7` |

GitHub `main` was not pushed, merged, rebased, reset, or otherwise modified.

## Provenance mapping

The mapping was established by ordered linear ancestry after a no-squash rewrite, identical subjects, and per-commit tree comparison. For every mapped commit, the original and rewritten tree differ solely by removal of the generated cache file. Confidence is **CONFIRMED**.

Foundational commits before the 13 Root-A-only commits map as follows:

| Original | Sanitized | Subject |
|---|---|---|
| `524ce44d3c7fb2f4c075b3200509b2a2d87c40c7` | `77425ca28f96e459bf2db56e95901b9ce83fc04a` | Pilot workflow validated |
| `a418d1acd6a7c8dae540eaa7bf55b8197bbb2475` | `5d205532e16627abd713fb4b57a5be7b2dafe343` | Add repository ignore rules |
| `be59e06c76c0f16b03032a7f4d4b4bed41892140` | `a8aca1719adcf4d7a5d26b3013b983d5aa837006` | Define KGI charter |

The required 13-commit map is also recorded in `reports/KGI_Original_to_Sanitized_Commit_Mapping_2026-08-25.csv`.

| Original commit | Sanitized commit | Subject | Tree change limited to cache removal |
|---|---|---|---|
| `4280559d6c85964c9083d8209b4871695b257a34` | `7259d15c577e09be2109f6b955c55f620af3ea85` | Process CHAT-000002 drift audit evidence | YES |
| `80ffb0aa222dedd61b5311643a30f0bb6ac8d090` | `9e219ccaacc6c60303e15a145da9e665470c07c6` | Process CHAT-000003 infrastructure synthesis evidence | YES |
| `4ce6ae7f34afe75dbffe115a17c6dd516e8824d8` | `a2c686d4302b593f6de32d9a69493fad2830dbd4` | Process CHAT-000004 sales system evidence | YES |
| `f9c9d06aebc79c25b3944e5e682c1b8ae59f16c1` | `7a9ff49d9ce94a30af2da522bf54ce223a590ad7` | Process CHAT-000005 and CHAT-000006 governance evidence | YES |
| `9bff94e95ee1b37eab5750ea9ff4db9b7f8cc75a` | `bb17d123a18eee5fc83c3b7bf6f577a16ca731c6` | Process CHAT-000007 and CHAT-000008 evidence | YES |
| `487c0ab9f3156d52630b846ce7d8d03e08bb18be` | `f1b7b5e3c1da94c08b7402d8eeec29f9601ee5d1` | Process CHAT-000009 export workflow evidence | YES |
| `967960d2c70a5e2b18fc793b285b41d32867e7ed` | `6a1c2c24a0158f3de862aa2ca59116d25c1b644d` | Process CHAT-000010 grant governance evidence | YES |
| `0fcf3f2aab32b03605b31bf9daed27095a68ed50` | `2d0f76638ce3570319711927e898ec2f2d0b3975` | Process CHAT-000011 ecosystem governance evidence | YES |
| `b3d2ae6871a30a2a18b1a58adb5e5141e95bbe38` | `c3a1a1b41c48b2b8312ce5d56a49cb950fa1581b` | Process CHAT-000012 voice workflow evidence | YES |
| `624e2758d621524b97f2d086ffd9c6fe764575c1` | `7b18f046343a7fd383b57f5c287cf195e95a59f0` | Process CHAT-000013 Phone_Mirror handoff evidence | YES |
| `298d340e778b589e52d9a11869d694d1e1c96443` | `6ae94a50333303e09256cd67e20d94cfb863d45e` | Process CHAT-000014 scope boundary evidence | YES |
| `97026dee08b783c84b95e5d5b90a6fa2d2db0e50` | `fd4395ce3a13359ab6a6197caf9fbd686d3bcced` | Process CHAT-000015 shade barrier planning evidence | YES |
| `993fabce1e82836b9651c6b92cfc368e535b47fb` | `88cab501667db721a70e9298dd2248c2e0844016` | Create 15-chat governance checkpoint review | YES |

## Original-history comparison with current main

The comparison used the byte-exact original Root A history retained in the temporary repository's rewrite backup ref and live GitHub `main` fetched only into that temporary repository. Neither original KGI repository was fetched or changed.

| Measure | Result |
|---|---|
| Original Root A HEAD | `993fabce1e82836b9651c6b92cfc368e535b47fb` |
| Current GitHub main | `196f3de1d1277901c2912a895aa0a387e86a4da7` |
| Original common ancestor | `be59e06c76c0f16b03032a7f4d4b4bed41892140` |
| Original Root-A-only commits | 13 |
| Current-main-only commits | 3 |
| Root-A-only tip paths | 95 |
| Current-main-only tip paths | 0 |
| Common paths changed differently | `README.md` |

### Major Root-A-only implementation

- 56 lifecycle artifacts: archive records, extraction reports, review records, and routing packets for `CHAT-000002` through `CHAT-000015`.
- 14 raw source-evidence chats for `CHAT-000002` through `CHAT-000015`.
- 14 registration manifests for `CHAT-000002` through `CHAT-000015`.
- Nine governance findings (`GOVFIND-000001` through `GOVFIND-000009`).
- Two governance checkpoint/review records (`GOVREVIEW-000001` and `GOVREVIEW-000002`).

The original generated bytecode path is included in the 95 original Root-A-only paths but is excluded from the sanitized recovery branch.

### Major current-main-only material

Current `main` has no path absent from Root A. Its unique work consists of three commits that substantially expand the shared `README.md` into current KGI overview, authority, architecture, validated-foundation, status, planned-knowledge, and continuity documentation. This documentation is newer and differs from Root A's minimal README.

### Unresolved reconciliation questions

- How should the 13 historical implementation commits be integrated with the three current-main README commits while retaining provenance?
- Which portions of current `README.md` and historical implementation evidence constitute the intended official combined state?
- Should raw conversation evidence remain in the canonical repository, move to a separately governed evidence store, or receive additional access controls?
- How should the sanitized lineage be related to the original annotated `mvs-pilot-validated` tag during eventual reconciliation?
- Should reconciliation use a reviewed content transplant, a merge with explicit history documentation, or another provenance-preserving method?

No answer is selected in this preservation pass.

## Targeted publication-risk screen

The repeated targeted screen of all commits reachable from the final sanitized HEAD found:

- no high-confidence private-key marker;
- no high-confidence AWS, GitHub, OpenAI-style, Google-style, or Slack-style access token;
- no high-confidence credential/password assignment;
- no email-address pattern;
- no phone-number pattern;
- no remaining Python cache path; and
- no suspiciously large binary blob.

The largest remaining reachable blob is a 26,093-byte ordinary raw-text project evidence file. This is a targeted obvious-risk screen, not a guarantee of perfect secret detection. Ordinary KGI project artifacts were not treated as blockers merely because they contain project evidence.

## Safety and preservation status

- Root A remains clean at `993fabce1e82836b9651c6b92cfc368e535b47fb`.
- Root B remains clean at `196f3de1d1277901c2912a895aa0a387e86a4da7`.
- Root A was not fetched, rewritten, committed, merged, rebased, or checked out.
- Root B was not fetched, rewritten, committed, merged, rebased, or checked out.
- All rewriting and remote comparison occurred in the isolated temporary repository.
- No original file or directory was moved, renamed, replaced, or deleted.
- No merge, rebase, cherry-pick, or reconciliation occurred.
- KGI historical work is now protected by both the verified byte-exact local bundle and the verified sanitized GitHub recovery branch.
- KGI remains unresolved and must not be marked fully reconciled.
