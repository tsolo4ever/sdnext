# Current State

- The user approved Git-first migration of the 12 remaining private repositories owned
  by `tsolo4ever` and repointing matching local checkouts after verification.
- GitHub CLI authentication works and the 12-repository source inventory is
  complete.
- The user created empty private destinations under Forgejo user `oatiets`.
- `myRose` was intentionally deleted by the user and is excluded from scope.
- The Forgejo/Homarr host is VPN/LAN-only. The user accepted internal HTTP for
  this migration and deferred HTTPS/SSH hardening.
- No repository has been cloned, pushed, archived, deleted, or otherwise
  migrated.
- The 11 public repositories are a possible later mirror phase and are not in
  the approved phase-one scope.

# Key Files

- `Implementations/GitHub_to_Forgejo_Migration_Plan_20261001.md`: phase-one
  scope, pilot, verification, rollback, and approval gates.

# Next Steps

1. Confirm all 12 Forgejo destinations are private, exact-name, and empty.
2. Establish authenticated Forgejo Git access through a credential helper for
   the current internal HTTP endpoint.
3. Run and verify the `gear-calculator` pilot.
4. If the pilot passes, migrate the remaining repositories in small batches.
5. Preserve GitHub as the `github` remote and make Forgejo the new `origin` in
   matching local checkouts after each repository verifies.

# Important Context

- The current SD.Next worktree already contains unrelated changes and
  submodule state. Preserve them and stage only task-owned documentation.
- Forgejo API and Git probes require authentication; the current CLI has no
  non-interactive Forgejo credential.
- HTTPS or SSH transport hardening is a deferred infrastructure task, not a
  phase-one migration blocker.
- GitHub remains authoritative through the migration and soak period. Any
  GitHub archive or deletion is a later destructive action requiring explicit
  approval.
- Issues, pull requests, releases, wikis, permissions, webhooks, and secrets
  are not part of this Git-first phase.
