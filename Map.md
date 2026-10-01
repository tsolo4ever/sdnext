# Current State

- The user migrated the 12 remaining private repositories owned by
  `tsolo4ever` to private Forgejo repositories under `oatiets`.
- All 12 Forgejo repositories passed Git ref and default-branch verification.
- `3D-Printer-setting` additionally passed a fresh download and SHA-256 check
  of all 16 historical Git LFS objects.
- Seven local checkouts now use Forgejo as `origin` and retain GitHub as the
  `github` fallback: `3D-Printer-setting`, `Personal_MCP`,
  `ROSE-Login-Manager`, `Random-Projects`, `Work-Macros-XLS`, and
  `sdnext-prompt-manager`, plus `EZtap-Keyboard`.
- Local-only commits were safely published to Forgejo for `Personal_MCP` (3),
  `ROSE-Login-Manager` (2), and `sdnext-prompt-manager` (13). Existing modified
  and untracked files were preserved.
- `EZtap-Keyboard` is Forgejo-primary. GitHub remains the explicit `github`
  build mirror and receives pushes only when a GitHub Actions build is wanted;
  there is no automatic dual push. Its two local-only branches and a backup of
  its divergent local `main` were published to Forgejo.
- `myRose` was intentionally deleted by the user and is excluded from scope.
- The Forgejo/Homarr host is VPN/LAN-only. The user accepted internal HTTP for
  this migration and deferred HTTPS/SSH hardening.
- No GitHub repository was archived, deleted, renamed, or made inaccessible.
- The 11 public repositories are a possible later mirror phase and are not in
  the approved phase-one scope.

# Key Files

- `Implementations/GitHub_to_Forgejo_Migration_Plan_20261001.md`: phase-one
  scope, pilot, verification, rollback, and approval gates.

# Next Steps

1. Test Forgejo clone/fetch access from work through the VPN.
2. Keep GitHub repositories during the soak period.
3. Review any GitHub retirement as a separate destructive operation after the
   VPN test; exclude `EZtap-Keyboard` until its build no longer requires GitHub.
4. Review HTTPS and remote-access hardening separately.
5. Decide later whether to mirror the 11 public repositories.

# Important Context

- The current SD.Next worktree already contains unrelated changes and
  submodule state. Preserve them and stage only task-owned documentation.
- Forgejo SSH Git access uses the `forgejo-lan` alias and a dedicated Ed25519
  key. Do not copy the private key into repository files.
- Git LFS is not installed system-wide. Migration verification used a
  checksum-verified portable Git LFS 3.8.0 binary under `tmp/`.
- HTTPS and remote-access hardening are deferred infrastructure tasks, not
  phase-one migration blockers.
- GitHub remains the fallback through the soak period. Any GitHub archive or
  deletion is a later destructive action requiring explicit approval and a
  successful work-VPN test.
- Issues, pull requests, releases, wikis, permissions, webhooks, and secrets
  are not part of this Git-first phase.
