---
name: asana-task-composer
description: "MLA's Asana best-practices reference — the single source of truth for HOW to lay out Asana tasks, subtasks, sub-subtasks, headlines, descriptions, owner assignment, due dates, source attribution, and approval-card surfacing. Any skill, slash command, script, or workflow producing Asana work MUST load and follow this skill's standard. Treat it like the brand guide for Asana — read it, apply it, don't reinvent it. Covers search-before-create (one task per action, never a reworded copy), subtask order that holds, headline format (imperative verb, ≤80 chars, project | prefix, no dashes), priority scorecard line (P1 to P4), 4-block description (Context / What done looks like / Inputs / Open questions), source attribution footer, voice gate (owner voice → company comms voice), owner resolution, due-date logic, parent/subtask consolidation, and the approval card. Triggers: 'task this', 'Asana this', 'make a task for', 'create an Asana task', 'add this to my tasks', 'build the task pack', 'create the subtasks', 'add subtasks to', forwarded emails or meeting summaries with action language, completion-strategy task pack creation, meeting-followup bundle creation, /brief deliverable kickoff, or any host skill / slash command / script that needs to produce a task, subtask, or sub-subtask. Also load proactively at the start of any session where Asana work is likely."
version: "2026-12-11 v8"
status: active
owner: "<your email>"
department: Shared Platform
created: 2026-05-22
shareable: true
tags: [asana, tasks, orchestration, approval-gate]
mcp_servers: []
---

# Asana Task Composer

The single composer for every Asana task in the organization. Any host skill or chat trigger that needs to produce a task delegates to this skill instead of constructing one inline. Update this skill once → every caller picks up the new standard.

## When to invoke

**Reference standard — load whenever Asana work is being produced.** This skill is MLA's Asana best-practices guide. Any time a skill, slash command, script, or chat turn is about to produce an Asana headline, description, subtask list, or comment, load this skill first and follow the standard below. Treat it like the brand guide: read it, apply it, don't reinvent it.

### Activation triggers

- **Chat triggers:** "task this", "Asana this", "make a task for ___", "create a task for ___", "add this to my tasks", "build the task pack", "create the subtasks for ___", "add subtasks to ___", "spin up the Asana pack"
- **Pasted source:** a user pastes/forwards a meeting summary, transcript, or email containing action language
- **Host skills producing Asana work — load this skill as a reference before writing the payload:**
  - `meeting-followup` — bundle parent + every subtask
  - `notetaker-meeting-actions` — per-action task
  - `completion-strategy-template` — parent + all 5 subtasks of the pre-meeting pack
  - `email-appointment-capture` — when the email is action-language, not appointment-language
  - `/brief` — deliverable kickoff tasks
  - `the-morning-run-down` — when a rundown item produces a next step
  - `salesflowreport` — director brief tasks
  - `weekly-client-performance-report` — follow-up tasks
  - Any future skill or `/command` that writes to Asana
- **Slash commands / scripts** that touch Asana: read this skill's standard before authoring titles or descriptions.
- **Conversational debrief** where next steps emerge and need ownership

The goal is consistency. Caller skills can author their own payloads — they just need to do it against the headline format, description blocks, voice gate, and source-attribution conventions documented below.

**SKIP** when:
- The item is a calendar event — use `email-appointment-capture` for those
- The action is **purely** an outbound communication with no follow-through condition (just "send X") — route to `draft-email` or `draft-teams-message`. **Compound actions** (send + precondition, send + downstream check) DO compose here — see "Compound action handling" below.
- The user is venting or thinking out loud, not committing to action

## Inputs

- **Source artifact** — email body, meeting transcript, chat paste, brief object, or a structured action list from a host skill
- **Source metadata** — origin type, timestamp, source link (or `null` + reason), related deal/project hints if present
- **Caller context** — which host skill invoked, what surface the approval card should land on, whether the requester is the owner for gate-exemption logic

## Outputs

For non-self-assigned tasks:

```
{ status: "needs_approval", cardId: "<at-YYYY-MM-DD-nanoid6>", task: {...}, voiceGate: {...} }
```

For self-assigned tasks (gate exempt):

```
{ status: "self_assigned", task: {...}, voiceGate: {...}, executeNow: true }
```

The caller MUST inspect `status`:
- `needs_approval` → surface the card; the Asana write fires ONLY after the approve verb tap
- `self_assigned` → the caller writes to Asana immediately, no card, no delay
- `storage_failed` → surface a system message to the owner: "Draft prepared but storage failed — retry?"
- `length_exceeded` / `dedupe_match_found` → handle per branch
- `existing_task_found` → an open task already covers this action (any assignee, self included): show it and offer Reuse / Add as subtask / Create anyway; never write a copy silently (see "Before any write")

This skill never writes to Asana itself. The host caller owns the write path.

## Before any write: one task per action (LOCKED 2026-12-11)

Every caller runs these five checks before it creates, moves or re-parents a task. They apply to every task, including self-assigned ones and tasks written by scheduled runs.

