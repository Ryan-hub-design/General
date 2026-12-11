---
name: fireflies-followup
version: "2026-12-11 v4"
description: "Turns each newly logged Fireflies recording into one short post for the person who recorded it: what happened, the top next steps (three at most, each rated P1 to P4), where the meeting should be logged, and an ask whether anything else is needed. Fires when a routine finds a new Fireflies meeting, or on 'review my last Fireflies', 'what came out of that call', 'go through today's recordings', or a pasted Fireflies link. Runs before meeting-followup for every Fireflies meeting. Checks what is already done before proposing anything. Nothing is written to HubSpot, Asana or Teams until the owner picks the steps and the place; those writes then go through update-cards. Do NOT use it to build the full Asana approval bundle (that is meeting-followup, on request) or to report on a meeting with no follow-up wanted."
owner: "<your email>"
department: Shared Platform
created: 2026-12-11
status: active
shareable: true
tags: [fireflies, meeting, next-steps, focus, approval-gate, eos, eisenhower]
mcp_servers: [fireflies, hubspot, asana, microsoft-365]
---

# Fireflies Follow-up

## Why this exists

The goal: when a Fireflies recording gets logged, summarize it, ask where the follow up should be managed, and clarify the specific next steps. Never assign dozens of next steps. Pick the most important few, then ask if more are needed.

Fireflies already lists every action item it hears, often fifteen or more per meeting, some duplicated, some given to the wrong person, and some of the most important ones missing from the list entirely. A list is not a plan. This skill does the choosing: it reads the whole meeting, keeps the few steps that matter to the person who recorded it, checks what is already done, and asks before anything lands anywhere.

"The owner" below is the person whose Fireflies account recorded the meeting. The skill works the same for every teammate; only the Rocks and the chat it posts in change.

## When it runs

- A routine finds a meeting in the owner's Fireflies that is not on the processed list (see "Routine").
- The owner asks: "review my last Fireflies", "what came out of the Acme call", "go through today's recordings", or pastes a Fireflies link.

For a Fireflies meeting this skill runs first. The full `meeting-followup` Asana bundle runs only when the owner asks for it ("build the full bundle").

## Skip quietly

Post nothing for a meeting that:

- has no summary yet (`summary_status` is not `processed`): leave it off the processed list so the next run tries again;
- is silent, or under 5 minutes;
- is already on the processed list;
- is personal by title or content (family, a health appointment, personal money).

## Steps

1. **Read the meeting.** `fireflies_get_summary` gives the overview, notes, request callouts and action items. Read all of them, not only the action items: Fireflies often leaves the owner's biggest commitment out of its action list and puts it under "Request Callouts" or the short summary ("Jordan will prepare a proposal"). Open the transcript (`fireflies_get_transcript`) only to check a figure, a name or a date.
2. **Check the names.** Fireflies mishears names. Match every person, company and project to the calendar invite, the HubSpot record or the company directory ("Jon" may be John on the invite, "Kathy" may be Cathy). Use the right spelling in the post. List a correction only when it changes who to contact.
3. **Find the candidates.** Every action given to the owner, everything someone said they would send to the owner, and every decision the meeting left for the owner to make.
4. **Check what is already done.** For each candidate and for the meeting itself, look from the meeting's start to now:
   - Outlook Sent Items and Drafts, and Teams messages from the owner, to the people in the meeting or on the subject;
   - notes on the matched HubSpot deal;
   - open Asana tasks on the subject;
   - the calendar, for a meeting already booked.
   Read the newest match, not its preview. Then:
   - done: drop it from the steps and name it under "Not proposing" as already there, with its link;
   - an unsent draft that still fits: the step becomes "send the draft", with its link;
   - an unsent draft that is now out of date (its dates have passed, or a newer message replaced it): name it under "Not proposing" as already there and offer to delete it;
   - a meeting already booked: use it as the due date.
5. **Choose at most three.** See "Choosing the steps".
6. **Rate each one** P1 to P4. See "Rating".
7. **Suggest where it lives.** See "Where it lives".
8. **Write the post.** See "The post".
9. **Mark the meeting processed.**

## Choosing the steps

A step makes the list only if all three are true:

