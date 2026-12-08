# Teams Data Access Reference

## Contents

1. Three source layers
2. Graph retrieval checklist
3. Field mapping for exports
4. Conversation weighting
5. Permission probe and wording
6. Parsing details and traps

## 1. Three source layers

| Layer | Form | Coverage | Notes |
| --- | --- | --- | --- |
| L1 | Graph / mounted Teams tools | Best; can bound the window precisely | Needs scopes and often admin consent |
| L2 | Chat export (.docx/.txt/.html), calendar screenshot, transcript .vtt | Medium; often missing timestamps or covers one conversation | Confirm whether export includes time and sender |
| L3 | User-pasted text | Low; depends on what they selected | Must be labeled "fragment" in the permissions block |

## 2. Graph retrieval checklist

Retrieve in this order; record any failure under "not visible".

- **Identity**: `GET /me` → displayName, userPrincipalName, department, mailbox timezone
- **Teams and channels**: `GET /me/joinedTeams` → `GET /teams/{id}/channels`
- **Channel messages**: `GET /teams/{teamId}/channels/{channelId}/messages?$top=50&$expand=replies`
  Filter with `$filter=lastModifiedDateTime gt {start}`, then re-filter client-side on `createdDateTime`
- **Group chats and 1:1s**: `GET /me/chats` → `GET /chats/{id}/messages?$top=50`
  Use `chatType` to separate `oneOnOne` from `group`
- **Calendar**: `GET /me/calendarView?startDateTime={start}&endDateTime={end}` — subject, start/end, attendees, organizer, location, isCancelled, onlineMeeting
- **Transcripts**: `GET /me/onlineMeetings?...` → `GET /me/onlineMeetings/{id}/transcripts` (.vtt)
- **Related files**: `GET /me/drive/recent`, channel Files tabs — used to confirm whether a claimed deliverable exists

Typical scopes (request per org policy): `Chat.Read`, `ChannelMessage.Read.All` (usually needs admin consent), `Calendars.Read`, `OnlineMeetingTranscript.Read.All`, `Files.Read.All`.

## 3. Field mapping for exports

- **.docx / .html chat export**: usually "sender · time — body" in sequence. Multi-line messages get split into adjacent paragraphs; merge consecutive blocks with the same sender and timestamp.
- **.vtt transcript**: `00:12:34.000 --> 00:12:39.000` plus `<v Speaker Name>`. Use it to strengthen meeting conclusions and action items only — never as evidence of "I did X".
- **Calendar screenshot**: titles and times are readable; when attendees are not visible, do not guess the participant set.

## 4. Conversation weighting

Sources differ in how much they can tell you about "what I did today":

- **1:1**: the most specific personal action items and blockers; highest weight
- **Group chat (3–10 people)**: coordination and alignment; high weight
- **Project channel**: decisions, announcements, milestones — high weight for project goals, medium for personal actions
- **All-hands / broadcast channels**: low; use only to confirm announcement-level facts
- **@mentions**: an explicit assignment — the strongest to-do signal, even if never answered; always lands in Blocked or To-do
- **Reactions (✅ / 👍)**: evidence of acknowledgment only, never of completion

## 5. Permission probe and wording

Probe once per session and keep the result as a capability card:

1. Can `GET /me` be read? If identity is unavailable, stop — do not let the user self-report a name and then pretend data was retrieved.
2. Are channels or chats readable at all?
3. Is the calendar readable (decides whether the meeting section can be complete)?
4. Are transcripts readable (decides whether meeting conclusions can be written)?

State exactly what is missing, never "permissions insufficient":

- No calendar → "Meetings come only from chat mentions; meetings never mentioned in chat may be missing."
- No channels → "Only 1:1s and group chats visible; project goals drop to medium confidence."
- No transcripts → "Meetings list schedule and chat-mentioned outcomes only; conclusions are not inferred."

## 6. Parsing details and traps

- **Day boundary**: messages within two hours of the user's local midnight easily land on the wrong day; state whether attribution uses creation or last-modified time.
- **Timezones**: Graph returns UTC. Convert to the user's timezone before display and state the timezone in the permissions block.
- **Duplicate messages**: edited messages reappear in channels; deduplicate by message id.
- **System messages**: member added, channel renamed — not work content, filter them out.
- **Bot / pipeline notifications**: successful builds and ticket transitions are corroboration for "advanced", never evidence of the user's own action.
- **Long threads**: read three messages before and after anything involving the user; do not paste an entire argument into the digest.
- **Attachments**: capture file name and share time only. Do not read contents unless the user explicitly asks and authorization exists.
> （注：部分内容由豆包 AI 生成）