# Portfolio Inventory Scope Correction — 2026-08-25

## What the August 23 inventory covered

The August 23 reports correctly described the repository root known at that time: `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/` (now Root B). They found 20 immediate directories, one loose file, 51 valid Git repositories, two invalid/empty `.git` markers, and eight immediate non-Git project/workspace directories. Their GitHub reconciliation used the recorded 36-repository owner inventory and classified 21 as locally represented and 15 as GitHub-only.

Those reports remain valid evidence for their stated scope and date. They were not, however, a complete inventory of all local project storage because Root A had not yet been identified:

`/home/deck/Old-Drive-Import/Additional-Top-Level/Project_repositories/`

## Additional evidence discovered on August 25

Root A contributes:

- 31 immediate directories and 20 immediate loose files;
- 294 `.git` markers: 273 valid repositories with a commit and 21 invalid/empty/unborn markers;
- 246 valid repositories under the explicit third-party acquisition collection `acquire/`;
- 1,222 symlinks, including four broken links;
- 2,577 archive files;
- multiple non-Git user project trees, partial copies, corpora, runtime environments, and historical-evidence collections.

The unified count is therefore **325 valid Git repositories** (273 A + 52 B) and **21 invalid/empty/unborn markers**, all in Root A. Root B now has 52 valid repositories and no invalid marker: `Project_Cleanup`, which was an empty marker during the August 23 snapshot, is now valid, and the former empty `StarCraft/.git` marker is no longer present. These are post-snapshot state changes, not August 23 counting errors.

At the logical-project level, Root A newly proves local representation for two formerly GitHub-only identities: CICS (`chat_intelligence_and_continuity_system`) and Gods and Men. It also proves previously unknown aliases/copies for KGI (`chat_sorter`), PEIS (historical remote name), DAIGRI/UMB, ALIP, DAIDP/AI Computer Diagnostician, AFGI/DAFOS, DMIPI/Aletheia Forensis, and blaineai.me. Storage Audit is one newly discovered standalone project identity with no proven GitHub repository. The 36-repository reconciliation changes from **21 represented / 15 GitHub-only** to **23 represented / 13 with no proven local representation**, while DAIDP/DAIOP, AFGI/GFOS, and `mod_ultimate` remain identity-ambiguous.

## Prior conclusions that require revision

1. **Knowledge Governance Infrastructure:** Root B is not the only or most complete local state. Root A `chat_sorter` is the same identity, shares the first three commits, and then diverges with 13 local commits and substantial processed evidence absent from Root B/live GitHub.
2. **CICS:** It is no longer “GitHub only.” Root A contains a large non-Git implementation/corpus/runtime estate across several partial copies.
3. **Gods and Men:** It has a Root A placeholder representation, although no substantive bytes.
4. **DAIGRI/UMB and integrated projects:** Root A contains the historical umbrella copy and unique DAIDP runtime evidence. Root B remains the preferred future canonical root but is not automatically authoritative.
5. **PEIS:** Root A is a historical Git copy under the old remote name; Root B is three commits newer in the same tracked history, while A retains runtime/output evidence.
6. **blaineai.me:** Root A contains a distinct older site implementation and cross-project raw chats; Root B is newer but not a complete substitute.
7. **The “complete inventory” label:** It must be read as complete for the then-known Root B scope. The August 25 unified reports supersede it as the current portfolio inventory without deleting or rewriting the historical reports.

No August 23 checkbox or report is invalidated merely by the expanded scope. The appropriate correction is a qualification note and this superseding evidence set.
