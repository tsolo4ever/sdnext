# SD.Next Agent Standards Deployment Plan

## Objective

Deploy the finalized personal agent standards from
`D:/GitHub/Personal_MCP/agent-collab/templates/` into the owned SD.Next fork
without changing application code, upstream project guidance, or unrelated
submodule state.

## Current state

- `origin` is the user's `tsolo4ever/sdnext` fork; `upstream` is
  `vladmandic/sdnext`.
- The tracked root `AGENTS.md` only points to SD.Next's existing Copilot,
  instruction, skill, and wiki guidance.
- No Agent Collab hooks, guard workflow, or `.gitattributes` are tracked.
- `.gitignore` uses `.*/`, which ignores all new dot-directories. Without a
  narrow exception, `.githooks/` and future `.agents/collab/` records would be
  hidden from normal Git operations.
- Agent Collab MCP is not available in the current client, and no local
  `.agents/collab/` state currently exists to inspect.
- Four submodules (`sdnext-kanvas`, `sdnext-modernui`, `sdnq`, and `wiki`) were
  already modified before this phase. They are unrelated and must not be
  staged, reset, or changed.

## Scope

Implementation will touch exactly six tracked files:

1. `AGENTS.md`
2. `.gitignore`
3. `.gitattributes` (new)
4. `.githooks/pre-commit` (new)
5. `.githooks/post-commit` (new)
6. `.github/workflows/protect-coordination-records.yml` (new)

No SD.Next Python, JavaScript, CSS, configuration, submodule, or wiki content is
in scope.

## Design

### Repository guidance

- Merge the portable personal project workflow into the existing root
  `AGENTS.md` rather than replacing SD.Next's project-specific guidance.
- Preserve the links to `.github/copilot-instructions.md`, narrower core/UI
  instructions, repository skills, and wiki developer guidance.
- Add current planning, file-count approval, Git hygiene, validation, context,
  destructive-operation, and Agent Collab lifecycle rules.
- Keep SD.Next-specific commands and conventions authoritative where they are
  more specific than the personal defaults.

### Git visibility and line endings

- Add narrow `.gitignore` exceptions for `.githooks/` and
  `.agents/collab/`, then explicitly ignore `.agents/collab/locks/`.
- Do not broadly expose other ignored dot-directories.
- Add `.githooks/** text eol=lf` only; avoid repository-wide normalization that
  could create unrelated line-ending churn.

### Hooks and workflow

- Copy the tested pre-commit and post-commit templates from Agent Collab commit
  `51aa2af` without repo-specific alterations.
- Preserve executable Git modes on both hooks.
- Copy the tested pull-request workflow exactly. It protects `.agents/`, the
  installed hooks, and itself while leaving unrelated workflows editable.
- Configure this clone's local `core.hooksPath` as `.githooks` after the files
  are installed.

## Validation

1. Compare the installed hooks and workflow byte-for-byte with the finalized
   templates.
2. Verify hook files are LF-only and tracked with mode `100755`.
3. Parse the workflow as YAML and confirm `actions/checkout@v7` plus the exact
   protected paths.
4. Re-run the focused Agent Collab template/hook test suite.
5. Run `git diff --check` and inspect staged paths explicitly.
6. Confirm the four pre-existing submodule changes remain untouched.

`shellcheck`, `actionlint`, and `yamllint` are not installed. Report that fact;
do not substitute an unreviewed repository dependency installation.

## Approval gate

The user approved the six-file repository-specific scope before implementation.

## Implementation result

Completed on 2026-09-25 in commit `b3b75ced6`.

- Merged the personal workflow and current Agent Collab lifecycle into the root
  `AGENTS.md` while preserving SD.Next's narrower guidance entry points.
- Added narrow Git visibility rules for `.agents/collab/` and `.githooks/`;
  transient locks remain ignored.
- Installed the tested hooks with executable modes and LF enforcement.
- Installed the exact-path pull-request guard using `actions/checkout@v7`.
- Configured this clone's local `core.hooksPath` as `.githooks`.

Validation completed:

- Installed hooks and workflow matched the finalized templates byte-for-byte.
- Focused Agent Collab template/hook suite: 10 passed.
- Workflow YAML parse and `git diff --check`: passed.
- Both hooks are tracked as mode `100755` and contain LF line endings.
- The pre-commit hook ran successfully for the implementation commit.
- `shellcheck`, `actionlint`, and `yamllint` were not installed.

The four pre-existing modified submodules were not staged, reset, or changed,
and no `.agents/collab/` records were created during deployment.
