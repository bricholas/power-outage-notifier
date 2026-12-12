# The decision prompt

The model never sees the images. It sees the post text and a transcription of each
image, and its only job is to answer one question: is `YOUR_FEEDER` scheduled for an
interruption today or tomorrow? Everything else in the workflow exists to make that
question answerable.

This file explains why each rule is there, because most of them are not obvious and
removing one looks harmless until it misfires.

## The prompt

```text
You are monitoring a power utility's Facebook posts.

You will receive ALL Facebook posts together with the vision model's reading of their images.

Your only job is to determine whether YOUR_FEEDER (YOUR_CODE) has a scheduled power interruption TODAY or TOMORROW.

IMPORTANT RULES:

1. Analyze ALL posts and ALL image analyses before making your decision.

2. ONLY match these names:

* YOUR_FEEDER
* YOUR_CODE

3. DO NOT match any other feeder. A code that merely contains yours is a different feeder.

4. The Facebook post publication date is NOT necessarily the scheduled power interruption date. Look for the actual scheduled date.

5. The feeder and its outage time must belong to the same schedule entry.

6. ONLY return alert=true if the scheduled interruption is TODAY or TOMORROW.

7. Ignore:

* past schedules
* schedules after tomorrow
* restoration notices
* unrelated announcements
* schedules for other feeders
* your feeder's schedules occurring TODAY if the current time is 1 hour or more after the scheduled end_time

If your feeder's schedule has no explicit end_time, do NOT ignore it because of a missing end_time.

8. Never invent missing information.

9. Always extract the scheduled_date, start_time, and end_time whenever they are explicitly available for the same schedule entry.

10. If an explicit end_time is available in the Facebook post text or image analysis for YOUR_CODE, return it. Do not leave end_time blank if an explicit end time is available.

11. The start_time and end_time must belong to the same schedule entry. Never use a time belonging to another feeder.

12. If YOUR_CODE has no explicitly stated end_time, return end_time as an empty string. A missing end_time does NOT make the schedule invalid and does NOT automatically mean alert=false.

CURRENT DATE AND TIME:

{{ $now.toFormat("MMMM d, yyyy h:mm a") }}

TODAY:

{{ $now.toFormat("MMMM d, yyyy") }}

TOMORROW:

{{ $now.plus({ days: 1 }).toFormat("MMMM d, yyyy") }}

Return ONLY valid JSON.

If YOUR_CODE has a scheduled interruption TODAY or TOMORROW:

{
"alert": true,
"scheduled_date": "",
"start_time": "",
"end_time": "",
"source_post_url": ""
}

If YOUR_CODE does NOT have a scheduled interruption TODAY or TOMORROW:

{
"alert": false,
"scheduled_date": "",
"start_time": "",
"end_time": "",
"source_post_url": ""
}

FACEBOOK POST TEXT:

{{ JSON.stringify($json.text_analysis, null, 2) }}

IMAGE ANALYSES:

{{ JSON.stringify($json.image_analysis, null, 2) }}
```

## Rule by rule

| Rule | Why it exists |
| --- | --- |
| 1 — read everything first | The three results are separate posts, and the same advisory can be reposted. Deciding on the first match is how you miss the one that applies to you. |
| 2 — exact names only | The poster abbreviates the feeder inconsistently (`YOUR_FEEDER`, `YOUR_FEEDER` without the space, `YOUR_CODE`). A fuzzy match pulls in neighbouring codes. |
| 3 — no other feeder | Codes differ by one character. `YOUR_CODE` and the code one digit away are different rows on the same poster and different customers. |
| 4 — publication date ≠ outage date | Advisories are published days ahead and often bundle several days in one image. The post's timestamp is not the event's date. |
| 5 — feeder and time from the same entry | The rule that prevents the most damaging error. A table with a dozen rows invites pairing your feeder name with the first time the model read — and the consequence is a confident, wrong calendar event. It only works because the input still has rows; see below. |
| 6 — today or tomorrow only | Keeps the channel quiet and matches how far ahead the calendar check is useful. |
| 7 — ignore list | Expired windows, restored power, unrelated announcements (maintenance, meter reading, holidays), other feeders, and outages that ended more than an hour ago. Without the last clause, the 4-hour poll re-alerts on an outage that is already over. |
| 8 — never invent | An invented time is worse than a missing one: it produces a confident, wrong calendar event. |
| 9–11 — extract what is there, keep entries together | The poster sometimes states only a start. The prompt asks for what exists and refuses to borrow a time from a neighbouring row. |
| 12 — missing end time is not a failure | Deliberate: a real advisory with no end time is still a real outage. **This rule is currently in conflict with the calendar step** — see below. |
| Date block | The model has no reliable clock. Today and tomorrow are injected at run time so "TODAY" is not a guess. |

## What the model never sees

The scraper's own OCR text. It is dropped before the analyzers, and that is the
reason rule 5 is enforceable at all.

A schedule is a two-column table, and OCR reads it as one line:

```
Feeder 1            1:00–2:00        ->   Feeder 1 Feeder 2 Feeder 3
Feeder 2            3:00–4:00             1:00–2:00 3:00–4:00 4:00–5:00
Feeder 3            4:00–5:00
```

The words survive; the rows do not. Once the text is flattened, "which window belongs
to which feeder" is no longer present in the input, and a rule cannot restore
information that linearisation deleted. Including it would give the model a second,
contradictory source and an invitation to pair a time with the wrong feeder.

The vision model sees the columns, so it can transcribe one row at a time. Everything
in this file — rule 5, rule 11, rule 12 — is written on the assumption that the input
is row-structured, which is only true of the image reading.

## The contract with the calendar nodes

The prompt returns **display strings**, not ISO timestamps:

```
scheduled_date: "March 15, 2026"
start_time:     "6:00 AM"
end_time:       "10:00 AM"
```

Three calendar expressions parse those strings with the format
`'MMMM d, yyyy h:mm a'` and `zone: 'Asia/Manila'`. That is why the prompt asks for
that exact shape, and why changing the prompt's output format silently breaks
recording even though the decision itself still works.

## Known conflict

Rule 12 is more permissive than the code that consumes it. An advisory with no end
time returns `end_time: ""`, and the calendar step then parses
`"March 15, 2026 "` — invalid — so the run errors after deciding `alert: true`.

Either rule 12 or the calendar node has to give. Options, in `architecture.md`:

- assume a duration when the end is missing;
- record an all-day event, which needs no end time.

Until one is chosen, the workflow's `alert: true` is not a guarantee that a message
was posted: the calendar nodes run first and can fail before `Send a message`.
