# Output Template

## Skeleton (keep this order and hierarchy)

```markdown
# Daily Digest · {YYYY-MM-DD} ({Weekday}) · {Name}

## 1. Data permissions and scope
- Identity:
- Relationship context: N labeled (manager x / peer x / report x / external x), y unlabeled
- Read scope:
- Time window:
- Not visible:
- Handling:

## 2. Current project goals
1. **{Goal}** — stage: {stage} | confidence: {high/medium/low}
   Evidence: [Channel · 10:41] "quote"

## 3. Meetings

**Held**
- {Time} {Meeting} | participants by role | conclusion: {one sentence}
  Action: {item} → {owner}, {due}

**Upcoming**
- {Time} {Meeting} | purpose: {one sentence} | prepare: {list}

## 4. Today's actions

**Completed / delivered**
- {Action}, artifact: {file / conclusion / reply} [Channel · 14:32] "quote"

**Advanced**
- ...

**Blocked**
- {Where it is stuck}, waiting on: {who / what} [Channel · 16:05] "quote"

**First thing tomorrow**
- {one item}
```

## Filled example

````markdown
# Daily Digest · 2026-12-08 (Tue) · Alex Chen

## 1. Data permissions and scope
- Identity: Alex Chen, Payments Eng
- Relationship context: 11 labeled (2 managers / 5 peers / 2 reports / 2 external), 2 unlabeled handled neutrally
- Read scope: 4 channels, 2 group chats, 3 1:1s — 214 messages; 5 calendar events today
- Time window: 2026-12-08 00:00–18:20 (CST), including 2 cross-day reply threads
- Not visible: Client A shared mailbox, finance drive; Jira not connected, so task status comes from chat
- Handling: this context only; nothing sent out, nothing written to disk

## 2. Current project goals
1. **Complete canary cutover of the Atlas settlement gateway before 12/19** — stage: canary plan under review | confidence: high | manager-sponsored
   Evidence: [Atlas-Migration · 10:41] Priya (manager): "12/19 is a hard date, canary list locked Friday"
2. **Close out limit-related evidence for the Q1 compliance audit** — stage: evidence list unconfirmed | confidence: medium
   Evidence: [Q1-Audit · 16:05] "no one has been assigned the limit evidence yet"

## 3. Meetings

**Held**
- 10:00 Atlas biweekly review | 1 manager (Priya), 4 peers, 2 reports | conclusion: canary in two waves, first wave 5% of merchants
  Action: write rollback drill script → Alex, 12/11
- 15:00 Limit strategy sync with risk | 2 peers (Yihan) | conclusion: no notes found; verbal agreement to tier by merchant level

**Upcoming**
- 12/09 09:30 Client A integration review | purpose: freeze API v3 fields | prepare: API doc v3, field change diff

## 4. Today's actions

**Completed / delivered**
- Shipped the settlement gateway retry fix, merged [Atlas-Migration · 11:26] "retry logic is fixed, PR #482 merged"
- Sent Client A the compatibility verdict [ClientA-Integration · 14:03] "v3 is backward compatible, legacy fields kept through March"
  (external commitment made — scope risk)

**Advanced**
- Aligned risk and clearing on limit definitions [Payments-Eng · 15:12] "the two calculations differ, tier by merchant level for now"
- Chased down an owner for the canary list [Atlas-Migration · 17:40] "just get me the list by Friday"

**Blocked**
- No owner for compliance evidence, audit timeline at risk, waiting on compliance (support function) [Q1-Audit · 16:05] "no one is assigned yet"
- Priya (manager) asked who owns the canary list and it is still open — confirm in person tomorrow [Atlas-Migration · 17:58] "who actually owns this list"

**First thing tomorrow**
- Answer Priya's question on the canary list first, then write the rollback drill script ahead of 12/11
````

## Common failure modes

- Writing "someone said they would do X" as "I did X". Wrong subject is the single most common distortion.
- Project goals written as company slogans that map to nothing this week.
- Meeting section that lists times but no conclusions — that is just a calendar restatement.
- Actions laid out as a 09:00 / 10:00 timeline; reads like a punch clock, not work.
- Over-padding: splitting small items to look busy buries the two things that actually moved.
- Relationship inference masquerading as fact: "the manager is unhappy", "he does not buy the plan".
- Relationship labels that never reach the output — the permissions block says 11 people, but the body is still a flat time-ordered list, meaning Step 1 was skipped.
> （注：部分内容由豆包 AI 生成）