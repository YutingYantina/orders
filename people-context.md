# People and Relationship Context

## Why this comes first

Chat messages are just sentences. Take "let me look at the proposal again, you keep going":

- From a manager — possibly a hold signal; tomorrow's first task is to confirm, not to keep building
- From a peer — usually just means they have not read it yet; not a blocker
- From a customer — you need to follow up so the commitment does not dangle

Without the relationship layer, a digest can only replay messages in time order. With it, you can answer "what did I actually do today", because what counts as done depends on whom you owe it to.

## The template

One row per person. Fill it in, paste it into the conversation, or upload it as a file.

```markdown
| Display name | Team / role | Relationship | Action type | Weight | Notes |
| --- | --- | --- | --- | --- | --- |
| Priya Raman | Payments platform lead | Manager | Assigns work, approves proposals | 3 | 12/19 canary is a hard date; she will come to me directly if it slips |
| Daniel Wei | Settlement team | Report | Reports to me, raises blockers | 2 | Owns the rollback script; needs me to decide the approach |
| Yihan Wang | Risk strategy | Peer | Aligns with me as a peer | 2 | Our limit calculations differ; this tends to turn into a debate |
| Client A / Ethan Zhang | External customer | Customer | Requests replies, confirms interfaces | 3 | Careful with external commitments; he decides on API compatibility |
| Clara Lu | HRBP | Support function | Process node | 1 | Log the step only; never restate the content |
```

### Field notes

- **Display name**: exactly as shown in Teams, so messages can be mapped. Add a department when two people share a name.
- **Relationship**: manager / report / peer / cross-functional partner / customer-external / support function. Six options, do not invent new ones.
- **Action type**: what they usually do to me. This field matters more than job title — it decides whether a message is "do this" or "FYI".
- **Weight**: 1–3. 3 = their message can change my priority today; 2 = needs a response but does not interrupt; 1 = informational. Defaults are 3/2/2/2/1 by relationship.
- **Notes**: what they are pushing now and where they will chase me. One sentence — not a biography.

## Collecting it: three questions only

Do not throw a twelve-field form at the user; they will abandon it. Ask in this order and fill the rest from a candidate list:

1. "Who is your direct manager, and who reports directly to you?"
2. "Who do you work with most days, and in what capacity (same team / cross-functional / customer)?"
3. "Is there anyone whose message means 'drop everything'?"

Ask about weights only if the user volunteers that someone needs extra priority — the defaults are usually good enough.

## When the user cannot name people: generate candidates

1. Take conversations from the last 30 days, sort by message count with me, take the top 10.
2. Show: display name, which conversation ("1:1 with Priya", "Payments-Eng channel"), last interaction time.
3. Ask the user to label relationship and action type per row, with a "skip" option.
4. Skipped rows stay "unlabeled". Do not fill defaults, do not guess seniority.

Never auto-promote the most frequent speaker in a channel to "manager" — bots and on-call rotation accounts often top that list.

## How relationship shapes the output

Three rules govern ranking and classification:

1. **Priority** = relationship weight × has artifact × is blocked. Anything weight 3 and still open must land in Blocked or First thing tomorrow.
2. **Classification follows source relationship, not tone.** The manager's "let me look again" is a blocker, not a confirmation.
3. **Wording stays factual.** Write "manager requires completion before 12/19", never "the manager is anxious" or "the manager is unhappy".

For meetings, give participant counts and roles only ("1 manager, 2 customers, 3 cross-functional"), and do not characterize who said what.

## Maintenance

- New person each session → mark "unlabeled", handle neutrally.
- Someone changes team or reporting line → overwrite the row; do not keep two entries side by side.
- The table persists across the session; if the user changes their account, the latest statement wins.
- Running with an empty table is allowed, but the permissions block must declare "relationship weighting not applied".

## Privacy and red lines

- The table is **the user's own subjective view**, not organizational fact. Use it only in the user's own session; never send it out or put it in material for others.
- Never infer personality, mood, closeness, loyalty, or performance from it, and never speculate about who will oppose whom.
- For HR, legal, or compensation threads, log only the process node ("submitted" / "pending") and never restate the content.
- Never use the table for attendance tracking, performance scoring, or monitoring colleagues. Decline such uses outright.
> （注：部分内容由豆包 AI 生成）