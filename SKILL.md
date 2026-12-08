---
name: teams-daily-digest-en
description: Reconstruct "what this person actually did today" from Microsoft Teams chat (channels, group chats, 1:1s), calendar events, and meeting notes, then produce a fixed four-part daily digest — data permissions and scope, current project goals, meetings, and today's actions. On the first run it collects the working relationship between the user and every relevant colleague (manager, report, peer, cross-functional partner, customer) so it can tell an assignment from a confirmation from a mere FYI. Use when the user says "summarize what I did today", "write my daily update from Teams", "prepare me for standup or my 1:1", "what did I move forward this week", or asks to generate the same digest format for every member of a team; also applies when wiring this capability into a custom GPT (My GPT) that triggers the agent.
---

# Teams Daily Digest

## Workflow at a glance

0. Confirm the request and the time window
1. Establish the people/relationship context (required on first run)
2. Publish "Data permissions and scope"
3. Pull data in layers
4. Model three things: project goals, meetings, today's actions
5. Assemble the digest
6. Self-check — degrade rather than invent

Steps 1 and 2 are not optional. Without knowing who "I" am and who each person is in my work, the output is just a transcript reworded: you cannot tell an assignment from a confirmation from a passing comment.

## Step 0: Confirm the request and the time window

- "Today" means 00:00 local time to the moment of retrieval. For cross-timezone teams, keep the window in the user's timezone and label meeting times with the meeting's timezone.
- Convert relative references ("yesterday", "this week", "last Friday") into concrete date ranges before pulling data. Never compute a date from memory.
- Pin down two things: **whose perspective** (mine / summarizing a colleague) and **the audience** (self-review / standup talking points / raw material for a weekly report). All three need different depth; standup notes are three bullets at most.
- If unstated, default to "my own account, self-review" and state that assumption in the permissions block.

## Step 1: Build the relationship context (required on first run)

The same sentence carries completely different weight coming from a manager, a report, a peer, or a customer. This step turns a list of names into roles and expectations.

### Three ways to capture it — pick what the user can supply

1. **User names them** (most accurate): ask who their manager is, who reports to them, and who they align with daily.
2. **Agent proposes candidates**: take the top 10 contacts by message volume over the last 30 days and ask the user to label each. Use this when the user cannot list names off the top of their head.
3. **Upload a completed table**: template in `references/people-context.md`.

### Four fields are enough

- Display name (matching Teams, so messages can be mapped)
- Role / team
- **Relationship**: manager / report / peer / cross-functional partner / customer-external / support function (HR, finance, legal, IT)
- **Action type**: they assign me work, report to me, align as a peer, approve my work, or I depend on their delivery

Optional but valuable: what they are pushing right now, where they are most likely to chase me, topics to avoid.

### Ask only three questions — never a ten-field form

1. "Who is your direct manager, and who reports directly to you?"
2. "Who do you work with most days, and in what capacity?"
3. "Is there anyone whose message means 'drop everything'?"

Everything else comes from the candidate list. Labeling beats blank-page writing.

### How to use it once loaded

- Reuse within the session; update incrementally when the user adds people, never rebuild from scratch.
- Anyone new and unlabeled is marked "unlabeled" and handled neutrally — read the content, do not infer seniority from a member list.
- If more than a third of contacts are unlabeled, flag "relationship context incomplete, ranking may be off" in the permissions block and still deliver.
- **Ranking and classification only.** Never infer personality, mood, closeness, or performance. The map is the user's subjective description, not fact, and it never appears in material meant for others.

## Step 2: Publish "Data permissions and scope"

This is the first block of the digest. It may only describe what was actually read this run. Six fixed lines:

- **Identity**: whose account, which team or function
- **Relationship context**: N labeled (manager x / peer x / report x / external x), y unlabeled
- **Read scope**: how many channels, group chats, 1:1s, messages, calendar events
- **Time window**: start and end, timezone, whether cross-day reply threads were included
- **Not visible**: sources missing permission or not connected, and which section of the digest that weakens
- **Handling**: used in this context only, not sent out; written to disk only if the user asks for an export

Hard rules:

1. Say "not connected" and name the weakened section. Do not paper over it with "overall".
2. Counts, durations, and meeting numbers come from actual counting. If you write "about", say it is an estimate.
3. Always disclose unlabeled relationships so the user knows how strong the ranking basis is.
4. No calendar access means meetings can only come from chat mentions — label them "chat-derived only, may be incomplete".
5. Keep the block to six lines. No paragraph-length disclaimer.

## Step 3: Pull data in layers

Degrade from best to worst available; whichever layer you use must be visible in the permissions block.

- **L1 Connector / native API**: Teams messages, calendar, meeting notes. Minimum fields: conversation name and type, sender, timestamp, body, replied-to message, attachment names, @mentions.
- **L2 Exported files**: chat exports (.docx / .txt / .html / .vtt / .eml), calendar screenshots, meeting-note documents.
- **L3 Pasted text**: fragments the user drops into the conversation.

