---
name: review
description: >
  Two-axis diff review against a fixed point (commit, branch, tag, or merge-base):
  Standards (repo coding rules) and Spec (originating OpenSpec change artifacts).
  Runs both reviews in parallel read-only sub-agents with strict file:line evidence
  and reports them side by side. Invoke explicitly via /review.
disable-model-invocation: true
---

# Review

Two-axis review of changes since a fixed point supplied by the user (adapted from `mattpocock-skills/code-review` for OpenSpec workflows):

- **Standards**: does the code follow this repo's documented coding standards?
- **Spec**: does the code faithfully and correctly implement the originating OpenSpec change?

Run both axes as parallel read-only sub-agents with fresh contexts so they do not pollute each other, then report them side by side.

## Evidence Discipline (Both Sub-Agents)

- Every finding must cite an exact `file:line` read during this run, plus the exact rule citation (Standards) or quoted spec line (Spec).
- Never judge from a diff hunk alone when surrounding code or callers could change the verdict: read the full touched file and relevant callers first.
- Never fabricate line numbers, rule names, spec clauses, or runtime behavior. If a claim cannot be confirmed from repo files or commands, mark it `unverified` or drop it.

## Process

### 1. Pin the fixed point

Use whatever fixed point the user supplies (commit SHA, branch, tag, `main`, `HEAD~5`). If none was given, ask: "Review against what (a branch, a commit, or `main`)?" Do not proceed until you have it.

Verify the ref resolves (`git rev-parse <fixed-point>`) and confirm there are actual changes before spawning sub-agents. Capture:

- Diff including work-in-progress changes: `git diff --merge-base <fixed-point>`
- Untracked files: `git ls-files --others --exclude-standard`
- Commit list: `git log <fixed-point>..HEAD --oneline`

Fail early here if the ref is invalid or the diff and untracked list are both empty.

### 2. Identify the OpenSpec source

Locate the change artifacts in this order (check both `openspec/changes/<name>/` and `openspec/changes/archive/*-<name>/`):

1. A change name passed by the user -> read `proposal.md`, `design.md`, `tasks.md`, and `specs/`.
2. Infer from branch name or commit messages (e.g. `feat/add-line-height` -> `add-line-height`).
3. Run `openspec list --json` to list active changes and ask the user which one matches this diff.
4. If no OpenSpec change exists, ask the user where the spec is. If there is none, skip the Spec sub-agent and report "no spec available".

### 3. Identify the standards sources

Collect repo files that document coding or architectural rules:

- `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`
- `.claude/rules/`, `.ai/constraints.md`, `.ai/review-checklist.md`
- `CONTEXT.md`, `CONTEXT-MAP.md`, `docs/adr/`
- `.editorconfig`, `eslint.config.*`, `biome.json`, `prettier.config.*`, `tsconfig.json` (note tooling-enforced rules, but do not re-check what linters/formatters already enforce)
- Any `STYLE.md`, `STANDARDS.md`, or `STYLEGUIDE.md`

Fallback when the repo has little or no documented standards: check four baseline engineering heuristics as judgement calls only (duplicated logic, speculative abstraction, mixed responsibilities, misleading names). Documented repo rules always override this fallback.

### 4. Spawn both sub-agents in parallel

Launch two parallel read-only sub-agents with fresh contexts (if the host lacks sub-agents, run both passes sequentially without mixing their notes). Include the **Evidence Discipline** rules verbatim in both briefs.

**Standards sub-agent brief**:
- Pass the diff command, untracked files, commit list, standards-source paths, and fallback rule if needed.
- Instruction: "Read the standards docs, then inspect the diff, untracked files, and full surrounding context/callers where needed. Report every violation with exact `file:line` and cited rule (file + rule). Separate hard violations from judgement calls. Skip checks enforced by linters/formatters. Under 400 words."

**Spec sub-agent brief**:
- Pass the diff command, untracked files, commit list, and OpenSpec artifact paths (`proposal.md`, `design.md`, `tasks.md`, `specs/`).
- Instruction: "Read the spec artifacts, then inspect the diff, untracked files, and full surrounding context/callers where needed. Report with exact `file:line` and quoted spec line: (a) missing or partial requirements; (b) unrequested behavior (scope creep); (c) broken implementations, edge-case bugs, silent failures, or state/concurrency mismatches. Under 400 words."

### 5. Aggregate

Present the two reports under `## Standards` and `## Spec` headings verbatim or lightly cleaned. Do **not** merge or rerank findings: the two axes stay separate so a pass on one never masks a failure on the other.

End with a one-line summary: total findings per axis and the worst issue within each axis (if any). Do not pick a single winner across axes.