**Real-world failure (2026-12-07):** a weekly rocks parent already held five dictated subtasks. A later run wrote four reworded copies of the same items into a department board, then attached them under a new parent within about one second. The originals were never found (self-assigned tasks skipped the duplicate check), the copies landed on a board that agents only read, and the four subtasks rendered in nearly reverse order. The owner had to remove the originals by hand two days later.

1. **Search first, every time.** Run the cross-source dedupe below for every task. Search scope is (a) the assignee's open tasks across the workspace, (b) the destination project if there is one, and (c) every existing subtask of the intended parent, whatever its age. Self-assigned tasks are not exempt.
2. **Reuse beats a copy.** When an open task already covers the action (strong match, or the same item under the intended parent), the default is to reuse it: update its body, move it, or attach it under the parent. Never write a reworded duplicate next to the original. Moving or re-parenting an existing task needs the same yes as creating one.
3. **Recurring tasks are looked up by exact name.** A task that recurs on a schedule (daily rundown, weekly rocks, huddle notes) has one name pattern per period. Before writing, search for that exact name for the current period. If it exists, update it through `html_notes` (see the rendering standard); never create a second one. Each recurring task has one writer: if two automations produce the same recurring task, the second one stops and reports the clash instead of writing.
4. **No blind retries.** If a create call errors or times out, search for the exact name created in the last 10 minutes before trying again. Retry only when nothing was created. Never run the same create from two runs, two threads or two machines.
5. **Forwarded email tasks are the owner's reminders.** A task whose history shows it was created by email forward is a reminder the owner set on purpose. Never merge, complete, re-parent or dedupe it automatically, even when several look alike. Mention it; leave it.

If the search itself fails, an attended caller shows `dedupe_skipped: true` on the card and asks before writing. An unattended caller (cron, routine, scheduled run) does not create the task at all; it reports the skipped write instead.

## The standard

### Headline
- Imperative verb, ≤80 chars, outcome-oriented
- Project-prefix pattern is allowed and common: `<Project> | <Imperative verb predicate>`. The ` | ` separator is the MLA convention from 2026-12-11; the imperative-verb check applies to the text AFTER the separator, not the start of the string. Older tasks that use a dash prefix are still read correctly, but new and edited tasks use ` | `.
- **Priority tag first.** Every title opens with its rating: `P2 | <Project> | <Imperative verb predicate>`, or `P2 | <Imperative verb predicate>` with no project. The tag matches the priority line in the description. Re-rating a task later changes both, and needs the same yes as any other edit to someone's task.
- **No dashes in task names or descriptions.** No em dash, en dash, or hyphen standing in for a dash. Use ` | `, a comma, a colon or a new sentence instead. Hyphenated words (follow-up, co-founder) are fine.
- Bad: "Pricing discussion follow-up"
- Good: "P2 | Send pricing memo to the client by Fri"
- Also good: "P1 | Maple Ridge BD | Draft follow-up memo for Sam review by Fri May 22"

### Priority line (first line of every description)

Every task body opens with one scorecard line, rendered as the `intro` of `renderAsanaHtml`:

```
Priority: P2 | Rock: <the VTO or OPSP rock it serves, or none> | Due: <Mon D> | Only you: <yes|no>
```

- **P1:** important and urgent, tied to a current rock or a hard deadline. Do this week.
- **P2:** important, not urgent. Schedule it.
- **P3:** urgent, not important. Delegate it.
- **P4:** neither. Drop it or park it.
- **Only you:** yes when nobody else can do it (a signature, a relationship call, an owner decision); no when it can be delegated.

Weigh importance against the owner's VTO and OPSP rocks when they are available (overlay); otherwise write `Rock: none`. If the destination project already has a Priority custom field, set it to match; never create a custom field. Voice gate check 7 confirms the line is there and matches the title tag; the line never replaces the Context block.

### Description — 4-block structure (every block optional, ordered)
1. **Context** — 1–2 sentences. Why this exists, where it came from.
2. **What done looks like** — 1 sentence or 3–5 bullets. The Definition of Done. Concrete, verifiable.
3. **Inputs / links** — bullets: source link, related deal/project, attached files, related comms draft IDs. Every document, email, meeting or record referenced anywhere in the task is a named, clickable link here; no "see the doc" without the link.
4. **Open questions** — bullets, only if any.

Bullets when ≥3 parallel items. Prose when sequential reasoning.

**Spell out every item.** Never write a count without the items ("two follow-ups", "a few open questions"): list each one by name.

### Source attribution footer (always present)

Standard form:
```
Source: <Granola meeting | Outlook email | chat | brief> · <date> · <link>
```

When the source has no permalink (chat paste, verbal debrief, phone call notes):
```
Source: <type> · <date> · (no link — <reason>)
```

Example: `Source: chat · 2026-05-16 · (no link — pasted from Slack)`

## Rendering standard (LOCKED 2026-08-24)

