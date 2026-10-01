# Current State

- Planning a GitHub-to-Forgejo migration for the 13 private repositories owned
  by `tsolo4ever`.
- GitHub CLI authentication works and the 13-repository source inventory is
  complete.
- The user is creating empty private destinations under Forgejo user
  `oatiets`.
- No repository has been cloned, pushed, archived, deleted, or otherwise
  migrated.
- The 11 public repositories are a possible later mirror phase and are not in
  the approved phase-one scope.

# Key Files

- `Implementations/GitHub_to_Forgejo_Migration_Plan_20261001.md`: phase-one
  scope, pilot, verification, rollback, and approval gates.

# Next Steps

1. Confirm all 13 Forgejo destinations are private, exact-name, and empty.
2. Choose a secure Forgejo SSH/HTTPS transport or explicitly accept the risk
   of sending credentials over the supplied LAN HTTP endpoint.
3. Choose Git-first or full project-metadata migration.
4. Approve the `gear-calculator` pilot.
5. Run and verify only the pilot, then stop for feedback.

# Important Context

- The current SD.Next worktree already contains unrelated changes and
  submodule state. Preserve them and stage only task-owned documentation.
- Forgejo API and Git probes require authentication; the current CLI has no
  non-interactive Forgejo credential.
- GitHub remains authoritative through the migration and soak period. Any
  GitHub archive or deletion is a later destructive action requiring explicit
  approval.
