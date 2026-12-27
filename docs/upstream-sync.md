# Upstream Sync

This file records the latest verified upstream snapshot used to refresh third-party skills in this repository.

Last checked: 2026-12-28

> Baseline note: the refs in the table identify the snapshots in this repository. When a newer upstream HEAD has identical managed files or could not be synced, the newer ref is recorded in the notes.

| Local skill | Upstream | Ref used | Status / notes |
|---|---|---|---|
| `aihot` | https://aihot.virxact.com/aihot-skill/ | fetched 2026-12-21, sha256 `815a1503` | Could not verify the first-party page on 2026-12-28. TLS handshake failed on repeat requests. Kept the last verified copy. |
| `darwin-skill` | https://github.com/alchaincyf/darwin-skill | `753ad572` | Synced and installed v3.1.0 from 92669bde. Tightens blind verdict checks and prints next steps. |
| `dbs` | https://github.com/dontbesilent2025/dbskill | `bab93c03` | Upstream 25569384 to d102fa09 (v5.1.0). Version and candidate list changed. Written permission required for redistribution. Retained CC BY-NC 4.0 snapshot and customized local v4.1.0. |
| `dbs-content` | https://github.com/dontbesilent2025/dbskill | `bab93c03` | Managed files unchanged from 25569384 to d102fa09. Retained CC BY-NC 4.0 snapshot. |
| `dbs-diagnosis` | https://github.com/dontbesilent2025/dbskill | `bab93c03` | Managed files unchanged from 25569384 to d102fa09. Retained CC BY-NC 4.0 snapshot. |
| `dbskill-knowledge` | https://github.com/dontbesilent2025/dbskill | `bab93c03` | Managed files unchanged from 25569384 to d102fa09. Retained CC BY-NC 4.0 snapshot. |
| `luban-skill` | https://github.com/LearnPrompt/luban-skill | `cea2da33` | Checked; first-party HEAD unchanged |
| `nuwa-skill` | https://github.com/alchaincyf/nuwa-skill | `27dbc718` | Synced v2.0.3 from 03081bf8. Adds speaker attribution guidance and fixes dropped subtitle text. Verified local customizations separately. |
| `obsidian-bases` | https://github.com/kepano/obsidian-skills | `43d0e1fa` | First-party HEAD unchanged. |
| `obsidian-markdown` | https://github.com/kepano/obsidian-skills | `43d0e1fa` | First-party HEAD unchanged. |
| `qiaomu-epub-book-generator` | https://github.com/joeseesun/qiaomu-epub-book-generator | `c558598b` | Checked; first-party HEAD unchanged |
| `shuorenhua` | https://github.com/MrGeDiao/shuorenhua | `74358ec3` | Synced and installed v3.0.1 from 7e4f6e6a. Avoids inventing author experiences and changing who performed an action. |
| `web-access` | https://github.com/eze-is/web-access | `d173a759` | Checked; first-party HEAD unchanged |
| `yao-meta-skill` | https://github.com/yaojingang/yao-meta-skill | `f5d8f681` | First-party HEAD remains `49ce5f23`; the previously identified update remains pending to protect the local SKILL.md rewrite |

Weekly managed pending-source item: `agent-review` (the Skill exists in this repository; a verified first-party URL is still missing).

Historical source leads outside this weekly automation: `guizang-html-ppt`, `guizang-social-card-skill`, `huashu-design`, `yao-expert-skill`, `yao-gametheory-skill`, `yao-tutorial-skill`, `devils-advocate`, `dws`, `fund-investment-strategy`, `getnote`, `hv-analysis`, `khazix-writer`, `xray-book`, `naval-perspective`, `taleb-perspective`, `x-mastery-mentor`. These entries are retained for historical context and are not part of this check.

## 2026-09-28 verification

