# Spec Examples

Annotated examples showing how to handle common input types. Default to the smallest tier that removes the ambiguity: no spec (mini-plan in chat) → Micro → Standard. Full only when the user asks.

---

## Example 1: Vague Idea → Micro Spec

**Input from user:**
> "I want users to be able to reset their password"

**What to do:**
This is a well-understood feature — don't ask unnecessary questions. Write the spec immediately and flag assumptions. Use **Micro** tier (it's a standard, bounded feature).

**Key decisions to make and flag as assumptions:**
- Standard email-based reset flow (not SMS)
- Token expires after 1 hour
- One-time use token
- Redirect to login after reset

**What to skip:** Architecture, Rollout Plan, Data Model (unless stack is unknown).

---

## Example 2: User Story → Micro Spec

**Input from user:**
> "As a store manager, I want to see a daily sales summary so that I can track performance without running manual reports."

**Mapping:**
- **Who:** Store manager
- **What:** Daily sales summary view
- **Why:** Avoid manual reporting
- **Missing:** Time zone, data freshness, metrics to show, delivery method (page? email?)

**Clarify before writing:** Ask only what blocks the spec:
> "Should this be a page they visit, or an automated daily email? And what metrics matter most — total revenue, order count, both?"

Once answered, write a **Micro** spec covering the dashboard/report view. Go to **Standard** only if it turns into a new subsystem (e.g. a reporting pipeline with its own storage and scheduler).

---

## Example 3: Jira Ticket → Micro Spec

**Input from user (pasted Jira ticket):**
```
PROJ-412: Add CSV export to the orders table
Reporter: Sarah (Product)
Priority: High
Description: Sales team needs to export orders data to Excel for weekly reporting.
             Currently copy-pasting from the UI.
Labels: orders, export, sales-team
```

**What to extract:**
- Feature: CSV export from orders table
- User: Sales team (internal)
- Pain point: Manual copy-paste
- Implicit requirement: Must be Excel-compatible (`.csv` that opens cleanly in Excel)
- Linked context: orders table (look up existing schema)

**What to assume:**
- Export = all currently visible/filtered orders (respects existing filters)
- No server-side storage (direct download)
- CSV format (not XLS/XLSX)

**Flag as open question:** Should the export respect the current filter state, or always export all orders?

Write a **Micro** spec. The open question is the real ambiguity; without it, a mini-plan in chat would be enough.

---

## Example 4: Technical Task → Technical Spec

**Input from user:**
> "Refactor the auth module — it's a mess. We have duplicated JWT logic in 3 places."

**This is a technical task, not a product feature.** Skip user-facing sections (User Roles, User Flows). Focus on:
- What's wrong now (current state)
- What the target state looks like
- Acceptance criteria framed as technical outcomes
- Risk of regression

**Example acceptance criteria for a refactor:**
```
Scenario: JWT validation consolidated
- Given the refactored auth module is deployed
- When any protected endpoint is called
- Then JWT validation is handled exclusively by the shared AuthService
- And no JWT logic exists outside of AuthService

Scenario: No regression in existing behavior
- Given the refactored module is in place
- When all existing auth-related tests run
- Then all tests pass with no modifications required
```

If the target state is clear, a mini-plan in chat is enough. Otherwise write a **Micro** spec. Use **Standard** only if the refactor reshapes a whole subsystem or changes security behavior beyond what 20 lines can cover.

---

## Common mistakes and fixes

### ❌ Vague acceptance criterion
```
The system should respond quickly.
```
### ✅ Fixed
```
Scenario: Response time
- Given a user submits the search form
- When the server processes the query
- Then results are returned in < 500ms for 95% of requests
```

---

### ❌ Missing out of scope
A spec for "user notifications" that doesn't say whether push notifications are included leads to the AI implementing push notifications nobody asked for.

### ✅ Fixed
```
## Out of Scope
- Push notifications (mobile) — handled in PROJ-500
- Email digests — future iteration
- Admin notification preferences — separate feature
```

---

### ❌ Assumption disguised as fact
```
The PDF will be stored in S3 after generation.
```
### ✅ Fixed
Move to Assumptions section:
```
## Assumptions
- PDF is streamed directly to the browser (not stored server-side). 
  Flagged for confirmation — S3 storage may be required for audit trail.
```