Graph endpoint list, field mapping, conversation weighting, and permission-probe wording are in `references/teams-access.md`.

## Step 4: Model three things

### 4.1 Current project goals

Draw from these signals — do not force a generic OKR template:

- Channel description, pinned messages, stage words in channel names
- Recurring meeting titles and repeated agenda items
- Milestone vocabulary: launch, review, code freeze, delivery, deadline, canary
- Decision phrasing: "let's go with A", "conclusion next week"
- Task assignments from @mentions, **with the assigner's relationship role attached**

Format each goal as: **goal in one sentence + current stage + evidence anchor + confidence (high/medium/low)**. Five at most, ordered by impact on this week. A goal raised or chased by the manager gets a "manager-sponsored" tag and moves up. Fewer than two real signals: say so plainly.

### 4.2 Meetings

Two groups, both with times:

- **Held**: time, participants (by role count, e.g. "1 manager, 2 customers, 3 cross-functional"), conclusion, action items (owner + due date)
- **Upcoming**: time, purpose, what to prepare

Sources: calendar events plus chat mentions ("can we meet", "moved to 3", "where are the notes").

If there is a calendar entry but no notes, write "no notes found" — never infer what a meeting concluded. Reschedules, conflicts, and cancellations must be called out explicitly.

### 4.3 Today's actions

Classify by action type, not by clock order:

- **Completed / delivered**: there is an artifact — file, code, conclusion, approval, external reply
- **Advanced**: alignment, answering questions, forming a group, revising a plan, chasing progress
- **Blocked**: waiting on a reply, permission, or another team
- **First thing tomorrow**: one item, two at most

Every line needs an evidence anchor:

```
[Channel · 14:32] "quote of 20 words or less"
```

**How relationship changes classification** — this is what Step 1 is for:

| Source | Treatment |
| --- | --- |
| Manager assigned, I have not closed it | Blocked or first thing tomorrow, tagged "manager-assigned"; not counted as my progress |
| Manager replied "got it / looks good / go with this" | Treat as confirmation of the proposal; usable as evidence for a meeting conclusion |
| Report raises a blocker | Record as "waiting on my decision", not "I advanced" |
| Peer proposes a change | Record as "aligning / in progress", not my delivery |
| Customer / external | My reply goes under completed/delivered, tagged "external commitment made — scope risk" |
| Support function (HR/finance/legal) | Record the process node only (submitted / approved / pending), never the content |

Subject always outweighs relationship: **messages I sent = what I did**; messages sent to me that I have not answered = to-do; work a colleague finished in a channel is not mine.

## Step 5: Assemble

Follow the structure and section order in `references/output-template.md` exactly. Caps:

- Data permissions and scope: ≤ 6 lines
- Project goals: ≤ 5 items
- Meetings: ≤ 6 items
- Today's actions: ≤ 8 items

Tag each person's role once at first mention ("Zhou (manager)"), then use the name alone — do not stack titles throughout. The relationship discussion itself does not enter the body; it only shows up as ordering and classification.

Prefer short and true over complete and vague. For a standup version, keep only "three things done + one blocker + next meeting".

Write in the user's language. Keep names, project names, system names, and code identifiers untranslated.

## Step 6: Self-check

1. Can every claim be traced to a specific message or event? If not, move it to "unconfirmed" or delete it.
2. Did any colleague's work get attributed to me?
3. **Did a relationship inference slip in as fact** ("the manager is unhappy", "he thinks this won't work")? Delete all of it.
4. Any sensitive content without authorization (compensation, performance, legal, HR, customer PII, unreleased financials)? Generalize or remove.
5. Did the time window leak, counting yesterday's conclusion as today's?
6. Do the numbers come from actual counting?
7. Does the meeting section distinguish "notes exist" from "calendar entry only"?

## Boundaries and degradation

- **No data**: say "no visible activity in this window", name what to authorize or upload, and stop there.
- **No relationship context**: still deliver, but the permissions block must state "relationship weighting not applied; priority based on time and artifacts".
- **Only someone else's chats**: label it "X's perspective, read second-hand, needs confirmation by X" and do not write it in first person as fact.
- **Hard limits**: not for attendance tracking, performance scoring, or monitoring colleagues. Decline such requests and suggest self-assessment instead.
- **Conflicting information**: present both pieces of evidence side by side; do not adjudicate.

## Wiring into a custom GPT (My GPT)

- Division of labor: the GPT triggers, collects the relationship context, and presents results; the agent pulls data, models, and self-checks. Paste-ready instructions and a checklist are in `references/gpt-instructions.md`.
- Ship the relationship table as GPT Knowledge (upload once, reuse) — far more stable than re-typing it every session.
- On the first session, run a permission probe (which tools exist, which conversations are readable) and reuse the result as a capability card.
- If a tool is missing or authorization fails, say exactly which one and where to grant it. Never silently downgrade to summarizing from memory.
- When generating the same format for multiple people, keep section titles, anchor format, and caps identical so results are comparable.
> （注：部分内容由豆包 AI 生成）