- All 14 managed skills and the sole rules-card pending-source entry `agent-review` exist. All 10 first-party sources were reachable.
- Found content updates relative to repository baselines in `aihot`, `darwin-skill`, `dbs`, and `shuorenhua`. Only `shuorenhua` was synced and installed; the other three retain the local customizations identified above.
- Backed up the updated repository and installed tree plus metadata in `/tmp/coriaxu-upstreams-20260928/backup`; symlinks are preserved. No user files were deleted. Existing unrelated working-tree edits were left untouched.
- `git diff --check`, updated-Skill basic YAML frontmatter, targeted `./install.sh --dry-run shuorenhua`, and `./install.sh shuorenhua` passed. All 103 installed files/symlinks match the repository, and the three existing shared entries are readable without link changes.
- The complete first-party source passed `automation/check_repo.py` (123 cases). The synced repository passed 92 evaluation unit tests plus 12 runtime tests; no live model evaluation was run.
- Corrected stale Darwin license descriptions in `CREDITS.md` and `docs/origin-audit.md` after checking the existing MIT LICENSE. Other source and license boundaries remain unchanged.
- Repository started on `main`, even with fetched `origin/main` at `2c967c1aab9eaad2d84e3cc617a18d21bc084bfa`. Only this run's four Skill files and three metadata files are eligible for its commit and push.

## 2026-10-05 verification

- All 14 managed skills and `agent-review` exist; all 10 confirmed first-party sources were reachable.
- Newly observed upstream content: `aihot` sha256 `1fe3b86d` (v2.0.0), `dbs` at dbskill `a0e6fa35` (v2.18.45), and `shuorenhua` `e7c2b867` (v2.5.1). The previously pending `darwin-skill` update at `8a8b6625` remains unsynced.
- Synced and installed only `shuorenhua`; its three runtime rule files are unchanged. Backups are in `/tmp/coriaxu-upstreams-20261005/backup`. The local customizations in `aihot`, `darwin-skill`, and `dbs` remain untouched.
- `git diff --check`, updated Skill frontmatter, targeted `./install.sh --dry-run shuorenhua`, actual install, checksum-aware repository-to-hub comparison, and all three shared entry readbacks passed.
- Repository started on `main`, even with fetched `origin/main` at `96c7181e8b20349b489ee40376e8320786677401`; unrelated working-tree changes were left untouched. No attribution or license changes were needed; dbskill CC BY-NC 4.0 boundaries remain intact.

## 2026-10-05 darwin follow-up

- On explicit user request, synced `darwin-skill` from official `55395164` to `8a8b6625` and installed it to the shared hub. Only upstream `SKILL.md` and `references/runtime-neutrality.md` changed; no other managed skills were reinstalled.
- The installed Astra rewrite of `SKILL.md` was saved byte-for-byte at `/Users/surfin/.codex/automations/coriaxu-skills/backups/darwin-skill-astra-20261005/SKILL.md` before replacement. The earlier weekly-run note above records its status at that time.
- `git diff --check`, updated Skill frontmatter, targeted install dry run, actual install, official changed-file equality, checksum-aware repository-to-hub equality, and three shared entry readbacks passed. No broader runtime evaluation was run.

## 2026-10-12 verification

- All 14 managed skills and the sole rules-card pending-source entry `agent-review` exist. All 10 confirmed first-party sources were reachable.
- New first-party refs: dbskill `a0e6fa35` -> `f24ea08a` (v2.18.50), with managed changes in `dbs`, `dbs-content`, and `dbs-diagnosis`; web-access `33eef84a` -> `2c8bf0e1`. The aihot page remains at pending sha256 `1fe3b86d` (v2.0.0). Other first-party refs are unchanged; dbskill-knowledge managed content is unchanged.
- No Skill content was synced or installed. The installed aihot, dbs, dbs-content, dbs-diagnosis, and web-access targets differ from the prior official snapshots or repository copies. The repository dbs also has local changes on upstream-overlapping paths. The installed web-access directory contains a local-only `config.env`, which the current installer would remove. All were protected from overwrite.
- The repository started on `main` even with fetched `origin/main` at `efa899acfa0b200d3886d72de2037da1f18d1c14`. Existing out-of-scope working-tree edits were untouched. No attribution or license change was required.

## 2026-10-12 user-requested follow-up

