---
name: spec-first
description: >
  Use this skill any time the user wants to write, generate, or improve a spec document for a software feature, task, User Story, idea, or requirement. This includes requests like "write a spec for...", "turn this into a spec", "create a spec document", "document this requirement", "write the specs for this US", "help me spec this out", or any input that describes a feature, user story, Jira ticket, technical requirement, or vague idea that needs to be turned into a structured specification. Also trigger when the user mentions Spec-Driven Development (SDD), asks how to write specs, pastes a requirement and asks what to do with it, or asks to plan a feature before coding. If in doubt: write the spec first, ask later.
---

# Spec-First

> Write the spec. Then write the code. Never the other way around.

Transforms any input — a vague idea, a User Story, a Jira ticket, a rough requirement — into a complete, structured **Spec Document** (`.md` file) that serves as the single source of truth for implementation, testing, and maintenance.

The spec is the contract between human and AI (or team). No ambiguity survives the spec.

---

## The Workflow

Spec-First follows four gated phases. **Do not advance to the next phase without explicit human approval.**

```
SPECIFY ──→ PLAN ──→ TASKS ──→ IMPLEMENT
   │          │        │          │
   ▼          ▼        ▼          ▼
 Human      Human    Human      Human
 reviews    reviews  reviews    reviews
```

This is not optional process theatre — it prevents the most common failure mode: writing code that solves the wrong problem.

---

## Phase 1 — SPECIFY

### Step 1.1 — Extract intent from the input

The user's input can be anything. Parse it before writing.

| Input type | How to handle |
|---|---|
| **Vague idea** ("I want a login page") | Surface assumptions immediately, ask 2–3 targeted questions |
| **User Story** (As a... I want... So that...) | Map directly to spec sections; infer acceptance criteria |
| **Jira / Linear ticket** | Extract title, description, labels, linked issues; flag missing context |
| **Rough requirement** ("Add export to PDF") | Infer scope, ask about edge cases and integration points |
| **Technical task** ("Refactor the auth module") | Focus on technical sections; skip product-facing UX sections |

### Step 1.2 — Surface assumptions before writing

Before writing any spec content, list what you're assuming and ask for confirmation:

```
ASSUMPTIONS I'M MAKING:
1. [e.g. This is a web application, not native mobile]
2. [e.g. Auth uses JWT, based on existing code]
3. [e.g. Database is PostgreSQL]
→ Correct me now or I'll proceed with these.
```

Don't silently fill ambiguity. The spec's entire purpose is to surface misunderstandings *before* code is written.

### Step 1.3 — Reframe vague requirements as measurable success criteria

When requirements are vague, translate them before proceeding:

```
REQUIREMENT: "Make the dashboard faster"

REFRAMED SUCCESS CRITERIA:
- Dashboard LCP < 2.5s on 4G
- Initial data load < 500ms
- No layout shift during load (CLS < 0.1)
→ Are these the right targets?
```

### Step 1.4 — Write the Spec Document

Use the template in `references/spec-template.md`. Choose the right tier:

| Tier | When to use |
|---|---|
| **Micro** | Bug fix, small task, single-endpoint change (< 30 min to implement) |
| **Standard** | Feature, User Story, API endpoint, UI component |
| **Full** | New system, multi-team feature, architectural change |

> **When NOT to write a spec:** Single-line fixes, typo corrections, or changes where requirements are completely unambiguous and self-contained.

### Step 1.5 — Define Boundaries

Every spec must include an explicit Boundaries section:

- **Always do:** things the implementer must do without asking (e.g. run tests before committing, validate all inputs)
- **Ask first:** things that need human approval before proceeding (e.g. schema changes, adding dependencies, changing CI config)
- **Never do:** hard constraints (e.g. commit secrets, remove failing tests, edit vendor files)

### Step 1.6 — Validate before presenting

Before showing the spec to the human, check:

- [ ] Assumptions listed and flagged for confirmation
- [ ] Every requirement has at least one BDD acceptance criterion
- [ ] Scope is explicit: what's IN and what's OUT of scope
- [ ] Success criteria are specific and measurable (no "fast", "simple", "user-friendly" without numbers)
- [ ] Non-functional requirements present (performance, security, accessibility — even if "N/A")
- [ ] Boundaries defined (Always / Ask First / Never)
- [ ] Open questions listed
- [ ] Spec tier is appropriate (not over-engineered for a Micro task)

**→ Present the spec and wait for human approval before moving to Phase 2.**

---

## Phase 2 — PLAN

With the approved spec, produce a technical implementation plan:

1. Identify major components and their dependencies
2. Determine implementation order (what must be built first)
3. Identify what can be done in parallel vs. what must be sequential
4. Note risks and mitigation strategies
5. Define verification checkpoints between phases

The plan must be human-reviewable: the human should be able to say "yes, right approach" or "no, change X."

**→ Present the plan and wait for human approval before moving to Phase 3.**

---

## Phase 3 — TASKS

Break the plan into discrete, implementable tasks:

- Each task is completable in a single focused session
- Each task has explicit acceptance criteria
- Each task includes a verification step (test command, build, manual check)
- Tasks are ordered by dependency, not perceived importance
- No task should require changing more than ~5 files

**Task format:**
```
- [ ] Task: [Description]
  - Acceptance: [What must be true when done]
  - Verify: [How to confirm — test command, build, manual check]
  - Files: [Which files will be touched]
```

**→ Present the task list and wait for human approval before moving to Phase 4.**

---

## Phase 4 — IMPLEMENT

Execute tasks one at a time. At each step:
- Reference the relevant spec section — do not load the entire spec into context
- Run the verification step after completing each task
- If a discovery changes the spec, **update the spec first**, then continue

---

## Keeping the Spec Alive

The spec is a living document, not a one-time artifact:

- **Update when decisions change** — Spec changes first, code follows
- **Update when scope changes** — Features added or cut must be reflected
- **Commit the spec** — It belongs in version control alongside the code
- **Reference the spec in PRs** — Link the spec section that each PR implements

---

## Anti-patterns

| Anti-pattern | Why it's bad | Fix |
|---|---|---|
| Spec bloat | Verbose AI-generated specs nobody reads | Keep sections concise; bullet points over prose |
| Vague requirements | "System should be fast" | Measurable threshold: "p95 < 200ms" |
| Missing out-of-scope | AI will gold-plate | Explicit Out of Scope section |
| No acceptance criteria | Untestable requirements | BDD scenarios for every functional requirement |
| Spec-implementation drift | Spec becomes stale and misleading | Update spec when implementation changes |
| Over-specifying UI | Pixel decisions don't belong in a spec | Spec behavior and state, not design |
| Skipping the spec | "This is simple, I don't need one" | Simple tasks need short specs, not no spec |
| Writing spec after coding | That's documentation, not specification | Spec value is forcing clarity *before* code |

---

## Red flags

- Starting to write code without any written requirements
- Asking "should I just start building?" before clarifying what "done" means
- Implementing features not in any spec or task list
- Making architectural decisions without documenting them
- Skipping the spec because "the requirement is obvious"

---

## Reference files

- `references/spec-template.md` — Full section-by-section spec template with instructions, examples, and tier matrix. **Always read this before writing a spec.**
- `references/examples.md` — Annotated examples: vague idea, User Story, Jira ticket, technical refactor.
