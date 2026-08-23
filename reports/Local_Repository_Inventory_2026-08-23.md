# Local Repository Inventory — 2026-08-23

## Scope and evidence rules

This is a read-only evidence snapshot of `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/` taken on 2026-08-23 (America/Phoenix). No repository was fetched, pulled, checked out, reset, cleaned, committed, pushed, moved, renamed, or initialized. Git inspection used `GIT_OPTIONAL_LOCKS=0`. Live endpoints were checked with `git ls-remote`; this changed no local refs.

`A/B` means ahead/behind against the locally stored upstream ref, with the important caveat that several stored refs are stale. `Live` compares the local HEAD to the branch SHA returned by `ls-remote`. `S/U/?` means staged/unstaged/untracked file counts. `Local-only` is `git rev-list --count HEAD --not --remotes`, so it is proof relative to locally stored remote refs, not proof against a live remote whose objects have not been fetched.

The recursive filesystem walk encountered permission denials in 45 MySQL/log subtrees under `Azerothcore/azerothcoreb/linux/`. No `.git` directory was observed above those denied leaves, but repositories hidden inside unreadable leaves cannot be ruled out. The scan found 2,753 symlinks (2,744 under `Azerothcore`, 9 under `blAIne_Townstar_Console`), including 57 broken links. Most are Proton/Wine device links; four addon links and one configured local Git remote point at the missing old root `/run/media/deck/blAIne-476GB-SAM/Azerothcore`.

## Headline inventory

- Immediate children of the canonical root: 20 directories and one loose file (`README.md`).
- Valid Git repositories: **51**.
- Invalid/empty `.git` directory markers: **2** (`Project_Cleanup`, `StarCraft`).
- Immediate non-Git project/workspace directories: **8**.
- Dirty valid repositories: **10**; none has staged changes.
- Repositories with proven local-only commits: **4**.
- Detached HEAD repositories: **17**.
- Valid repositories with no `origin`: **5**; two use a differently named `upstream`, three have no usable network remote.
- All 32 unique network endpoints tested were reachable. The empty `Project_Cleanup` endpoint was reachable with zero refs.

## Canonical-root immediate children

