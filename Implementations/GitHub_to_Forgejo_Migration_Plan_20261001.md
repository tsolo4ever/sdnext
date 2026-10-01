# GitHub to Forgejo Migration Plan

## Objective

Move the 12 remaining private repositories owned by `tsolo4ever` from GitHub to the
private Forgejo namespace `oatiets` at
`http://192.168.4.55:8081/forgejo/`, preserving Git history and verifying the
destination before any GitHub-side retirement action.

The user approved the Git-first migration and local remote cutover. GitHub
repositories were not deleted, archived, renamed, or made inaccessible as
part of this phase.

## Current State

- GitHub CLI authentication is active for `tsolo4ever` with private-repository
  read/write access.
- The initial account inventory contained 24 repositories: 13 private and 11
  public. The user subsequently deleted `myRose` intentionally, leaving 12
  private repositories in migration scope.
- The 12 in-scope repositories total approximately 781 MiB of GitHub-reported
  repository storage before any additional Git LFS or wiki data.
- The destination namespace is `http://192.168.4.55:8081/forgejo/oatiets`.
- Forgejo Git access is authenticated over SSH through the `forgejo-lan` host
  alias and a dedicated Ed25519 key. The connection authenticates as
  `oatiets`.
- The host also serves a Homarr dashboard at `/boards/dashboard` and is
  restricted to the user's VPN/LAN.
- The user accepted the current VPN/LAN-only service exposure for this
  migration. HTTPS and externally routable access remain deferred.
- The user created and migrated the 12 private destination repositories.
- All 12 destination repositories passed Git ref and default-branch
  verification against GitHub before local cutover.
- The Forgejo copy of `3D-Printer-setting` also passed a fresh LFS download and
  SHA-256 verification for all 16 historical LFS objects.
- Seven local checkouts now use Forgejo as `origin` and retain GitHub as the
  `github` fallback remote. Local working files were not modified.
- `EZtap-Keyboard` uses Forgejo as its primary `origin`. GitHub is retained as
  the explicit `github` build mirror and receives pushes only when a GitHub
  Actions build is wanted; no automatic dual-push configuration is present.
- Five repositories have no matching local checkout and required no local
  remote change.
- The current SD.Next worktree has unrelated changes and submodule state; the
  migration must not stage, commit, or alter them.

## Phase 1 Scope: 12 Private Repositories

| Repository | Default branch | Reported size (KiB) |
| --- | --- | ---: |
| `3D-Printer-setting` | `main` | 47,730 |
| `BV-Printer_Worstation` | `main` | 73,669 |
| `EZtap-Keyboard` | `main` | 7,020 |
| `EnigmaEx` | `master` | 7,218 |
| `Personal_MCP` | `main` | 14,924 |
| `ROSE-Login-Manager` | `master` | 14,352 |
| `Random-Projects` | `main` | 74,523 |
| `VibeVoice-with_converter` | `main` | 262,586 |
| `Work-Macros-XLS` | `main` | 292,068 |
| `gear-calculator` | `main` | 21 |
| `sdnext-prompt-manager` | `main` | 1,225 |
| `wumgr-ng` | `master` | 4,558 |

## Execution Result

| Repository | Forgejo verification | Local cutover |
| --- | --- | --- |
| `3D-Printer-setting` | Git refs plus 16 LFS objects verified | Forgejo `origin`; GitHub `github` |
| `BV-Printer_Worstation` | Git refs verified | No local checkout |
| `EZtap-Keyboard` | Git refs verified | Forgejo `origin`; GitHub `github` build mirror; two local branches and divergent `main` backup published |
| `EnigmaEx` | Git refs verified | No local checkout |
| `Personal_MCP` | Git refs verified | Forgejo `origin`; three local commits published |
| `ROSE-Login-Manager` | Git refs verified | Forgejo `origin`; two local commits published |
| `Random-Projects` | Git refs verified | Forgejo `origin`; both local branches track Forgejo |
| `VibeVoice-with_converter` | Git refs verified | No local checkout |
| `Work-Macros-XLS` | Git refs verified | Forgejo `origin`; local `main` remains behind upstream |
| `gear-calculator` | Git refs verified | No local checkout |
| `sdnext-prompt-manager` | Git refs verified | Forgejo `origin`; 13 local commits published |
| `wumgr-ng` | Git refs verified | No local checkout |

The three Forgejo branches advanced by local-only commits intentionally no
longer match the older GitHub branch tips. GitHub remains preserved as the
fallback and was not force-updated.

## Explicitly Out of Scope

- The 11 public repositories. They may be mirrored in a separately approved
  phase after the private migration is validated.
- Deleting, archiving, transferring, renaming, or changing the visibility of
  any GitHub repository.
- Deleting or retiring the GitHub copy of `EZtap-Keyboard` while its build
  still depends on GitHub.
- Changing a local working-copy remote before its corresponding Forgejo
  destination passes verification.