Every Asana task body from any MLA skill, script, or workflow ships as Asana rich text, not a plain-text wall. This was locked after the MARS Monday huddle post was found writing plain-text `notes` with all-caps fake headers, space-indentation Asana silently flattens, bare bullet characters, a naked 200-character Teams URL, and internal error strings (Graph 403s, `unavailable this run`, `__ERROR__`) leaking straight into a body 24 teammates read.

**Mechanism:** `mla-templates/skills/asana-task-composer/scripts/asana-format.js` — a dependency-free Node module — is the single deterministic renderer for Asana's `html_notes` field. Any caller (Node script, cron job, skill) requires it and calls:
- `renderAsanaHtml({ title, intro, sections: [{ heading, lead, paragraphs, lines, bullets, links }] })` → an `html_notes` string. It throws rather than returning a body that fails its own validation — the renderer never silently degrades.
- `validateAsanaHtml(html)` → `{ pass, failures[] }` for a second gate before posting.

A non-Node lane (e.g. a Python workflow) must implement this exact spec — same allowed tag set, same escaping, same validation failures — rather than hand-rolling its own markup.

**What the renderer allows.** Asana's `html_notes` accepts a single root `<body>` containing only: `<strong> <em> <u> <s> <code> <ol> <ul> <li> <a href> <blockquote> <pre> <h1> <h2> <hr/>`. No `<p>` or `<br>` exists in that set, so the renderer turns every line of content — lead-ins, paragraphs, plain lines, bullets, links — into `<li>` items inside one `<ul>` per section. `<h1>` is the task title, `<h2>` are Title Case section headings, `<hr/>` separates sections, and every link is a named `<a href="...">Named text</a>` — never a bare URL.

**Nesting rule: bullets always nest under the bold lead-in immediately above them.** A headline/sub-headline pair — `{ label: 'Working:' }` followed by a run of bullets — is never rendered as flat sibling `<li>`s. Pass it as a group instead: `section.bullets` may contain `{ label, bullets: [...] }`, which renders as `<li><strong>Label</strong><ul><li>item</li>...</ul></li>` — a nested `<ul>` inside the parent `<li>`, valid within the allowed tag set. `validateAsanaHtml` accepts nested `ul`-in-`li`. Plain string/inline bullets outside a group still render flat as before.

