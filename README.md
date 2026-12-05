# Facet Skills

SDD-oriented agent skills covering the full spec-to-code lifecycle: blind-spot decision-making, design stress-testing, staged learning, testing discipline, and two-axis OpenSpec branch review.

## Skills

| Skill | Description |
|---|---|
| **[decide](./skills/decide/SKILL.md)** | Blind-spot decision protocol (缩 · 验 · 退). Invoked explicitly via `/decide`. Helps non-experts triage reversibility, check key claims against primary sources where tools allow (downgrading unverified red-light picks to tentative), and get a compact Decision Card with rollback paths. |
| **[facet](./skills/facet/SKILL.md)** | Design stress-test engine. Grills your draft against edge cases, code constraints, and failure paths. Outputs a Facet Brief. |
| **[fable-fuse](./skills/fable-fuse/SKILL.md)** | Meta-learning protocol (invoked via `/fable-fuse`). Uses fable-based simplification, turn-bounded regress, Feynman checks, and follow-up debt lists to turn unfamiliar concepts into usable working models. |
| **[test-discipline](./skills/test-discipline/SKILL.md)** | Testing discipline: decide what is worth testing (behavior/contracts, not shape), how to keep tests fast and cheap, when to run them, and what to delete. |
| **[review](./skills/review/SKILL.md)** | Two-axis OpenSpec diff review (invoked via `/review`). Runs parallel read-only Standards and Spec audits against a fixed point and reports both side by side. |

---

## Facet

**The last gate before the spec gets written.** Facet stress-tests your draft design — one sharp question at a time — then hands you a Facet Brief (or Quick Note) that feeds directly into openspec or speckit. No chat-scrolling. No "let me summarize."

## Install

```bash
# All skills from this repo
npx skills@latest add hondrytravis/skills

# Just Decide
npx skills add https://github.com/hondrytravis/skills --skill decide

# Just Facet
npx skills add https://github.com/hondrytravis/skills --skill facet

# Just Fable-Fuse
npx skills add https://github.com/hondrytravis/skills --skill fable-fuse

# Just Test-Discipline
npx skills add https://github.com/hondrytravis/skills --skill test-discipline

# Just Review
npx skills add https://github.com/hondrytravis/skills --skill review
```

## Decide

Decide is a read-only, zero-interrogation decision protocol for unfamiliar domains (invoked via slash command `/decide` only). When you are not a domain expert and face a single questionable AI proposal, multiple options, or an unclear direction, it checks impact scope before triaging reversibility (green vs. red light), verifies key claims against primary sources when tools are available (explicitly marking gaps unverified and downgrading red-light recommendations to tentative), skips generic pros/cons in favor of failure and flip conditions, and hands you a compact Decision Card with an explicit rollback path.

## Fable-Fuse

Fable-Fuse is a meta-learning protocol for staged understanding (invoked via `/fable-fuse`). It helps you get one usable slice of knowledge through concrete stories and failure boundaries, validate it with a four-layer Feynman check, and track skipped details in a structured follow-up list.

## Test-Discipline

Test-Discipline separates valuable behavioral and contract assertions from fragile shape assertions (layout, styling, call counts, snapshots). It defines when to run tests (never per single edit, affected tests per stage, full suite + build + lint before push), how to handle flaky or slow tests, and when to delete obsolete or bug-specific tests.

## Review

Review audits changes since a fixed point (commit, branch, tag, or merge-base, including work-in-progress and untracked files) along two separate axes in parallel: repo **Standards** and originating **OpenSpec** artifacts (`proposal.md`, `design.md`, `tasks.md`, `specs/`). Adapted from `mattpocock-skills/code-review` for OpenSpec workflows.

## What makes it different

Most design-review skills stop at "shared understanding." Facet goes further with **structured artifacts** — the Facet Brief and Facet Quick Note — that map onto spec tooling without a translation step.

| Capability | grill-me | grill-with-docs | brainstorming | **Facet** |
|---|---|---|---|---|
| Grill an existing draft | ✅ | ✅ | ❌ | ✅ |
| Structured SDD output | ❌ | ❌ | ❌ | ✅ Brief + Quick Note |
| Silent-failure probing | ❌ | ❌ | ❌ | ✅ |
| Verify claims against code | partial | partial | ❌ | ✅ |
| Early exit, resume later | ❌ | ❌ | ❌ | ✅ Quick Note |
| Update project docs | ❌ | ✅ | ❌ | ❌ |
| Generate design from nothing | ❌ | ❌ | ✅ | ❌ |

> Facet is not a design generator. You bring the draft — even three sentences. Facet takes it from 0.7 to 0.95 before the spec crystallizes.

## How it works with openspec

```
rough draft  →  facet  →  Facet Brief / Quick Note  →  openspec  →  code
```

### Walkthrough

You walk in with a draft:

> *"Notification system. Users get notified on @mentions. Email + in-app. Done."*

Facet grills it, one question at a time:

> *"If the email provider is down for 30 seconds, does the in-app notification still fire — or does one failure block the other?"*

> *"Three comment types exist in the codebase: inline reviews, issue comments, PR threads. Which ones trigger a notification?"*

> *"Write succeeds but the notification queue write fails silently — does the comment still appear? Who discovers the gap? How soon?"*

After 8–12 rounds, Facet hands you a Brief. Drop it into openspec:

```
openspec/
├── changes/
│   └── notification-system/
│       ├── proposal.md    ← Facet "Conclusion" + "Evidence"
│       ├── design.md      ← Facet "Weak points" + "Rejected approaches" + "Risks"
│       └── tasks.md       ← Facet "Next steps"
```

No synthesis. No re-typing. Brief → spec artifacts in one pass.

## Structure

```
skills/<name>/SKILL.md          ← English skill (shipped)
reference/<name>/SKILL.zh.md    ← Chinese original (reference only)
reference/<name>/RFC_zh.md      ← Chinese RFC (design doc, where applicable)
```

Every skill needs a reference in this README and an entry in `.claude-plugin/plugin.json`.