| Child | Type | Evidence / disposition |
|---|---|---|
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore` | Non-Git workspace containing 33 Git repositories | 151+ GB combined outer/nested environment; has duplicated intake, upstream, governance, derived, quarantine, runtime, database, and build trees. High-risk reconciliation area. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Project_Cleanup` | Non-Git project; empty `.git` marker | One 21,693-byte action list plus empty `.agents`, `.codex`, and `.git` directories before this report workspace was created. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/StarCraft` | Non-Git project; empty `.git` marker; 3 nested Git tools | 598 files, about 12 MB; contains reference maps, newly generated extraction/build artifacts, and third-party tools. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blAIne_Townstar_Console` | Git repository | Dirty; 23 unstaged tracked files and 32 untracked project files; ignored `node_modules`, `dist`, and `.tooling` are present. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blAIne_av_studio` | Git repository | Clean; ignored build trees are present. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blainesmith33` | Git repository, no remote | Clean; one commit not represented by any local remote ref. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/career-knowledge-framework` | Git repository | Clean; live `main` differs from the stale local tracking ref. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/engineering-rag-corpus` | Git repository, no remote | Clean; three commits not represented by any local remote ref. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/fire-tv-sloane-offline-kit` | Non-Git project bundle containing one Git repository | 138 files, about 893 MB; firmware/OS images, documentation, downloads, logs, an extracted package, and `amonet-sloane`. Likely local representation of `fire_tv_custom_os`, but not a clone of it. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/gameplay_media_production_and_control_system` | Git repository | Clean and live-current. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/governed-azure-ai-lab` | Non-Git project | 16 files, about 128 KB; substantive charter and structured docs. Strong name/content match to `governed_azure_ai_lab`. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/human-capability-project` | Git repository | Clean and live-current. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/knowledge-governance-infrastructure` | Git repository | Clean, but live `main` differs from the stale local tracking ref. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/movie_library` | Git repository | Dirty; one unstaged script and five untracked project artifacts. Live `main` differs from stale local tracking ref. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/personal-engineering-intelligence-system` | Git repository | Clean, but live `main` differs from stale local tracking ref. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/professional-services-framework` | Git repository | Dirty; two untracked governance documents. No configured upstream; live `main` differs from local HEAD. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/rag-data` | Non-Git data/project workspace containing one Git snapshot | 1,132 files, about 52 MB; RAG experiments and an embedded official AzerothCore wiki snapshot. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/truetrace_artifact_intelligence_platform` | Empty non-Git project placeholder | Zero files; name matches the GitHub repository. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/umb-governance-stack` | Git repository containing ordinary subprojects | Clean; contains `ai-lab-infrastructure-program`, `ai-financial-governance-infrastructure`, `deterministic-ai-infrastructure-diagnostics-platform`, and `deterministic-media-integrity-processing-infrastructure`. Live `main` differs from stale local tracking ref. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/website` | Non-Git container containing one Git repository | Contains `blaineai.me`; two untracked planning documents are inside the nested repository. |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/README.md` | Loose root file | Root boundary/index document; it says this directory is for project repositories only. |

## Project_Cleanup path and collision finding

The path named as the current source, `/run/media/deck/blAIne-476GB-SAM/blAIne/Project_Cleanup/`, **does not exist**. The canonical target `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Project_Cleanup/` already existed at discovery time. Its pre-report contents were exactly:

- empty directory `.agents/`
- empty directory `.codex/`
- empty directory `.git/` (not a valid repository)
- `Governance_Continuity_Program_Master_Action_List.md` (21,693 bytes; 798 lines)

The action list was read completely. No checkbox was changed. Because the asserted source path is absent, there is currently nothing that can be moved from it. If that source later reappears, moving it to the canonical target would collide with an existing directory and must be reconciled file-by-file. Creating reports at the absent path would have recreated the source directory and obscured this evidence, so the reports were placed in the existing canonical folder.

The GitHub endpoint `git@github.com:blainesmith33/Project_Cleanup.git` is reachable and returned zero refs, confirming the stated empty-remote baseline.

## Git repository inventory

### AzerothCore workspace repositories (33)

| Absolute path | Branch @ HEAD | Upstream; local A/B | S/U/?; local-only | Remote(s) and live relationship | Tags | Latest local commit |
|---|---|---|---|---|---:|---|
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/governance` | `main` @ `5edf4d5a65c6` | `origin/main`; 1/0 | 0/0/0; **1** | `origin=git@github.com:blainesmith33/blaine-azerothcore.git`; reachable; live `main=fe8b078de121`, local ahead 1 | 0 | 2026-07-20 — governance: establish AI integration policy |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260716/addons/raw/WorldOfWarcraftInterface` | `Behemoth-3.3.5` @ `7d9278cc9ceb` | `origin/Behemoth-3.3.5`; 0/0 | 0/**1242**/0; 0 | `origin=https://dev.azure.com/Battlemanson/Gaming/_git/WorldOfWarcraftInterface`; reachable; exact branch SHA | 0 | 2025-11-15 — Update Healbot |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260719/mods/arac/upstream/mod-arac` | `master` @ `3f605e09c656` | `upstream/master`; 0/0 | 0/0/0; 0 | no `origin`; `upstream=https://github.com/heyitsbench/mod-arac.git`; reachable; exact HEAD | 1 | 2025-07-25 — Default Totems for all non-base races (#37) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin` | `master` @ `818ab38c0b2d` | `upstream/master`; 0/0 | 0/0/0; 0 | no `origin`; `upstream=https://github.com/heyitsbench/mod-worgoblin.git`; reachable; exact HEAD | 2 | 2026-04-03 — Account for change in immunity columns for creature_template query |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260720/client-tools/consoleport/backups/20260720-073514/addons/ConsolePort` | `master` @ `b1f97e7e94bb` | `origin/master`; 0/0 stale | 0/**277**/0; 0 | `origin=https://github.com/seblindfors/ConsolePort.git`; reachable; live `master=a3e311cc2376`, relation unknown without fetch | 313 | 2025-12-12 — Update TOC for MoP |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260720/mods/ollama-chat/upstream/mod-ollama-chat` | `main` @ `8ba5e791f0a8` | `origin/main`; 0/0 | 0/0/0; 0 | `origin=https://github.com/DustinHendrickson/mod-ollama-chat.git`; reachable; exact | 3 | 2026-04-26 — fixed formatter issues (#143) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260720/mods/playerbots/upstream/azerothcore-wotlk-playerbot` | `Playerbot` @ `bf25eae704f5` | `origin/Playerbot`; 0/0 stale | 0/0/0; 0 | `origin=https://github.com/mod-playerbots/azerothcore-wotlk.git`; reachable; live branch `9fb906bb7296`, relation unknown | 0 | 2026-07-17 — Merge pull request #226 |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260720/mods/playerbots/upstream/mod-playerbots-wiki` | `master` @ `ce7f7f9f7d21` | `origin/master`; 0/0 stale | 0/0/0; 0 | `origin=https://github.com/mod-playerbots/mod-playerbots.wiki.git`; reachable; live `8ce104965935`, relation unknown | 0 | 2026-07-10 — added dungeon clear module |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/intake/20260720/mods/playerbots/upstream/mod-playerbots` | `master` @ `3fa1c1e49f8f` | `origin/master`; 0/0 stale | 0/0/0; 0 | `origin=https://github.com/mod-playerbots/mod-playerbots.git`; reachable; live `5397110cba48`, relation unknown | 0 | 2026-07-18 — Merge pull request #2580 |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/quarantine/wargoblin-invalid-20260719-015926/repositories/derived/azerothcore-wotlk-wargoblin` | detached @ `34a8bd6655c0` | none | 0/0/0; 0 | `origin=https://github.com/azerothcore/azerothcore-wotlk.git`; reachable; live HEAD differs, relation unknown | 16 | 2026-07-15 — fix(Core/Calendar): correct malformed mail subject… (#26615) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/private/quarantine/wargoblin-invalid-20260719-015926/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-ah-bot-plus` | detached @ `1822d96072a5` | none | 0/0/0; 0 | `origin=https://github.com/NathanHandley/mod-ah-bot-plus.git`; reachable; live HEAD `f685832994c8`; local behind 2 | 0 | 2026-02-13 — Fix typo in mod_ahbot.conf.dist comments |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/creators/blaine-compainion-control` | `main` @ `ea8ecb3f4c30` | `origin/main`; 0/0 | 0/0/0; 0 | `origin=git@github.com:blainesmith33/blaine-compainion-control.git`; reachable; exact | 0 | 2026-07-28 — feat: add macro-backed companion actions |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-arac` | detached @ `34a8bd6655c0` | none | 0/0/0; 0 | `origin=https://github.com/azerothcore/azerothcore-wotlk.git`; reachable; live HEAD differs, relation unknown | 16 | 2026-07-15 — Calendar fix (#26615) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-arac/modules/mod-ah-bot-plus` | detached @ `1822d96072a5` | none | 0/0/0; 0 | NathanHandley `mod-ah-bot-plus`; reachable; local behind 2 | 0 | 2026-02-13 — Fix typo in comments |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-compainion` | detached @ `34a8bd6655c0` | none | 0/0/0; 0 | `origin=/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla`; **missing local path** | 16 | 2026-07-15 — Calendar fix (#26615) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-compainion/modules/mod-compainion` | `main` @ `1175ac3840ec` | `origin/main`; 0/0 | 0/0/0; 0 | `origin=git@github.com:blainesmith33/mod-compainion.git`; `vanilla-local=/run/media/deck/blAIne-476GB-SAM/Azerothcore/.../mod-compainion` (missing); origin reachable/exact | 0 | 2026-07-28 — docs: record verified milestone 0.3A state |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-faction-free` | detached @ `34a8bd6655c0` | none | 0/**1**/**8**; 0 | `origin=https://github.com/azerothcore/azerothcore-wotlk.git`; reachable; live HEAD differs, relation unknown | 16 | 2026-07-15 — Calendar fix (#26615) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-faction-free/custom/faction-free/upstream` | detached @ `14c62fee2f97` | none | 0/0/0; 0 | `origin=https://github.com/gitdalisar/mod-Faction-Free.git`; reachable; exact | 0 | 2025-09-03 — Merge pull request #26 |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-faction-free/modules/mod-ah-bot-plus` | detached @ `1822d96072a5` | none | 0/0/0; 0 | NathanHandley `mod-ah-bot-plus`; reachable; local behind 2 | 0 | 2026-02-13 — Fix typo in comments |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-faction-free/modules/mod-ale` | detached @ `9e5b8c66efeb` | none | 0/0/0; 0 | `origin=https://github.com/azerothcore/mod-ale.git`; reachable; live HEAD differs, relation unknown | 0 | 2026-07-15 — fix(PlayerMethods): corrected SetSkill argument order (#391) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-ultimate` | detached @ `34a8bd6655c0` | none | 0/0/0; 0 | AzerothCore core; reachable; live HEAD differs, relation unknown | 16 | 2026-07-15 — Calendar fix (#26615) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-ultimate/modules/mod-ah-bot-plus` | detached @ `1822d96072a5` | none | 0/0/0; 0 | NathanHandley `mod-ah-bot-plus`; reachable; local behind 2 | 0 | 2026-02-13 — Fix typo in comments |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-vanilla` | `feature/mod-compainion-v0.1` @ `34a8bd6655c0` | none; local branch has no remote counterpart | 0/0/**1**; 0 | AzerothCore core; branch absent remotely; untracked replaced-module repository | 16 | 2026-07-15 — Calendar fix (#26615) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-ah-bot-plus` | detached @ `1822d96072a5` | none | 0/0/0; 0 | NathanHandley `mod-ah-bot-plus`; reachable; local behind 2 | 0 | 2026-02-13 — Fix typo in comments |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-vanilla/modules/mod-compainion` | `main` @ `ae3c79a52f35` | none | 0/0/0; **2** | no remotes; its HEAD is an ancestor of the origin-backed copy by 6 commits | 0 | 2026-07-21 — feat: add short companion command aliases |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-vanilla/replaced-modules/mod-ah-bot-wrong-20260717-161915` | detached @ `a680cc1c9829` | none | 0/0/0; 0 | `origin=https://github.com/azerothcore/mod-ah-bot.git`; reachable; exact | 0 | 2025-11-08 — Update z_filter_disabled_and_trash.sql (#161) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-wargoblin` | detached @ `34a8bd6655c0` | none | 0/0/0; 0 | AzerothCore core; reachable; live HEAD differs, relation unknown | 16 | 2026-07-15 — Calendar fix (#26615) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-ah-bot-plus` | detached @ `1822d96072a5` | none | 0/0/0; 0 | NathanHandley `mod-ah-bot-plus`; reachable; local behind 2 | 0 | 2026-02-13 — Fix typo in comments |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/azerothcoreb/repositories/upstream/azerothcore-wotlk` | detached @ `34a8bd6655c0` | none | 0/0/0; 0 | AzerothCore core; reachable; live HEAD `ca8e6d78dee1`, relation unknown | 16 | 2026-07-15 — Calendar fix (#26615) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/governance` | `main` @ `fe8b078de121` | `origin/main`; 0/0 | 0/0/0; 0 | `origin=git@github.com:blainesmith33/blaine-azerothcore.git`; reachable; exact | 0 | 2026-07-15 — Record clean AzerothCore image validation |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/private/intake/20260716/addons/raw/ConsolePort` | `master` @ `b1f97e7e94bb` | `origin/master`; 0/0 stale | 0/**277**/0; 0 | ConsolePort origin; reachable; live `master` differs, relation unknown | 313 | 2025-12-12 — Update TOC for MoP |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/private/intake/20260716/addons/raw/WorldOfWarcraftInterface` | `Behemoth-3.3.5` @ `7d9278cc9ceb` | `origin/Behemoth-3.3.5`; 0/0 | 0/**1242**/0; 0 | Azure origin; reachable; exact branch SHA | 0 | 2025-11-15 — Update Healbot |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/Azerothcore/repositories/upstream/azerothcore-wotlk` | detached @ `34a8bd6655c0` | none | 0/0/0; 0 | AzerothCore core; reachable; live HEAD differs, relation unknown | 16 | 2026-07-15 — Calendar fix (#26615) |