**Banned in any team-facing body, and validation-fails on:**
- Anything that is not well-formed XML, or uses a tag outside the allowed set, or puts attributes on anything but `<a>`
- All-caps heading text (fake headers like `HEADLINES`, `METRICS` — headings must be Title Case)
- A raw `http(s)` URL longer than ~40 characters appearing as visible text (as body content or as a link's own visible text) instead of behind a named link
- Internal diagnostics language in the body: `HTTP \d{3}` codes, `ErrorAccessDenied`, `unavailable this run`, `__ERROR__`, stack-trace-shaped text, `TypeError`/`ReferenceError`/`Exception`

**Diagnostics are not content.** `renderAsanaHtml` and the callers built against it treat error/status strings as an out-of-band `diagnostics[]` concern — collected separately, logged to stderr / the caller's existing alert path, never interpolated into a section. If a data source fails, the body gets a plain, honest, team-safe line ("Calendar signal could not be read this week"); the raw error detail goes to the diagnostics channel instead.

**Enforcement:** `mars-monday-post.js` (mla-operations/skills/mars-meeting-prep) is the reference caller — it builds structured sections and posts via `html_notes` through this module, and calls `validateAsanaHtml` a second time before every post, refusing to post (exit 1) if validation fails. Any new skill or script producing an Asana task body must do the same: build data → `renderAsanaHtml` → `validateAsanaHtml` → post `html_notes`. A caller that instead assembles its own plain-text `notes` string is out of compliance with this standard.

**Post-processors and edits to existing tasks (LOCKED 2026-09-12).** A PUT on plain `notes` replaces the stored rich body: Asana flattens every heading, bullet, bold lead-in and named link and turns URLs into raw text. This is how the 2026-09-12 Morning Rundown shipped as a plain-text wall after the portal had written a correct rich body: a droplet post-processor read `notes`, prepended a header, and wrote `notes` back. Therefore: (1) any script, cron, agent, or skill that edits an existing task reads `html_notes`, edits inside `<body>`, validates with `validateAsanaHtml`, and writes `html_notes`; never `notes`. (2) A generated task has one renderer that owns its body; a step that needs to add a line calls that renderer (a re-render endpoint or module) instead of editing the stored body. (3) Every automated chain that creates or edits a task ends with a read-back of `html_notes` checked against this standard, re-renders once on failure, then alerts in plain English. Cross-Mac rule: `~/.claude/rules/61-asana-rich-body-single-writer.md`.

## Consolidation rule

- **1–2 next steps from a source** → one task per item, no parent
- **3+ next steps from the same source** → one **parent task** ("<source title> | follow-ups") with subtasks. Parent owner is the source owner (single-threaded); each subtask owns its own assignee + due date
- **Cross-source dedupe** — see below

### Cross-source dedupe — implementable spec

Before drafting, the composer runs:

1. Query Asana via `search_tasks` for open tasks (a) assigned to the resolved assignee anywhere in the workspace and (b) in the candidate destination project, if any. When writing under a parent, also read every existing subtask of that parent with `get_task`.
2. Filter the search results to `completed = false` AND `modified_at >= now - 14 days`. Subtasks of the intended parent and recurring tasks matched by exact name are always kept, whatever their age.
3. For each candidate, normalize titles:
   - Lowercase
   - Strip the canonical stopword list: `["by", "the", "a", "an", "of", "to", "for", "on", "at", "in", "with", "and", "or", "this", "that", "send", "is", "are"]` (extend in overlay; do NOT strip verbs like "draft", "review" — they carry semantic weight)
   - Tokenize into unigrams AND bigrams (combine both sets for similarity)
4. Compute Jaccard similarity over the combined token set between the draft headline and each candidate
5. Apply graduated banding:
   - **Score ≥ 0.6** → strong match. Surface in card with required choice (Reuse existing / Append as subtask / Create anyway / Skip). Default is Reuse existing.
   - **Score 0.4 – 0.59** → soft match. Surface in card as a *warning* (visible but non-blocking); default action remains "Approve & create".
   - **Score < 0.4** → no match. Proceed silently.
6. Surface up to top 3 matches across both bands. Domain-specific synonyms (e.g. `memo ≈ matrix` after `pricing`, `email ≈ note` after `send`) live in the overlay's `dedupeSynonyms` map; the composer expands tokens against this map before computing Jaccard.

Run as one batched Asana query per composer invocation. If the search call fails or times out (>3s), flag `dedupe_skipped: true`; an attended host asks before writing and an unattended host does not write (see "Before any write").

## Owner resolution (auto-assign logic)

Resolution order — stop at first hit:
1. **Explicit mention** in the source ("X will draft…", "Y to send…") → match to team roster
2. **Deal/project owner** in CRM if the source ties to a deal/project → assign to that owner
3. **Department routing** by inferred task type — requires a routing map in `_private/overlay.md`
4. **Director by default** for ambiguous departmental work — requires a directors map in `_private/overlay.md`
5. **Unresolved** → surface the approval card with `assignee: "<unresolved>"`, Create button disabled, and a picker showing top-3 ranked suggestions by recency of similar prior tasks (run-time query, not pre-computed)

### No-overlay fallback (external/shareable installs)

If `_private/overlay.md` does not exist or contains no routing/directors map, the composer **skips steps 3 and 4** and proceeds directly to step 5. Surface the unresolved card with picker options pulled from the team roster.

**Shareable roster contract.** When no overlay is present, the composer looks for a roster at (in order):
1. `~/.claude/team-roster.json` (org-conventional public path)
2. Roster path declared in the host application's environment via a `TEAM_ROSTER_PATH` variable
3. The team list referenced in the CLAUDE.md / system prompt (parse names from a markdown list)

Roster JSON schema:
```json
{
  "members": [
    { "name": "Full Name", "email": "user@org.com", "role": "string", "department": "string" }
  ]
}
```

If no roster is reachable, the unresolved card surfaces a free-text Input.Text for the assignee instead of a picker. Do NOT silently default to the source owner — that hides the missing routing data.

## Due-date resolution

- Explicit date in source → use it
- Phrase mapping: "EOD" → today 5pm local; "EOW" → Friday; "next week" → following Monday; "ASAP" → +2 business days; "next Friday" → the Friday after the current week
- Default by task type when nothing else fires: thank-yous +1 business day, action items +5 business days, deliverables +10 business days
- **Unresolved** → ask in approval card. Never silently default to "no due date"

## Destination rules

- Self next-step → the user's My Tasks with no project. Never add a self task to a team or department board unless the owner asks for that board by name. Boards the overlay marks read-only for agents are never written.
- Tied to a tracked deal/project → matching Asana project if it exists; otherwise the assignee's My Tasks with the project name prepended in the title
- Cross-functional / unclear → assignee's My Tasks
- This skill **never creates new Asana projects**

## Compound action handling (send + follow-through)

Many real-world actions combine a send with a precondition or downstream check. Examples:
- "Send Alex the memo and confirm Sam signs off first"
- "Email the client the proposal once finance approves the pricing"
- "Ping Jordan in Teams after I get the final brief"

These compose **as a task that OWNS the precondition + a linked comms draft** in a blocked state.

### Linked-pair pattern

1. **The task** (composed here):
   - Headline names the precondition + send: "Get Sam sign-off, then send pricing memo to Alex"
   - Description's "What done looks like" includes: (a) precondition met, (b) send fired, (c) deal/project record updated
   - Inputs/links includes: `relatedCommsDraftId: <draft-id>` (composer's UUID for the comms draft, stable across the lifecycle)
   - Assignee is the precondition owner (the person who has to make the sign-off happen)

2. **The comms draft** (delegated to `draft-email` or `draft-teams-message`):
   - Created in state `blocked-pending-precondition`
   - Card does NOT surface for approval yet
   - References this task via `blockingTaskCardId: <at-YYYY-MM-DD-nanoid6>` initially (the composer cardId, since Asana GID doesn't exist yet)
   - When the task is actually written to Asana, the caller MUST update the draft's metadata: swap `blockingTaskCardId` → `blockingTaskGid: <asana_gid>` so the unblock check has a stable Asana-side identifier

3. **The unblocking flow**:
   - When the task is marked complete (or the precondition subtask, if subtasks exist), the chat layer queries linked comms drafts by `blockingTaskGid`
   - Matching drafts transition to `pending_approval` and surface the standard approval card

**ID namespace summary:**
- At compose time: composer cardId (`at-YYYY-MM-DD-nanoid6`) — used as `blockingTaskCardId` on the draft
- After Asana write: Asana GID — swapped into the draft as `blockingTaskGid`
- The caller owns the swap. If the task is never written (skipped), the draft remains blocked and the caller surfaces a cleanup card: "Linked task was skipped — what to do with the blocked draft?"

### Decision rule

- Pure send, no precondition → SKIP, route to comms composer only
- Pure follow-through, no send → standard task here
- Send + precondition → linked-pair pattern above

## Voice — load order is non-negotiable

Voice runs BEFORE structure. Both headline AND description must pass:

1. **Owner voice** — direct, action-oriented, no preamble. The headline is a sentence the owner would actually say.
2. **Company comms voice** — "Teammates/Colleagues/Associates" never "Staff/Resources/Employees". Lead with what needs to happen, not why.
3. **`asana-task-composer`** (this skill) — structure, owner resolution, due-date logic, card surface.

### Voice gate — mechanical, runnable function

```
voiceGate(headline, description) → { pass: bool, failures: string[] }
```

Checks (each runs as a hard pass/fail):

1. **Headline reads like an instruction** — first, strip a priority tag matching `/^P[1-4]\s+\|\s+/`, then any project-prefix matching `/^.+?\s+(\||[—–-])\s+/` (` | `, or a legacy em-dash, en-dash, or hyphen with surrounding spaces). The REMAINING text must start with an imperative verb: `/^(send|draft|review|update|confirm|schedule|follow up|call|email|post|publish|sign|deliver|finalize|brief|book|reach out|get|prepare|complete|set up|create|fix|investigate|approve|coordinate|loop|push|pull|sync|run|kick off)/i` — extend in overlay. NOT a noun phrase or topic.
2. **Headline length** — ≤80 chars total (project prefix included).
3. **Banned topic phrases** — headline (after prefix strip) must NOT match `/^(discuss|chat about|sync on|touch base|review pricing|catch up|talk about|follow-up on)/i` — those are topics, not instructions.
4. **DoD block present and concrete** — description "What done looks like" block exists AND must NOT match `/comprehensive|stakeholders\b|align on|next steps|coordinate with|circle back/gi` (placeholder language; `/gi` collects all hits). Must contain at least one of: specific person name (from roster), specific deliverable, specific system/destination, specific date.
5. **No corporate placeholders** — description must NOT match `/coordinate with stakeholders|align on next steps|drive forward|move the ball|circle back|loop back|leverage synergies|move the needle/gi`.
6. **Source attribution present** — description ends with `Source:` line per the standard.
7. **Priority present and consistent** — headline starts with `P1` to `P4` and the description opens with a `Priority:` line carrying the same rating.
8. **No dashes** — headline and description must NOT match `/[—–]|\s-\s/` (em dash, en dash, or a spaced hyphen used as a dash).

### Voice gate examples

**PASS:**
- Headline: `P1 | Maple Ridge BD | Draft follow-up memo for Sam review by Fri May 22`
- Priority line: `Priority: P1 | Rock: none | Due: May 22 | Only you: no`
- DoD: "Memo drafted in company Word template, one to two pages. Sam has reviewed and signed off. Final saved to the Maple Ridge SharePoint folder. HubSpot deal record updated with the memo link."

**FAIL:**
- Headline: `Pricing discussion follow-up`
  - Fails: no priority tag; not an imperative; topic, not instruction.
- Headline: `P2 | Project A | Send service proposal`
  - Fails: em dash used as the separator (use ` | `).
- DoD: "Coordinate with stakeholders to align on next steps and drive the deal forward."
  - Fails: banned phrases (coordinate with stakeholders, align on next steps), no specific person/deliverable/date.

### Voice gate failure handling

If `pass: false`, the **composer MUST flip the `voiceGateWarning` container's `isVisible` to `true` in the card JSON before storing it** AND populate the failures TextBlock with bullets (one per failure, quoting the specific banned phrase, length, or missing check). Create button stays enabled — the owner can override — but failures are listed bullet-by-bullet.

## Approval card structure

Every task surfaces as an Adaptive Card to the requester's chat. Card is the approval gate — taps fire the Asana write via the host caller. Card MUST show the full description, not a summary.

### Card skeleton

```json
{
  "type": "AdaptiveCard",
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.5",
  "body": [
    { "type": "TextBlock", "text": "New Asana task", "size": "Medium", "weight": "Bolder" },
    {
      "type": "Container",
      "id": "voiceGateWarning",
      "isVisible": false,
      "style": "warning",
      "items": [
        { "type": "TextBlock", "text": "Voice gate failed — review before approving", "weight": "Bolder", "color": "Attention", "wrap": true },
        { "type": "TextBlock", "text": "<bulleted list of failures>", "wrap": true, "size": "Small" }
      ]
    },
    {
      "type": "Container",
      "id": "dedupeMatches",
      "isVisible": false,
      "style": "emphasis",
      "items": [
        { "type": "TextBlock", "text": "Possible duplicates found:", "weight": "Bolder", "wrap": true },
        { "type": "TextBlock", "text": "<bulleted list of up to 3 matched task titles + Asana links>", "wrap": true, "size": "Small" }
      ]
    },
    { "type": "TextBlock", "text": "<headline>", "wrap": true, "weight": "Bolder", "spacing": "Small" },
    { "type": "FactSet", "facts": [
      { "title": "Assignee", "value": "<resolved name | unresolved>" },
      { "title": "Due", "value": "<resolved date>" },
      { "title": "Destination", "value": "<project | My Tasks>" }
    ]},
    { "type": "TextBlock", "text": "<full description: Context / What done looks like / Inputs / Open questions>", "wrap": true, "spacing": "Medium" },
    { "type": "TextBlock", "text": "Source: <meeting | email | chat | brief> · <date> · <link>", "wrap": true, "isSubtle": true, "size": "Small", "spacing": "Medium" }
  ],
  "actions": [
    { "type": "Action.Execute", "title": "Approve & create", "verb": "asana.createTask", "style": "positive", "data": { "cardId": "<at-YYYY-MM-DD-nanoid6>" } },
    { "type": "Action.Execute", "title": "Edit", "verb": "asana.edit", "data": { "cardId": "<same>" } },
    { "type": "Action.Execute", "title": "Reassign", "verb": "asana.reassign", "data": { "cardId": "<same>" } },
    { "type": "Action.Execute", "title": "Append to existing", "verb": "asana.appendToExisting", "data": { "cardId": "<same>" }, "isVisible": false },
    { "type": "Action.Execute", "title": "Skip", "verb": "asana.skip", "data": { "cardId": "<same>" } }
  ]
}
```

The "Append to existing" action is hidden by default; if dedupe found matches, it's shown with the picker.

### Parent + subtask pack

When 3+ next steps consolidate into a parent task:

- Parent card uses the skeleton above, with FactSet noting `Subtasks: N`
- Each subtask gets its own card with the same skeleton + a `parentCardId` field in the `task_cards` row
- Subtask cards render directly below the parent card in the chat thread
- Each subtask is independently approvable. Skipping a subtask doesn't skip the parent. Approving the parent without approving subtasks creates the parent only — subtasks can be approved later or skipped.

**Per-subtask gate exemption.** Gate exemption is evaluated **per subtask independently**:
- A self-assigned subtask under a non-self parent → skips its card, creates inline when the parent is approved
- A non-self subtask under a self-assigned parent → still requires its own approval card
- The parent's gate status is independent of subtask gate status

**Mixed-pack execution order (required).** When the pack contains a mix of self-assigned and non-self tasks, the caller MUST execute in this order:

1. **Write parent first** (whether self or via card approval). Capture the parent's Asana GID.
2. **Write all self-assigned subtasks inline** with `parent` set to the parent's Asana GID. Capture each subtask's GID.
3. **Surface non-self subtask cards** with the parent's Asana GID already populated in the `task_cards` row's `parentTaskId` field. The card data still carries only `cardId`; the router reads `parentTaskId` from the row at create-time.

If parent is gate-exempt (self-assigned, no card), **the caller posts a confirmation summary message above the non-self subtask cards** to anchor the chat thread: `Created: <parent headline> (<asana link>) — 3 subtasks pending your approval below.` This prevents orphan subtask cards.

If a non-self subtask card is approved BEFORE the parent has been written (race condition), the router defers the subtask write and queues it until the parent GID exists. The card surfaces a transient "Waiting for parent task to be created..." state.

### Subtask ordering (LOCKED, rewritten 2026-12-11)

**Subtasks MUST appear in the parent in the exact order the composer emitted them. No exceptions.** Where Asana places a new or re-attached subtask (top or bottom) is not guaranteed across its API surfaces, and parallel writes, batched writes, retries and back-to-back attaches come out reversed or shuffled. Real-world failures: a Cowork run of `completion-strategy-template` rendered its 9 STEP subtasks in random order, and on 2026-12-07 four subtasks attached within one second rendered as 4, 2, 3, 1.

Rules for every caller:

1. **Authored order is the contract.** `subtask_gids` (or the subtask list) keeps the order the composer emitted. Do not sort or reorder downstream.
2. **One write at a time.** Create or attach subtasks one call per subtask, each waiting for the previous call to return. Never put two or more subtasks in one batch create, never send them in parallel, never fire them from two runs.
3. **Parent first.** Write the parent, capture its GID, then the subtasks. Never attach a subtask to a parent that is still being written.
4. **Always read back.** After the last subtask, read the parent's subtasks (`GET /tasks/{parent_gid}/subtasks`, or `get_task` with subtasks in the Asana connector) and compare the GIDs to authored order.
5. **Repair once, then stop.** On a mismatch, run the repair for your lane below, read back again, and if it is still wrong, stop and report the drift with both orders listed. Never loop.
6. **Never use `add_subtask` to imply order.** Use a create with `parent` set, then the ordering pass.
7. **Run the ordering pass after the whole pack lands.** For card-gated packs, wait until every approved subtask is written; partial reorders mid-flight create gaps.

**Lane A: REST API (scripts, crons, the portal).** Create the subtasks one at a time, then run detach-then-reattach with `insert_after` unconditionally when there are 2 or more subtasks:

```python
# subtask_gids = subtask GIDs in AUTHORED order (index 0 renders first)
# parent_gid   = the parent task's GID
prev = None
for gid in subtask_gids:
    req("POST", f"/tasks/{gid}/setParent", {"data": {"parent": None}})        # detach
    body = {"data": {"parent": parent_gid}}
    if prev:
        body["data"]["insert_after"] = prev                                    # anchor after previous
    req("POST", f"/tasks/{gid}/setParent", body)                               # first one: no anchor
    prev = gid
```

The first subtask is reattached with no anchor and every later one is anchored after the one before it, so the pack ends in authored order wherever Asana put the first one. Do not pass an empty string or `null` as `insert_after`.

**Lane B: the Asana connector in a chat or agent session (no `insert_after`).** The connector cannot anchor a position, so order comes from write order and a read back:

1. Create the subtasks one call at a time in authored order, each with `parent` set, waiting for each call to return.
2. Read back. If the order matches, stop.
3. If not, find the direction: look where the last subtask you wrote landed. At the top means Asana is putting new subtasks first; at the bottom means last.
4. Repair one subtask at a time: detach it (`parent: null`), then attach it again (`parent: <parent gid>`), waiting for each call. Setting the same parent without detaching does nothing. Go in **reverse** authored order when new subtasks land at the top, and in authored order when they land at the bottom.
5. Read back again. Still wrong: stop and report both orders.

Reference implementation: see `meeting-followup/_private/overlay.md` for the Lane A Python helper, used by `completion-strategy-template`, `meeting-followup`, and any host skill that writes a parent + subtask pack.

### Card rules

- **Full description in the preview.** Truncating defeats the gate.
- **Five buttons: Approve & create / Edit / Reassign / Append to existing / Skip.** Positive style on Approve & create. Reassign is its own button because auto-resolution misses. Append to existing is hidden unless dedupe found matches.
- **One decision per card.** Never batch "approve all".
- **Source attribution mandatory.** Every card footer shows where the task came from.

### Card data payload — single source of truth rule

The `data` object on every action carries ONLY `cardId`. Headline, description, assignee, due date, destination, and any other field that could be edited live in the `task_cards` row, keyed by `cardId`.

**On any Create verb, the invoke router MUST re-read the full task payload from `task_cards` by `cardId` immediately before calling the Asana write.** Never trust the verb payload — it's a render-time copy. The Edit verb writes back to the `task_cards` row, then re-renders the card from the row.

**Defense-in-depth — router MUST ignore extra data fields.** If a verb's `data` object contains any field other than `cardId`, the router MUST log the anomaly and IGNORE the extra fields. The router treats `data` as `{ cardId }` regardless of what's in it.

### Card storage — fail loud

Every card MUST be stored in `task_cards` before delivery. The `cardId` follows the format: `at-YYYY-MM-DD-<nanoid6>`.

**If the `task_cards` insert fails, do NOT call `sendProactiveCard`.** The composer returns:

```json
{ "status": "storage_failed", "retryToken": "<uuid>", "task": { ... } }
```

The caller surfaces: "Task draft prepared but storage failed — retry?" No card ships without a row.

## Chat card: the Asana Task Card (now in update-cards)

Compose the task with this skill, show it in chat with the Asana Task Card in the `update-cards` skill, and wait for a yes on that card. The card shows the task name with its priority tag, the priority line at the top of the description, and what the duplicate search found (searched across the assignee's open tasks, the destination project and the parent's existing subtasks). The Adaptive Card above stays the Teams surface.
In a meeting sweep every task, including one assigned to the requester, is shown as a card first; this overrides the self-assigned exemption below for sweeps only.

## Self-assigned tasks — gate exempt, write inline

If the resolved assignee is the requester (self-to-self), the task is gate-exempt (except in a meeting sweep, see the Asana Task Card pointer above). The composer:

1. Runs the duplicate check like any other task ("Before any write"). Self tasks were exempt until 2026-12-11; that exemption produced the 2026-12-07 duplicates and is gone. If a match is found, return `existing_task_found` instead of writing.
2. Otherwise returns `{ status: "self_assigned", task: {...}, voiceGate: {...}, executeNow: true }`
3. Does NOT store a card in `task_cards`
4. Does NOT call `sendProactiveCard`

The host caller MUST inspect `status === "self_assigned"` and execute the Asana write inline, read the task back, then confirm to the requester in chat with the task's link ("Added: <headline>, due <date>").

The "host caller does the write" rule still holds — the caller is just the chat surface, not a card-tap handler.

## Process for the calling skill

1. Pass the source artifact and metadata to this composer
2. Receive `{ status, task | tasks, cardId?, voiceGate, dedupeMatches? }`
3. Branch on `status`:
   - `needs_approval` → render the approval card pack to the user's surface
   - `self_assigned` → call the Asana write tool immediately with the approved payload
   - `storage_failed` → surface the retry message
   - `length_exceeded` → surface guidance
   - `existing_task_found` → show the existing task with its link and offer Reuse / Add as subtask / Create anyway
4. On approve verb → invoke router re-reads payload from `task_cards` by `cardId`, calls the Asana write tool
5. On reassign/edit → loop back through composer with overrides, update the `task_cards` row
6. On skip → drop, no Asana write, mark card row `skipped`

## Best-practice anchors (the rules behind the rules)

- **One task, one owner** (Atlassian, Asana): never co-assign. Co-owned work has no owner.
- **Single-threaded owner** (Amazon): parent tasks have one accountable name even when subtasks distribute the work.
- **DoD in every description** (Basecamp): "what done looks like" is a required block.
- **Title as a sentence describing outcome** (Linear): imperative verb, not topic.
- **Physical / visible next actions** (GTD): "Follow up with X" fails; "Send X the memo" passes.

## Implementation prerequisites (for external/shareable installs)

This skill assumes the following runtime contract. External installers must provide equivalents:

- An Asana API wrapper supporting `create_task`, `search_tasks`, `add_subtask`, and `update_task`
- A `task_cards`-equivalent table keyed by `cardId` storing the full task payload, parent linkage, voice gate status, dedupe matches, source attribution
- An invoke router that handles `Action.Execute` verbs, re-reads payload by `cardId`, and never trusts verb payload
- A proactive-message channel (Teams Bot Framework, Slack, or equivalent) to deliver the card
- A recipient resolver (team roster + optional CRM-owner lookup)

## Private overlay

Internal company-specific data — exact team roster, department→owner routing map, directors map, Asana workspace ID, project ID lookup logic, Asana wrapper function name — lives in `_private/overlay.md`. That file is gitignored. The SKILL.md above is the shareable surface.

## What this skill is NOT

- Not a calendar-event composer — use `email-appointment-capture`
- Not an outbound comms composer — use `draft-email` or `draft-teams-message` (but see Compound action handling for hybrid cases)
- Not an Asana writer — host skills do the write after approval (or inline for self-assigned)
- Not an Asana project creator

## Worked example

The annual review parent task is the production gold standard for parent task composition in the MLA system. When building a new parent task for a company rhythm (performance reviews, planning cycles, report digests, team huddles), study and model your task on the pattern documented in `reference/example-annual-review-parent-task.md`. That reference shows the task name, the full rich body with placeholders, how each section maps to the composer rules, the subtask sequencing and due dates, the agent identity line rule, and the verification-after-create read-back that ensures Asana stored the rich content intact.

## What happens next

What a person does after this skill's output, by habit. Automated steps run inside the skill. "On a yes" steps are offered at the close and done on a yes. "By hand" steps are the candidates for the next automation.

| Step | Status |
|---|---|
| Task headline, four-part description and owner composed from the source | Automated |
| Task created in Asana, then read back and shown as a record card | On a yes |
| Task assigned to a person other than the requester | On a yes |
| Follow-up on a task once created | By hand |

## Related skills

- `update-cards` — shows every task as an Asana Task Card in chat and in meeting sweeps, and waits for the yes; this skill composes
- `meeting-followup` — calls this skill for every action item it surfaces (parent + all subtasks in the bundle)
- `completion-strategy-template` — calls this skill for the pre-meeting parent + 5 subtasks; `create_task_pack.py` is a thin writer that rejects non-composer-rendered payloads
- `notetaker-meeting-actions` — calls this skill when the owner taps "create task" on a meeting card
- `email-appointment-capture` — calls this skill when an email is action-language rather than appointment-language
- `draft-email` / `draft-teams-message` — linked-pair partners for compound actions (send + precondition)
- company comms voice skill — voice layer (loads BEFORE this skill), if you have one
- owner voice skill — personality layer (loads BEFORE this skill), if you have one
- `/brief` — calls this skill for deliverable kickoff tasks