- Migrating GitHub Actions secrets, deploy keys, webhooks, environments,
  branch protection, collaborators, or organization permissions without a
  separate inventory and approval.
- Altering the SD.Next repository or its submodules, except for maintaining
  this migration plan.

## Preconditions

1. Every one of the 12 Forgejo destination repositories exists under `oatiets`, is private,
   uses the exact source name, and is empty. Do not initialize it with a
   README, license, or `.gitignore`.
2. Establish authenticated Forgejo Git access through the current internal
   HTTP endpoint. Keep credentials in a credential helper; never embed them in
   remote URLs, commands, logs, or planning documents.
3. Confirm sufficient Forgejo storage for the Git repositories, LFS objects,
   releases, and future growth.
4. Determine the installed Forgejo version and its supported GitHub migration
   features after authentication is available.
5. Inventory each source for branches, tags, Git notes, Git LFS, submodules,
   wiki content, releases, issues, pull requests, labels, and milestones.
6. Resolve any non-empty or mismatched destination before pushing. Do not
   force-update a destination without separate approval.

## Migration Strategy

### 1. Preflight

- Record source and destination URLs, visibility, default branch, branch and
  tag counts, and source ref SHAs.
- Check for LFS-tracked files and fetch all LFS objects when present.
- Check for submodules and record whether their URLs also need migration.
- Record non-Git project data so the user can choose between Git-only transfer
  and Forgejo's version-dependent GitHub migrator.
- Validate that each destination is empty and private.

### 2. Pilot

- Migrate `gear-calculator` first because it is the smallest repository.
- Transfer normal branches, tags, Git notes when present, and all LFS objects.
- Do not copy GitHub implementation refs such as pull-request refs.
- Set the Forgejo default branch to match GitHub.
- Compare source and destination refs and perform a fresh-clone smoke check.
- If the pilot passes every check, continue with the remaining approved
  repositories in small batches. Stop immediately if any SHA, object,
  visibility, or default-branch check fails.

### 3. Remaining Private Repositories

- Process one repository at a time, in small batches, with verification after
  every repository.
- Start with the smaller repositories, then migrate the larger repositories
  (`3D-Printer-setting`, `BV-Printer_Worstation`, `Random-Projects`,
  `VibeVoice-with_converter`, and `Work-Macros-XLS`).
- For each repository, preserve source refs, upload LFS objects, set the
  default branch, verify hashes, and record the result before continuing.
- Stop immediately on authentication failures, rejected refs, missing LFS
  objects, non-empty destinations, or source/destination SHA mismatches.

### 4. Project Metadata

Git commits, branches, and tags do not contain issues, pull requests, releases,
wikis, permissions, webhooks, or secrets. Choose one of these before execution:

- **Git-first (recommended):** migrate Git history and LFS now, keep GitHub as
  the temporary record for project metadata, and migrate needed metadata in a
  later phase.
- **Full project migration:** validate Forgejo's GitHub migrator against the
  installed Forgejo version and use one pilot to transfer supported metadata
  before processing the remaining repositories.

### 5. Verification and Cutover

- Compare all branch and annotated/lightweight tag refs by name and SHA.
- Verify the default branch and private visibility.
- Run repository integrity checks on the temporary bare clone.
- Verify LFS object availability with a fresh destination clone when LFS is
  used.
- Confirm submodule URLs and release assets separately.
- Update matching local working-copy remotes only after the corresponding
  destination passes verification. Preserve the former GitHub `origin` as a
  `github` remote, add Forgejo as the new `origin`, fetch it, and repoint local
  branch upstreams only where matching Forgejo branches exist.
- Keep GitHub repositories unchanged during a soak period. Any later archive
  or deletion is a separate destructive operation requiring explicit approval.

## Rollback

- Before local remotes are changed, rollback is simply to stop using the
  Forgejo copy; GitHub remains authoritative and unchanged.
- If a destination is incorrect, preserve evidence, stop the batch, and ask
  before deleting or recreating the Forgejo repository.
- Never force-push or delete source/destination refs as an automatic recovery
  step.

## Optional Phase 2: Public Mirrors

After Phase 1 validation and separate user approval, mirror the 11 public
repositories to Forgejo while leaving GitHub public and authoritative unless
the user explicitly chooses another policy. Phase 2 must have its own scope,
destination inventory, and cutover decision.

## Deferred Infrastructure Follow-up

After the repository migration, review transport hardening for the
VPN/LAN-only service. Prefer either HTTPS at the existing reverse proxy or
Forgejo SSH clone/push access. This is tracked separately so it does not block
the Git migration.

## Approval Gate

The user approved Git-first migration of all 12 in-scope repositories and
local remote repointing on 2026-10-01. Migration verification and the approved
local cutovers are complete.

Any GitHub retirement remains gated on a successful access test from work over
the VPN and separate explicit approval. `EZtap-Keyboard` is excluded from that
retirement until its GitHub-dependent build has a replacement.