### Other repositories (18)

| Absolute path | Branch @ HEAD | Upstream; local A/B | S/U/?; local-only | Remote and live relationship | Tags | Latest local commit |
|---|---|---|---|---|---:|---|
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/StarCraft/tools/StormLib` | `master` @ `c430a0c7ffc1` | `origin/master`; 0/0 | 0/0/0; 0 | `https://github.com/ladislav-zezula/StormLib.git`; reachable/exact | 0 | 2026-08-18 — Merge pull request #447 |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/StarCraft/tools/mpyq` | `master` @ `6bfba18ec403` | `origin/master`; 0/0 | 0/0/0; 0 | `https://github.com/eagleflo/mpyq.git`; reachable/exact | 0 | 2021-03-02 — Add Python 3.9 to tests |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/StarCraft/tools/pwexplode` | `master` @ `4cd5ea130e7f` | `origin/master`; 0/0 | 0/0/0; 0 | `https://github.com/Schallaven/pwexplode.git`; reachable/exact | 0 | 2022-10-06 — Added sourcekris as contributor in main script |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blAIne_Townstar_Console` | `main` @ `842326667f35` | `origin/main`; 0/0 stale | 0/**23**/**32**; 0 | `https://github.com/blainesmith33/blaine-townstar-console.git`; reachable; live `79ba94e9a45d`, relation unknown | 0 | 2026-07-16 — Establish verified Townstar Console scaffold |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blAIne_av_studio` | `gacp/...luminance...20260813` @ `a1a0455d3899` | matching origin branch; 0/0 | 0/0/0; 0 | `https://github.com/blainesmith33/blAIne_av_studio.git`; reachable/current branch exact | 0 | 2026-08-13 — Correct wordmark luminance continuity |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/blainesmith33` | `main` @ `96d36229e40f` | none | 0/0/0; **1** | no remotes; matching GitHub repository exists per baseline | 0 | 2026-06-21 — profile: establish blAIne mission |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/career-knowledge-framework` | `main` @ `a8f0cfc0df59` | `origin/main`; 0/0 stale | 0/0/0; 0 | `git@github.com:blainesmith33/career-knowledge-framework.git`; reachable; live `6f1939c05cd2`, relation unknown | 0 | 2026-06-30 — Complete CKF Architecture v1 |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/engineering-rag-corpus` | `main` @ `a69f3f70a101` | none | 0/0/0; **3** | no remotes; matching GitHub repository exists per baseline | 0 | 2026-07-21 — Calibrate AzerothCore retrieval abstention |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/fire-tv-sloane-offline-kit/amonet-sloane` | `mt8173-sloane` @ `6123fa42a6b1` | `origin/mt8173-sloane`; 0/0 | 0/0/0; 0 | `https://github.com/chaosmaster/amonet-sloane.git`; reachable/exact | 0 | 2021-02-14 — Wait for device to reboot |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/gameplay_media_production_and_control_system` | `main` @ `ef0a90d56f27` | `origin/main`; 0/0 | 0/0/0; 0 | GitHub SSH/443 origin; reachable/exact | 0 | 2026-08-04 — Merge existing project history with initial scaffold |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/human-capability-project` | `main` @ `c867081535fa` | `origin/main`; 0/0 | 0/0/0; 0 | GitHub origin; reachable/exact | 0 | 2026-06-28 — Restructure THCP for collaborative research community |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/knowledge-governance-infrastructure` | `main` @ `2fe90a5f119e` | `origin/main`; 0/0 stale | 0/0/0; 0 | GitHub origin; reachable; live `196f3de1d127`, relation unknown | 1 | 2026-06-11 — Update README.md |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/movie_library` | `main` @ `5f9dd8a4f3a5` | `origin/main`; 0/0 stale | 0/**1**/**5**; 0 | GitHub SSH/443 origin; reachable; live `24e9f0ed148a`, relation unknown | 0 | 2026-08-04 — Merge remote-tracking branch origin/main |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/personal-engineering-intelligence-system` | `main` @ `5fa92afac9a4` | `origin/main`; 0/0 stale | 0/0/0; 0 | GitHub origin; reachable; live `4614134504db`, relation unknown | 0 | 2026-06-11 — Create README.md |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/professional-services-framework` | `main` @ `181bfc40a9f0` | none | 0/0/**2**; 0 | GitHub origin; reachable; live `ba65ffb4a640`, relation unknown | 0 | 2026-07-13 — Record micro blAIne Phase 2 integration research |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/rag-data/engineering-rag/sources/official_docs/azerothcore_wiki_official/snapshot` | detached @ `7d540fc7e683` | none | 0/0/0; 0 | `https://github.com/azerothcore/wiki.git`; reachable; live HEAD differs, relation unknown | 14 | 2026-07-21 — document ACCOUNT_FLAG_COLLECTOR behavior (#1250) |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/umb-governance-stack` | `main` @ `6ae6d424d039` | `origin/main`; 0/0 stale | 0/0/0; 0 | GitHub origin; reachable; live `f445569e64c8`, relation unknown | 2 | 2026-06-11 — Add blAIne governance infrastructure README |
| `/run/media/deck/blAIne-476GB-SAM/blAIne/repositories/website/blaineai.me` | `main` @ `b761f1bfc8a2` | `origin/main`; 0/0 | 0/0/**2**; 0 | `https://github.com/blainesmith33/blaineai.me_website.git`; reachable/exact | 0 | 2026-08-02 — Initialize blaineai.me website repository |

## Branch and remote-tracking detail

All single-branch repositories have the local branch shown in the tables. Detached repositories still retain the named local branch shown below; HEAD itself is detached.

- `WorldOfWarcraftInterface` copies: local `Behemoth-3.3.5` and `main`; remote-tracking `origin/{Behemoth-3.3.5,Deck-3.5.5,Fix-3.4.1,HEAD,LT,PC,Temp,main}`.
- `ConsolePort` copies: local `master`; remote-tracking `origin/{HEAD,legacy,master,sdl,world}`.
- `mod-arac`: local `master`; `upstream/{HEAD,master}`.
- `mod-worgoblin`: local `master`; `upstream/{HEAD,master,optional-goblin}`.
- Playerbot core: local `Playerbot`; `origin/{HEAD,Playerbot,Playerbot_v16,fix/mmaps-config-overrides-and-aliases,master,test-staging}`.
- Playerbot wiki: local `master`; `origin/{HEAD,master}`.
- `mod-playerbots`: local `master`; `origin/{HEAD,TravelSystem-pr,feature/new_rpg_and_nav_2,feature/new_rpg_and_nav_3,feature/new_rpg_and_nav_3_bash,feature/new_rpg_and_nav_4_bash,feature/new_rpg_and_nav_5_bash,fixGuildArena,master,master_v16,test-staging}`.
- AzerothCore core copies: local branch is generally `master`; the vanilla derived copy also has `feature/mod-compainion-v0.1`. Minimal clones have `origin/master`; several nested derived clones retain `origin/{HEAD,copilot/research-git-commit-identifier,custom,master,revert-25647-fix/proc-phase-order-cast-before-finish}`. The feature branch has no remote counterpart.
- `mod-ah-bot-plus` copies: local `master`; `origin/{Development,HEAD,master}`.
- `mod-compainion` origin-backed copy: local `main`; `origin/{HEAD,main}` and `vanilla-local/{HEAD,main}`. The no-remote copy has local `main` only.
- `mod-Faction-Free`: local `main`; `origin/{HEAD,main}`.
- `mod-ale`: local `master`; `origin/{HEAD,feat/globalevent,feat/pet,feature/gen,master}`.
- Replaced `mod-ah-bot`: local `master`; `origin/{HEAD,chatcommand,master,mute-manager,rework-1,rework-async-auction}`.
- `blAIne_av_studio`: local `main` plus nine `gacp/*` branches, each with a same-named remote-tracking branch. Local `main` is one commit behind its stale `origin/main`; the checked-out luminance branch is live-current.
- All remaining repositories have only the table’s displayed local branch. Their remote-tracking refs are the corresponding `origin/<branch>` plus `origin/HEAD` where present.

## Local-only work requiring preservation

### Proven local-only commits

1. `Azerothcore/azerothcoreb/governance`: one commit (`5edf4d5`) ahead of live `blaine-azerothcore/main`; adds 339 lines across governance policy files.
2. `Azerothcore/.../vanilla/modules/mod-compainion`: two commits relative to its absence of remotes. Its HEAD (`ae3c79a`) is preserved as an ancestor of the origin-backed copy, which is six commits newer, but the no-remote repository still requires deliberate reconciliation.
3. `blainesmith33`: one commit and no configured remote.
4. `engineering-rag-corpus`: three commits and no configured remote.

### Dirty repositories

- Two identical `WorldOfWarcraftInterface` copies: 1,242 unstaged tracked modifications each.
- Two identical `ConsolePort` copies: 277 unstaged tracked modifications each.
- `azerothcore-wotlk-faction-free`: one modified source file and eight untracked port-note/Lua/SQL/upstream paths.
- `azerothcore-wotlk-vanilla`: one untracked replaced-module repository.
- `blAIne_Townstar_Console`: 23 modified and 32 untracked source/docs/test files.
- `movie_library`: modified `scripts/analyze_identity.py` plus five untracked analysis/inventory/report/script artifacts.
- `professional-services-framework`: two untracked Phase 3 governance documents.
- `website/blaineai.me`: two untracked private showcase blueprint documents.

### Live remote mismatch without fetched objects

The checked-out branch SHA differs from the live remote branch in `blAIne_Townstar_Console`, `career-knowledge-framework`, `knowledge-governance-infrastructure`, `movie_library`, `personal-engineering-intelligence-system`, `professional-services-framework`, and `umb-governance-stack`. The live commits are not present locally, so ahead/behind or divergence cannot be proven without a later fetch. Do not treat the local `0/0` values as current for these repositories.

## Relevant ignored/build/cache material

Cleanup-looking material was inventoried but not removed. Notable examples are `blAIne_Townstar_Console/{node_modules,dist,.tooling}`, `blAIne_av_studio/build`, `StarCraft/build`, Python `__pycache__` directories, AzerothCore `var/build`, Docker/buildkit caches, runtime Proton prefixes, MySQL databases, and firmware/download archives. These range from reproducible caches to operational state and must not be bulk-deleted based on name alone.

