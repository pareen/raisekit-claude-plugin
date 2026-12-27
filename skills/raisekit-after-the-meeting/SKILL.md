---
name: raisekit-after-the-meeting
description: Wraps up an investor meeting in RaiseKit right after it ends. Logs the meeting and what was agreed, moves the deal to the right stage, sets the next action, drafts a short thank-you and recap for the founder to approve, and asks the investor whether they want to follow the raise through short updates (weekly in a hot raise, monthly in a calm one). Nothing is sent. Use when the founder says "I just met", "the call went well", "log my meeting with", "recap for", "after the meeting" or "they passed".
license: ISC
metadata:
  triggers: "just met an investor; log my meeting; call recap; after the meeting; they passed"
  contract: "reads: pipeline, dossier, raise mode, calendar if connected; writes: meeting log, stage, next action, drafts for approval, follow decisions; sends: never"
---

# RaiseKit after the meeting

Close the loop while the meeting is fresh: log it, move the deal, draft the recap, and ask the investor whether they want to follow the raise.

## Requirements

- RaiseKit connector (https://raisekit.co/mcp). If a RaiseKit tool reports a sign-in or plan problem, call `auth_whoami` and tell the founder exactly what it says.
- Optional: Google Calendar (to find the meeting) and Gmail (to save the recap as a Gmail draft).

## Steps

1. **Find the meeting and the deal.** Use the investor the founder named. Otherwise, if Google Calendar is connected, take the most recent meeting that ended today and match its attendees against `pipeline_overview`. Confirm: "Is this the meeting: <event> with <investor>?" If the investor is not in the pipeline, find them with `search` and offer `pipeline_add_investor`.
2. **Get the founder's read.** If they have not said, ask three short questions: How did it go? What did they ask for? What next step did they name? Do not fill in answers yourself.
3. **Log the meeting.** Call `pipeline_log_interaction` with `channel: "meeting"`, `direction: "out"`, a factual `summary` of the founder's answers, and `calendar_event_id` when known (re-logging the same event is safe).
4. **Move the deal.** Call `pipeline_get_dossier` for the legal next stages, propose one (for example first call done, or partner meeting scheduled) and ask before changing it. On yes, call `pipeline_update_opportunity` with the stage, a `next_action` that matches what they asked for, and `due_at`. If they passed, use `passed_reason` instead and keep going: people who pass often still like to follow.
5. **Pick the update cadence.** Read `raise_mode` from `auth_whoami`: hot means weekly updates, calm means monthly. If it is not set, ask the founder which they want.
6. **Draft the recap, with the follow ask.** 4 to 6 sentences, plain text:
   - Thanks, and one specific thing from the conversation.
   - What the founder promised to send, with a date.
   - The follow ask, as the last line: "Would you like me to add you to my short <weekly|monthly> update on the raise? Just reply yes, and you can stop anytime."
   Save it with `conversation_draft_message` (`target_person_ids`, `subject`, `body`, `opportunity_id`), or as a Gmail draft in the meeting thread if Gmail is connected. Never send it.
7. **Record the ask, then the answer.** Once the founder has sent the recap, call `pipeline_record_follow_decision` with `decision: "asked"`. When the investor answers, call it again with `decision: "yes"` or `decision: "no"` and `evidence` quoting what they said (never infer a yes). A yes makes them a believer; the founder writes and sends their updates.

## Output format

```
## After the meeting: <Investor>, <Firm>
Logged: <date>, meeting · Stage: <old> -> <new or unchanged>
Next action: <action>, due <date>

**Recap draft** (saved as <RaiseKit draft | Gmail draft>, not sent)
<draft body>

Follow ask included: <weekly | monthly> updates
```

## Guardrails

- Never send email or approve a draft on the founder's behalf.
- Only log what the founder told you. Never invent the investor's feedback, interest or next step.
- Never add anyone to updates who has not said yes, and drop anyone who asks to stop.
- Ask before any stage change.
