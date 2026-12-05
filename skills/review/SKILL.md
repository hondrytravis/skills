---
name: review
description: >
  Two-axis diff review against a fixed point (commit, branch, tag, or merge-base):
  Standards (repo coding rules) and Spec (originating OpenSpec change artifacts).
  Runs both reviews in parallel read-only sub-agents and reports them side by side.
  Invoke explicitly via /review when checking a branch, PR, or work-in-progress changes.
disable-model-invocation: true
---

# Review

Two-axis review of changes since a fixed point supplied by the user (adapted from `mattpocock-skills/code-review` for OpenSpec workflows):

- **Standards**: does the code follow this repo's documented coding standards?
- **Spec**: does the code match the originating OpenSpec change artifacts?

Run both axes as parallel read-only sub-agents with fresh contexts so they do not pollute each other, then report them side by side.

## Process

### 1. Pin the fixed point

Use whatever fixed point the user supplies (commit SHA, branch, tag, `main`, `HEAD~5`). If none was given, ask: "Review against what (a branch, a commit, or `main`)?" Do not proceed until you have it.

Verify the ref resolves (`git rev-parse <fixed-point>`) and confirm there are actual changes before spawning sub-agents. Capture:

- Diff including work-in-progress changes: `git diff --merge-base <fixed-point>`
- Untracked files: `git ls-files --others --exclude-standard`
- Commit list: `git log <fixed-point>..HEAD --oneline`

Fail early here if the ref is invalid or the diff and untracked list are both empty.

### 2. Identify the OpenSpec source

Locate the change artifacts in this order:

1. A change name passed by the user -> read `openspec/changes/<name>/proposal.md`, `design.md`, `tasks.md`, and `specs/`.
2. Infer from branch name or commit messages (e.g. `feat/add-line-height` -> `openspec/changes/add-line-height/`).
3. Run `openspec list --json` to list active changes and ask the user which one matches this diff.
4. If no OpenSpec change exists, ask the user where the spec is. If there is none, skip the Spec sub-agent and note "no spec available".

### 3. Identify the standards sources

Collect repo files that document coding or architectural rules:

- `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`
- `.claude/rules/`, `.ai/constraints.md`, `.ai/review-checklist.md`
- `CONTEXT.md`, `CONTEXT-MAP.md`, `docs/adr/`
- `.editorconfig`, `eslint.config.*`, `biome.json`, `prettier.config.*`, `tsconfig.json` (note tooling-enforced rules, but do not re-check what linters/formatters already enforce)
- Any `STYLE.md`, `STANDARDS.md`, or `STYLEGUIDE.md`

### 4. Spawn both sub-agents in parallel

Launch two parallel read-only sub-agents with fresh contexts (if the host lacks sub-agents, run the two passes sequentially without mixing their notes).

**Standards sub-agent brief**:
- Pass the diff command, untracked files, commit list, and standards-source file paths.
- Instruction: "Read the standards docs, then inspect the diff and untracked files. Report per file/hunk every place the change violates a documented standard. Cite file + rule for each finding. Separate hard violations from judgement calls. Skip checks enforced by linters/formatters. Keep under 400 words."

**Spec sub-agent brief**:
- Pass the diff command, untracked files, commit list, and OpenSpec artifact paths (`proposal.md`, `design.md`, `tasks.md`, `specs/`).
- Instruction: "Read the spec artifacts, then inspect the diff and untracked files. Report: (a) spec requirements missing or partial; (b) behavior added without being asked for (scope creep); (c) requirements implemented in a way that looks wrong. Quote the spec line for each finding. Keep under 400 words."

### 5. Aggregate

Present the two reports under `## Standards` and `## Spec` headings verbatim or lightly cleaned. Do **not** merge or rerank findings: the two axes stay separate so a pass on one never masks a failure on the other.

End with a one-line summary: total findings per axis and the worst single issue (if any).
