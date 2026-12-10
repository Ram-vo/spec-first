# spec-first

> Write the spec. Then write the code. Never the other way around.

A Claude skill that transforms any input — a vague idea, a User Story, a Jira ticket, a rough requirement — into a complete, structured **Spec Document** that serves as the single source of truth for implementation, testing, and maintenance.

The spec is the contract between human and AI (or team). No ambiguity survives the spec.

---

## What is Spec-First?

Spec-First is a discipline, not just a template: clarity before code, at the smallest size that removes the ambiguity.

| Situation | Produce |
|---|---|
| Clear, self-contained task | No spec: a 3–6 line mini-plan in chat, then the user's OK |
| Real ambiguity, security or schema change | **Micro** spec, ≤ 20 lines (the default) |
| New subsystem, or a security/schema change too big for 20 lines | **Standard** spec |
| The user explicitly asks | **Full** spec |

Standard and Full specs keep a four-phase gated workflow (SPECIFY → PLAN → TASKS → IMPLEMENT), each phase approved by a human. Micro work skips PLAN and TASKS: the mini-plan in chat is the plan. Existing specs are referenced by requirement ID (`FR-SEC-04`), never re-read whole.

---

## Installation

This skill is distributed as part of the [Claude Cowork](https://claude.ai) plugin system. To install it:

### Option A — skills.sh (recommended)

```bash
# Install the skill into your Claude skills directory
curl -fsSL https://raw.githubusercontent.com/Ram-vo/spec-first/main/install.sh | bash
```

Or manually:

```bash
# Clone this repo
git clone https://github.com/Ram-vo/spec-first.git

# Copy the skill into your Claude skills folder
cp -r spec-first ~/.claude/skills/spec-first
```

### Option B — Manual install

1. Download or clone this repository
2. Copy the `spec-first/` folder into your Claude skills directory:
   - macOS/Linux: `~/.claude/skills/`
   - Windows: `%APPDATA%\Claude\skills\`
3. Restart Claude / reload skills

Once installed, Claude will automatically trigger this skill whenever you ask it to write a spec, turn a requirement into a document, or plan a feature before coding.

---

## What's inside

```
spec-first/
├── SKILL.md                        # Tier rules, Micro format, gated phases for Standard/Full
└── references/
    ├── spec-template.md            # Standard/Full template (19 sections) + tier matrix
    └── examples.md                 # Annotated examples: vague idea, User Story, Jira ticket, refactor
```

### `SKILL.md`
The core skill file. Defines when a spec is needed at all, the tier system (Micro by default, Standard / Full when warranted), the ≤ 20-line Micro format, the gated phases for Standard/Full, referencing specs by requirement ID, and the anti-patterns.

### `references/spec-template.md`
The template for Standard and Full specs: Summary, Goals, Out of Scope, User Flows, Functional Requirements, Acceptance Criteria (BDD), Non-Functional Requirements, Technical Design, Edge Cases, Dependencies, Testing Strategy, Rollout Plan, Boundaries, Assumptions, and Open Questions. Includes a tier matrix showing which sections each tier needs.

### `references/examples.md`
Four annotated worked examples showing how to go from raw input to finished spec:
- **Vague idea** → Micro spec (password reset)
- **User Story** → Micro spec (sales dashboard)
- **Jira ticket** → Micro spec (CSV export)
- **Technical task** → mini-plan or Micro spec (auth module refactor)

Also includes a "Common mistakes and fixes" section with before/after examples.

---

## Triggering the skill

Claude will activate this skill automatically when you:

- Say "write a spec for…" or "create a spec document"
- Paste a User Story, Jira ticket, or requirement and ask what to do with it
- Say "help me spec this out" or "plan this feature before coding"
- Mention Spec-Driven Development (SDD)

When in doubt, Claude picks the smaller tier and says so.

---

## License

MIT — see [LICENSE](LICENSE)
