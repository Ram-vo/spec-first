---
name: spec-first
description: >
  Use this skill any time the user wants to write, generate, or improve a spec document for a software feature, task, User Story, idea, or requirement. This includes requests like "write a spec for...", "turn this into a spec", "create a spec document", "document this requirement", "write the specs for this US", "help me spec this out", or any input that describes a feature, user story, Jira ticket, technical requirement, or vague idea that needs to be turned into a structured specification. Also trigger when the user mentions Spec-Driven Development (SDD), asks how to write specs, or asks whether a task needs a spec. Defaults to a Micro spec of 20 lines or fewer; Standard and Full only when the rules inside call for them.
---

# Spec-First

> Clarity before code, at the smallest size that removes the ambiguity.

A spec exists to surface misunderstandings before code is written. Every extra line costs review time and tokens, so write the shortest spec that does the job. Often that means no spec at all, just a mini-plan in chat.

---

## 1. Pick the tier

| Situation | Produce |
|---|---|
| Clear, self-contained task (most work) | **No spec.** A 3–6 line mini-plan in chat, then the user's OK. |
| Real ambiguity, a security-sensitive change, or a schema change | **Micro** spec, ≤ 20 lines. **This is the default.** |
| A new subsystem, or a security/schema change too big for 20 lines | **Standard** spec. |
| The user explicitly asks for it | **Full** spec. Never escalate to Full on your own. |

When unsure between two tiers, pick the smaller one and say so in one line. The user can ask for more.

## 2. Before writing

- Parse the input (idea, User Story, ticket, requirement, technical task). `references/examples.md` shows each.
- State your assumptions in a few lines. Ask only the questions that block the spec (2–3 at most). Don't silently fill ambiguity.
- Turn vague words into measurable criteria: "fast" → "p95 < 200 ms".

## 3. Micro spec (default)

Save to `docs/specs/<slug>.md`. ≤ 20 lines, bullets not prose:

```markdown
# Spec: <title> — Micro · YYYY-MM-DD · Draft
**Why:** one line.
**In scope:** … · **Out of scope:** …
**Requirements:**
- FR-01 The system SHALL …
- FR-02 …
**Acceptance:**
- FR-01: Given … when … then …
- FR-02: Given … when … then …  (plus the main error path)
**Edge cases:** …
**Assumptions / open questions:** … (or "none")
**Ask first / never:** only what differs from the project's CLAUDE.md
```

Present it and get the user's OK. Then implement with the per-task loop (dev-harness). **Micro work has no separate PLAN or TASKS phase**: the mini-plan in chat is the plan.

## 4. Standard and Full

Use `references/spec-template.md`, which has the section matrix for each tier. These tiers keep the gated phases, and each one waits for the user's approval:

```
SPECIFY ──→ PLAN ──→ TASKS ──→ IMPLEMENT
```

- **PLAN:** components, build order, risks, verification checkpoints. Reviewable at a glance.
- **TASKS:** each task fits one session, touches ≤ ~5 files, and lists Acceptance / Verify / Files.
- Before presenting, check: assumptions flagged · every FR has an acceptance criterion · explicit out of scope · measurable criteria · NFRs (or "N/A") · boundaries · open questions.

## 5. Working with existing specs

- Every requirement gets a stable ID (`FR-01`, `FR-SEC-04`, `NFR-02`). Never renumber.
- **Reference specs by requirement ID; don't re-read them.** Cite IDs in mini-plans, commits, and PRs. When you need the text, search for the ID (`grep -n "FR-SEC-04" docs/specs/*.md`) and read only that section. Never load or paste a whole spec into context.
- When implementation shows the spec is wrong, fix that requirement first (`docs(spec): …`), then the code.

---

## Anti-patterns

- **Spec bloat:** a Standard/Full spec where a Micro spec or a mini-plan would do.
- **Re-reading whole specs** instead of citing IDs.
- **Vague requirements** with no measurable threshold.
- **No out-of-scope line**, which invites gold-plating.
- **Requirements without acceptance criteria.**
- **Spec written after the code:** that's documentation, not specification.
- **Building what no spec or mini-plan asked for.**

## Reference files

- `references/spec-template.md` — Standard/Full template and tier matrix. Read it only for those tiers.
- `references/examples.md` — how to handle each input type.