- On explicit user request after the weekly check, refreshed `aihot`, `dbs`, `dbs-content`, `dbs-diagnosis`, and `web-access` from the confirmed first-party versions above. No new Skill was added to the weekly managed list.
- Before writing, backed up the old repository and installed trees plus this ledger to `/Users/surfin/.codex/automations/coriaxu-skills/backups/20261012-requested-sync/`; verified every backup against its source. The previous custom files remain recoverable there.
- Preserved the dbskill README/LICENSE attribution wrappers and their CC BY-NC 4.0 boundary. The repository and installed managed files match. The installed web-access `config.env` remains byte-for-byte unchanged and outside the public repository.
- `git diff --check`, all five SKILL frontmatter checks, targeted `./install.sh --dry-run`, and installation of four targets through `./install.sh` passed. `web-access` was installed with an equivalent targeted rsync excluding `config.env`, because the installer would delete that user configuration. All five managed installed trees match the repository; all three existing shared entries are readable.
- Updated dbs helper Python files passed syntax checks. The web-access loopback unit tests passed all 135 cases when run with localhost access; the initial sandbox-only run could not bind `127.0.0.1`. No live browser session was started.

## 2026-10-26 verification

- All 14 managed Skill entries and the weekly pending-source entry exist. All 10 confirmed first-party sources were reachable. The aihot page SHA-256 is unchanged.
- Found managed content changes in `dbs`, `dbs-content`, `dbs-diagnosis`, `nuwa-skill`, `shuorenhua`, and `web-access`. Synced and installed the five conflict-free entries; `nuwa-skill` remains at the prior repository ref because its installed copy contains local rewrites. The dbskill knowledge directory is unchanged at the new upstream ref.
- Backed up the previous repository and installed trees for the five updated entries and this ledger under `/Users/surfin/.codex/automations/coriaxu-skills/backups/20261026-weekly-sync/`, with byte-level verification. Existing out-of-scope working-tree changes were left untouched.
- `git diff --check`, five basic YAML frontmatter checks, the targeted installer dry run for four entries, and a protected web-access rsync dry run passed. Installed the four entries through `install.sh`; installed web-access with `config.env` excluded and confirmed unchanged. All five installed trees match repository content (aside from that protected config), and the three shared skill entry links can read them.
- `shuorenhua` structure check passed (123 cases, 60 links) after two links to the excluded `.github` issue template were redirected to its pinned first-party GitHub file; two upstream trailing-space instances were removed mechanically. Eight web-access Node test files passed. The dbs helper Python syntax and targeted handoff discovery check passed. No live browser or model evaluation was run.
- Existing source and license attributions remain current; dontbesilent CC BY-NC 4.0 files were preserved. The repository started on `main`, even with fetched `origin/main`, with no historical unpushed commits.

## 2026-11-02 verification

- All 14 confirmed managed Skill entries and `agent-review` exist. All 10 first-party sources were reachable; the public aihot SKILL.md SHA-256 is unchanged.
- dbskill advanced from `707725c8` to `bab93c03`; managed content changed only in `dbs` and `dbs-diagnosis`. `dbs-content` and `dbskill-knowledge` were checked and left uninstalled. shuorenhua advanced from `e33d5eb6` to `0a001940`; its evaluation tools and documentation changed, while its SKILL.md stayed the same.
- Synced and installed `dbs`, `dbs-diagnosis`, and `shuorenhua` only. Backed up their previous repository and installed trees and this ledger under `/tmp/coriaxu-upstreams-20261102/backup`, with file-level verification before writing. Existing out-of-scope working-tree edits were preserved.
- `nuwa-skill` remains unsynced at repository ref `fe037468`: first-party HEAD `7c7edfeb` is newer, but installed local rewrites still conflict. No automatic replacement or installation was attempted.
- `git diff --check`, three updated-Skill frontmatter checks, targeted `install.sh --dry-run`, actual installation, repository-to-hub tree equality, and all three shared entry readbacks passed. shuorenhua structure check passed (123 cases, 60 links), and 78 relevant unit tests passed; dbs Python helpers compiled. Two excluded issue-template links were pinned to the new upstream ref, and two upstream trailing-space instances were removed mechanically.
- Existing source/license attributions remain current; dontbesilent CC BY-NC 4.0 README/LICENSE wrappers were retained.

## 2026-11-09 verification