- the owner does it, decides it, or is waiting on it;
- it is not already done or already tracked;
- it is a thing to do, not a thought ("continue the discussion with the client" is not a step when the meeting is already booked).

Then rank by, in order:

1. it moves revenue, a client commitment, or one of the owner's Rocks;
2. someone is waiting on the owner;
3. it has a date in the next seven days;
4. only the owner can do it.

Merge items that are one piece of work ("prepare answers to the client's questions" and "draft the written response to the client" are one step; a unit by unit pricing view that belongs inside a proposal is part of the proposal). Leave out attending a meeting that is already on the calendar or that someone else is booking.

Three is the ceiling, not the target. One strong step beats three padded ones. When nothing passes, say so in the first line: "Nothing from this one needs you."

Items other people own are never steps for the owner. Name them under "Not proposing" as mentioned, not set up, grouped by person.

## Rating

Rate on the owner's Eisenhower matrix, weighed against the company VTO and the owner's OPSP Rocks. 1 is the highest.

- **P1:** important and urgent. Moves a Rock or revenue, and is due within a week or someone outside the company is waiting.
- **P2:** important, not urgent. Moves a Rock or the business, with no near date.
- **P3:** urgent, less important. Someone is waiting, but it moves no Rock.
- **P4:** neither. It usually belongs under "Not proposing" instead.

After each step, one scorecard line in this exact form: `P1 | Rock: New revenue | Due: Dec 14 | Only you: yes`.

- **Rock:** the owner's Rock it moves, in a few words, or "none". Read the owner's Rocks from memory or their Asana Rocks. If they are not known, write "Rock: not set" and ask once, at the end, which Rock it belongs to.
- **Due:** the date from the meeting or the calendar, with the event in brackets when the date comes from one ("Due: Dec 14 (client meeting)"), or "none set". Never invent a date.
- **Only you:** yes when no one else can do it.

## Where it lives

Each card names one place, and the card type follows it: a Deal Update Card for HubSpot, an Asana Task Card for Asana, a draft for Teams. If the owner wants it somewhere else, they say so in their reply and the card is shown again.

| The meeting is about | Suggest |
|---|---|
| A client, prospect or partner with a HubSpot deal | A Meeting Summary note on that deal (structure in `hubspot-writer`, shown as a card from `update-cards`) |
| A project or a teammate's work tracked in Asana | A comment on the matching Asana task, or one task in that project |
| A quick hand-off to the people in the room | A Teams message to them, as a draft the owner sends |
| A people matter, pay, health, leave, shareholder or legal terms | Here only. Never HubSpot or Teams. An Asana task only on request, with no detail |

- Find the deal by company or project name from the title, the attendees' email domains and the summary keywords. Open deals first. Link it. If two fit, name both and ask.
- If the meeting is already logged there, say so with the link, and suggest a place for the steps instead (usually one Asana task or a HubSpot task on the deal).

## Keep out of the post

The post is a record and can be read over the owner's shoulder. Leave out:

- anyone's health, illness, bereavement or leave details: write "a people matter, details kept out";
- pay, compensation or offer figures tied to named people;
- shareholder, transition or deal economics: name the topic, give no figures, and put **Internal only** in the first line;
- our own fallback position or room to negotiate.

## The post

The post keeps the shape of the meeting sweep in `update-cards` , with these changes: a fuller debrief by topic, recommended HubSpot updates, three simple Asana cards at most, and plain lines that read well on a phone. One message per meeting, in this order. Leave out any part with nothing in it.

1. **The point:** one line. The meeting, how many cards, and the one that matters most.
2. **Meeting:** the Fireflies title linked to the recording, weekday, date, time, length, who was there. A voice note says "Voice note" in place of the attendees.
3. **The debrief:** the full picture, one short paragraph per topic, each opening with a bold label. Two to four sentences each, figures as spoken, and what the other side said attributed to them ("the client says").
   - One paragraph for each project or topic discussed, labeled with its name (for example **Project A:**, **Project B:**): where it stands, who holds what, and what the other side wants.
   - **Your advice:** what the owner recommended.
   - **Program:** the commercial or program terms discussed: targets, fee options, staffing, and what the client says it will invest in.
   - **Next steps:** who does what, and by when, with meeting dates and times, and any open question that blocks a step.
   - **Already in HubSpot:** what changed in HubSpot since the meeting (owner, notes, stages), checked at the record and linked.
   Leave out a paragraph with nothing in it. Anything under Keep out of the post goes to Internal only, never into the debrief.
