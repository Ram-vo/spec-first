# spec-first

> Write the spec. Then write the code. Never the other way around.

A Claude skill that transforms any input — a vague idea, a User Story, a Jira ticket, a rough requirement — into a complete, structured **Spec Document** that serves as the single source of truth for implementation, testing, and maintenance.

The spec is the contract between human and AI (or team). No ambiguity survives the spec.

---

## What is Spec-First?

Spec-First is a discipline, not just a template. It enforces a four-phase gated workflow:

```
SPECIFY ──→ PLAN ──→ TASKS ──→ IMPLEMENT
   │          │        │          │
   ▼          ▼        ▼          ▼
 Human      Human    Human      Human
 reviews    reviews  reviews    reviews
```

Each phase requires explicit human approval before advancing. This prevents the most common failure mode in AI-assisted development: writing code that solves the wrong problem.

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
├── SKILL.md                        # Skill definition — workflow, phases, anti-patterns
└── references/
    ├── spec-template.md            # Full spec template with all 17 sections + tier matrix
    └── examples.md                 # Annotated examples: vague idea, User Story, Jira ticket, refactor
```

### `SKILL.md`
The core skill file. Defines the four-phase Spec-First workflow (Specify → Plan → Tasks → Implement), input-type handling, assumption surfacing, the spec tier system (Micro / Standard / Full), and a full anti-patterns reference.

### `references/spec-template.md`
A complete, production-ready spec template covering all sections: Summary, Goals, Out of Scope, User Flows, Functional Requirements, Acceptance Criteria (BDD), Non-Functional Requirements, Technical Design, Edge Cases, Dependencies, Testing Strategy, Rollout Plan, Boundaries, Assumptions, and Open Questions. Includes a tier matrix so you always know which sections to include or skip.

### `references/examples.md`
Four annotated worked examples showing how to go from raw input to finished spec:
- **Vague idea** → Micro spec (password reset)
- **User Story** → Standard spec (sales dashboard)
- **Jira ticket** → Standard spec (CSV export)
- **Technical task** → Technical spec (auth module refactor)

Also includes a "Common mistakes and fixes" section with before/after examples.

---

## Triggering the skill

Claude will activate this skill automatically when you:

- Say "write a spec for…" or "create a spec document"
- Paste a User Story, Jira ticket, or requirement and ask what to do with it
- Say "help me spec this out" or "plan this feature before coding"
- Mention Spec-Driven Development (SDD)

When in doubt, Claude writes the spec first and asks later.

---

## License

MIT — see [LICENSE](LICENSE)