- All 14 confirmed managed Skill entries and the existing pending-source entry exist. All 10 first-party sources were reachable. The run began on `main`, aligned with `origin/main`, with no historical unpushed commit.
- Found first-party updates in aihot (SHA-256 `1fe3b86d` -> `dfa82adb`), dbskill (`bab93c03` -> `69e6fab2`), nuwa-skill (`7c7edfeb` -> `5bb9b659` since the prior check), and shuorenhua (`0a001940` -> `9b91ed94`). dbskill managed content changed only in `dbs`; its new license forbids redistribution and packaging without written permission, so the repository and installed pre-change CC BY-NC 4.0 snapshot remain. nuwa-skill remains unsynced because installed local rewrites conflict.
- Synced and installed `aihot` and `shuorenhua` only. shuorenhua now uses the author's three-file runtime directory plus its unchanged root MIT LICENSE; prior development files remain in first-party Git, local Git history and the verified run backup at `/tmp/coriaxu-upstreams-20261109/backup`. Existing out-of-scope working-tree changes were preserved.
- `git diff --check`, two frontmatter checks, targeted `install.sh --dry-run`, actual targeted installation, first-party content equality, repository-to-hub equality, and readback through all three shared entries passed. The author's full-source `automation/check_repo.py` passed 123 cases and 65 links before packaging; no model evaluation was run.
- Updated README, CREDITS and origin-audit to distinguish the retained CC BY-NC 4.0 snapshot from the newly restricted dbskill upstream license.

## 2026-11-16 verification

- All 14 confirmed managed Skill entries and the pending-source entry exist. All 10 first-party sources were reachable. The run began on `main`, aligned with `origin/main`, with no historical unpushed commit. The public aihot SKILL.md SHA-256 is unchanged.
- Found first-party managed content updates in `darwin-skill` (`8a8b6625` to `e7c0e665`), `dbs` (dbskill HEAD `69e6fab2` to `a60d5308`), `nuwa-skill` (`5bb9b659` to `73b6f2d0`), `obsidian-bases` and `obsidian-markdown` (obsidian-skills `3ccff533` to `39812773`), `shuorenhua` (`9b91ed94` to `39809cea`), and `yao-meta-skill` (`f5d8f681` to `49ce5f23`). The other three managed dbskill entries have no content change at the new HEAD.
- Synced and installed only `darwin-skill`, `obsidian-bases`, `obsidian-markdown`, and `shuorenhua`. Obsidian's source directories moved under `plugins/obsidian/skills/`; only the two already-managed Skill directories were copied, preserving local attribution README and identical MIT LICENSE files. Darwin's removed files were replaced by the author's archive and current assets.
- Did not sync `dbs` because the new license prohibits republishing or packaging without written permission; retained the previously licensed snapshot. Did not overwrite `nuwa-skill` or `yao-meta-skill` because their installed trees have local SKILL.md rewrites (and nuwa has other customized files).
- Verified backups of the four pre-update repository and installed trees and this ledger under `/tmp/coriaxu-upstreams-20261116/backup` before writing. Existing out-of-scope working-tree edits were preserved.
- `git diff --check`, four basic YAML frontmatter checks, first-party source equality, targeted installer dry run, actual installation, repository-to-hub equality, and readback through all three shared entries passed. Darwin Python syntax passed; shuorenhua's first-party structure check passed (123 cases / 70 links). No live model evaluation was run.

## 2026-11-23 verification

- Checked all 14 managed skills across 10 first-party sources. All sources were reachable. The pending-source Skill `agent-review` still exists.
- Found new managed content in `darwin-skill`, `dbs`, `nuwa-skill`, and `shuorenhua`. Obsidian's upstream HEAD advanced with no change to either managed Skill.
- Synced and installed `darwin-skill` and `shuorenhua`. The dbskill license and the installed local changes in `nuwa-skill` and `yao-meta-skill` continue to prevent automatic replacement.
- Verified the previous repository and installed trees and ledger backups before writing. Both updated Skills passed `git diff --check`, basic YAML frontmatter checks, first-party file comparison, targeted installer dry run, installation and post-install tree comparison. The three existing shared entries could read both Skills. The Darwin Python file also passed syntax validation.
- The run began on `main` aligned with fetched `origin/main`, with no historical unpushed commits.

## 2026-11-30 verification