4. **Names checked:** every name the recording may have misheard and what it was matched to.
5. **HubSpot updates:** what should change in HubSpot after this call, three at most, numbered. Read the record first (read only) and recommend only what the call supports: deal stage, next step, contacts to add, a description line. Each is one line: the record (linked), the field, then the value, with the old value struck through when the field already holds one (~~Old stage~~ New stage), and a few words on why. Nothing changes until the owner approves that number. A stage move can need other fields filled first (check your pipeline's required fields for each stage). When the deal is missing them, say so on the same line and ask for the values, because HubSpot refuses the move without them.
   **Asana tasks:** three at most, numbered after the HubSpot updates. Each is three short lines, as shown in The card below.
6. **Drafts only:** any email or Teams message the meeting calls for, as a draft, never sent.
7. **Not proposing:**
   - Already there: what is already sent or set up outside HubSpot (mail, Teams, Asana), each linked.
   - Mentioned, not set up: every other item, grouped by person, a few words each, never only a count.
   - Internal only: what was kept out of any note on purpose (see Keep out of the post), shown to the owner, never posted.
8. **Closing line:** "Reply here to change anything, or say approve (all, or the numbers you want). Anything else from this call you want added?"

### The card

The post must read well on a phone and in a browser. No code blocks, no tables and no fixed width columns anywhere in the post; they wrap badly on a phone. An Asana card is three short lines and nothing more:

**4. P1 | <project or team> | <verb, what, where>**
- **Due:** <date, and what it is before>
- **Done:** <one line on what done looks like>

The rating sits at the front of the title. Where it goes is My Tasks unless the owner named a board; say so only when it is somewhere else. An open question that matters goes in the debrief's Next steps, not on the card.

A HubSpot update is one numbered line:

**1. [Acme deal](<link>), Deal stage:** ~~Old stage~~ New stage. <why, in a few words>.

Leave out any field with nothing in it. The fixed width card layout in `update-cards` is for places that show it whole, never for this post.

Rules for the post:

- Times in the owner's time zone.
- Link every source: the recording, the deal, the Asana task, the draft, the sent message.
- No dashes. Short sentences. Plain words. EOS words where they fit: Rock, issue, L10.
- When nothing earns a card, the post is the point line, the meeting line, the debrief and Not proposing, and the point line says "Nothing from this one needs you".
- No code blocks, tables or fixed width text anywhere in the post.
- The debrief can run 150 to 350 words. Keep each paragraph short enough to read on a phone without scrolling past it.

## After the owner answers

- Their numbers and their place are the yes to show cards, not the yes to write. Build each card with `update-cards` (Deal Update Card, Asana Task Card) and show it whole. Write only after the yes on the card.
- "More", or an item named from "Not proposing": add it as the next numbered card, rated, and show it whole.
- "None" or "here only": write nothing. The post stays as the record.
- Any email or Teams message a step calls for is a draft. The owner sends it.
- Deleting an out of date draft needs its own yes.

## Routine

A cloud routine in the owner's chat runs this skill on weekdays every 30 minutes from 7 AM to 7 PM, owner's time.

- It lists the owner's meetings since the start of the previous working day (`fireflies_get_transcripts`, `mine: true`).
- It keeps the processed list in the chat's memory (`fireflies-processed.md`: one line per meeting id and date, pruned after 14 days).
- It posts one message per new meeting, oldest first, and nothing when there is nothing new.
- It writes nothing outside the chat. Every card waits for the owner.
- The morning, midday and evening rundowns link to these posts rather than summarizing the same meetings again.

## Related skills

- `update-cards`: shows and approves every HubSpot and Asana write this skill leads to. Its "meeting sweep" is the long form, used when the owner asks to sweep a meeting in full.
- `hubspot-writer`: the Meeting Summary note structure for a deal.
- `asana-task-composer`: how a picked step is written as a task.
- `meeting-followup`: the full Asana bundle, on request.