- Confirmed all 14 managed Skills against the 10 first-party sources. Only aihot and dbs changed since the previous check. Obsidian's HEAD advanced with identical managed files and license. The pending-source Skill `agent-review` still exists.
- Synced and installed only aihot. The current dbskill license still requires written permission for republication or packaging. Retained the previously licensed dbs snapshot and the installed local customizations in nuwa-skill and yao-meta-skill.
- Verified the pre-update repository and installed backups and the previous ledger before writing. The diff check, YAML frontmatter, first-party byte comparison, targeted installer dry run and real installation, installed tree comparison, and three shared entry readbacks passed. The example AIHOT request with `--compressed` returned HTTP 200.
- The run began on `main`, aligned with fetched `origin/main`, with no historical unpushed commits. Pre-existing changes outside the updated paths were preserved.

## 2026-12-07 verification

- All 10 first-party sources were reachable. Four of 14 managed Skills changed since the prior check. Only agent-review still lacks a confirmed source in the weekly list.
- Synced darwin-skill documentation and shuorenhua revision guidance. Protected installed nuwa-skill edits and kept dbs at its earlier licensed snapshot. The previously deferred yao-meta-skill rewrite remains intact.
- Verified backups, upstream file equality, diff hygiene, YAML frontmatter, targeted dry run and installation, installed tree equality and readability through all three shared entries.
- Started aligned with origin/main at 971baab with no unpushed commits. Preserved unrelated working tree changes.

## 2026-12-07 follow-up

- Updated nuwa-skill from the official v2.0.2 tree. Preserved the local trigger descriptions and research review preference in the installed copy. The Munger and Jobs examples passed the bundled structural checks.
- Installed only the dbs entry locally from bc281d0e with the current license. Removed dbs-save from the local candidate list and verified the installed discovery results exclude it. The repository still distributes the earlier licensed dbs snapshot.

## 2026-12-14 verification

- All 14 managed entries exist. All 10 first-party sources responded. Four managed Skills changed since December 7. The source for agent-review remains pending.
- Synced and installed darwin-skill and shuorenhua. Verified backups, first-party content equality, YAML frontmatter, diff hygiene, targeted installer dry run and installation, installed tree equality, and readability via all three existing shared entries. Darwin's Python script passed syntax validation.
- Deferred nuwa-skill to preserve its installed customizations. Deferred dbs under the current distribution terms and protected its customized personal install. No new upstream changes in yao-meta-skill; the previously deferred local rewrite remains intact.
- Started on main aligned with origin/main at eb0bc119. Existing unrelated edits were preserved.

## 2026-12-21 verification

- Verified 14 managed Skills at 10 first-party sources. Three changed since December 14. The source for agent-review remains pending.
- Both Obsidian trees under plugins/obsidian/skills changed since 9c9560a8. Verified the previous installation before backup and sync. Preserved attribution and verified the MIT license and references. YAML frontmatter, the custom summary example, targeted dry run and installation, directory comparisons and three shared entry checks passed.
- Skipped dbs under the upstream redistribution terms and local customization rule. No new changes to nuwa-skill or yao-meta-skill. Prior deferrals remain in effect.
- Started on main aligned with origin/main at 3ded1160. Preserved unrelated working-tree edits.

## 2026-12-28 verification

- Checked 14 managed entries. Nine GitHub sources responded. The AI HOT page failed TLS negotiation. Four Skills changed since December 21, nine were unchanged and one remains unverified. The source for agent-review is still pending.
- Backed up and updated darwin-skill and shuorenhua. Verified upstream files, YAML frontmatter, script syntax, targeted dry run and install, all 53 installed files and three existing shared entries. Darwin's static check reported no errors. Its trigger warning for shuorenhua was checked against the explicit Chinese examples in the description.
- Skipped nuwa-skill and dbs to protect local changes and respect redistribution terms. The previously deferred yao-meta-skill rewrite remains untouched.
- Started on main aligned with origin/main at a0eb20a4. Preserved unrelated edits.

## 2026-12-28 Nuwa follow-up

- Updated Nuwa after the weekly check. Matched all 188 managed upstream files apart from whitespace cleanup. Archived the 14 retired upstream promotional files outside the repository.
- Preserved the local entry description, conditional research review and all 15 example descriptions. Verified the shared entries, both v2 example structures, and SRT and WebVTT conversion with numeric dialogue and inline labels.
