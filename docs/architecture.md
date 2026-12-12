# Architecture

Twenty-seven nodes in one workflow, plus a configuration sticky note. The shape is a
straight line with one fan-out and one loop-free branch: nothing here runs in
parallel except the three analyzers, and even they are sequential on purpose — each
one is a fallback for the one before it.

## Flow

```mermaid
flowchart TD
  A[Schedule Trigger<br/>every 4 hours] --> B[Get Provider Posts<br/>Apify, 3 results]
  B --> C[Organize<br/>unwrap shared posts]
  C --> D[Split into Items]
  D --> E[Prepare Images for Analysis<br/>one photo per post]
  E --> F1[Url to Binary 1]
  F1 --> G1[Analyze an image 1<br/>key 1]
  G1 -->|ok| H1[Attach Metadata 1]
  G1 -->|error| F2[Url to Binary 2]
  F2 --> G2[Analyze an image 2<br/>key 2]
  G2 -->|ok| H2[Attach Metadata 2]
  G2 -->|error| F3[Url to Binary 3]
  F3 --> G3[Analyze an image 3<br/>key 3, retried]
  G3 --> H3[Attach Metadata 3]
  H1 --> M1[Merge 1]
  H2 --> M1
  M1 --> M2[Merge 2]
  H3 --> M2
  M2 --> K[Compile all text]
  K --> L[Basic LLM Chain<br/>decision prompt]
  L --> T[Text to Json]
  T --> P{alert?}
  P -->|false| Z[End]
  P -->|true| Q[Look for schedules<br/>calendar query]
  Q --> R{event already exists?}
  R -->|yes| Z
  R -->|no| S[Send a message<br/>Discord]
  R -->|no| U[Create the power outage schedule]
  S --> Z
  U --> W[Wait until end + 1 hour]
  W --> X[Delete the power outage schedule]
```

The `Wait` and `Delete` nodes do not exist in
`power-outage-notifier-keep-history.json`; there, `Create the power outage
schedule` is the last node and its event stays.

## Stages

| Stage | Nodes | What happens |
| --- | --- | --- |
| Trigger | `Schedule Trigger` | Every four hours. No webhook, no manual step. |
| Fetch | `Get Provider Posts` | Apify actor `KoJrdxJCTtpon81KY` (`apify/facebook-posts-scraper`), `resultsLimit: 3`, captions off. |
| Normalise | `Organize` | Unwraps shared posts (`sharedPost`), takes the **first** `Photo` per post, keeps `post_id`, `post_url`, `post_text`, `post_date` and the photo's `image_url`. The scraper's `ocr_text` is discarded here — see below. |
| Expand | `Split into Items` → `Prepare Images for Analysis` | Drops posts with no photos; emits one item per post carrying `image_number` and `image_url`. |
| Download | `Url to Binary 1..3` | Pulls the image into binary so the analyzer receives a file. |
| Read | `Analyze an image 1..3` | Gemini `models/gemini-3.6-flash`, task: transcribe every visible character, preserve numbers, dates, times and feeder names, do not summarise or invent. |
| Attach | `Attach Metadata 1..3` | Reads `content.parts[0].text` and restores `post_number`, `image_number`, `image_url`. |
| Combine | `Merge 1` → `Merge 2` | Runs 1 and 2 are merged, then the result is merged with run 3. Merge nodes pass items through rather than joining on a key. |
| Assemble | `Compile all text` | Regroups analyses by `post_number` and emits one item: `{ text_analysis[], image_analysis[] }`. Posts whose analysis never arrived get `"No image analysis available"`. |
| Decide | `Basic LLM Chain` | The decision prompt (see `prompt.md`), retried up to 5 times, 5 s apart. |
| Parse | `Text to Json` | Strips ```json fences, `JSON.parse`. |
| Branch | `If There is Power Outage` | `alert === true` continues; anything else ends the run. |
| Deduplicate | `Look for schedules` → `If Schedule does not exist yet` | Queries the calendar for the exact window; proceeds only when the result has no `id`. |
| Notify | `Send a message` | Discord `@everyone` with feeder, date, window and source URL. |
| Record | `Create the power outage schedule` | Event titled `Power Outage - YOUR_FEEDER`, start/end parsed from the date and times in `Asia/Manila`. |
| Cleanup | `Wait` → `Delete the power outage schedule` | Waits until one hour after the event ends, then deletes it by id. |

## Data shapes

```jsonc
// After Organize
{ "posts": [
  { "post_number": 1, "post_id": "...", "post_url": "https://...",
    "post_text": "...", "post_date": "...",
    "photos": [{ "image_url": "https://..." }] }
] }

// Item sent to an analyzer
{ "post_number": 1, "post_id": "...", "post_url": "...", "post_text": "...",
  "post_date": "...", "image_number": 1, "image_url": "https://..." }

// After Attach Metadata
{ "post_number": 1, "image_number": 1, "image_url": "https://...",
  "analysis": "transcribed text" }

// Into the chat model
{ "text_analysis": [{ "post_number": 1, "post_date": "...", "post_url": "...",
    "post_text": "..." }],
  "image_analysis": [{ "post_number": 1,
    "images": [{ "image_number": 1, "analysis": "..." }] }] }

// Decision
{ "alert": true, "scheduled_date": "March 15, 2026",
  "start_time": "6:00 AM", "end_time": "10:00 AM",
  "source_post_url": "https://..." }
```

`scheduled_date`, `start_time` and `end_time` are **display strings**, not ISO
dates. Every calendar node re-parses them with an explicit format, which is why the
format is part of the prompt's contract.

## The OCR that is not used

The scraper returns OCR text for every photo, and the first version of this workflow
kept it as a fallback. It is now dropped before the analyzers, on purpose.

Schedule posters are tables. A row is a feeder and its window, and the association
between them is carried by **horizontal position**:

```
Feeder 1            1:00–2:00
Feeder 2            3:00–4:00
Feeder 3            4:00–5:00
```

OCR is a linear reader, so it emits:

```
Feeder 1 Feeder 2 Feeder 3 1:00–2:00 3:00–4:00 4:00–5:00
```

Every token is correct and the table is gone. `4:00–5:00` is now adjacent to
`Feeder 3` in the string, but it was equally adjacent to nothing in the layout — the
pairing existed only as geometry. Passing that text to the decision model creates a
new risk rather than a fallback: the model has to *guess* which time belongs to
which feeder, which is the one thing prompt rule 5 forbids it to do.

A vision model reads the image as an image, so it can transcribe row by row. That is
the entire trade: the analyzers exist because the source is a picture, not because
text OCR is unavailable.

If the fallback is ever wanted, it has to preserve structure — either the image is
cropped per row, or the OCR is asked to emit one line per visual row. Feeding the
flattened text to the model is worse than feeding it nothing.

## Failure paths

| Situation | Behaviour | Where |
| --- | --- | --- |
| An analyzer's key is out of quota | The error output feeds the next `Url to Binary`, which re-downloads and retries on the next key | `Analyze an image 1`, `2` |
| All three keys fail | Analyzer 3 retries five times, then the execution fails; no metadata, so no decision | `Analyze an image 3` |
| The image download fails | No error output is wired on the HTTP nodes, so the run stops there | `Url to Binary 1..3` |
| A post has no photo | Dropped before the analyzers. If **every** post in a run is text-only, the pipeline emits nothing and the run ends silently — a text-only advisory never reaches the model | `Prepare Images for Analysis` |
| The model replies with prose | `JSON.parse` throws and the run fails | `Text to Json` |
| The advisory has no end time | The prompt accepts it and returns `end_time: ""`. The calendar expressions then try to format `"March 15, 2026 "` and fail | prompt rule 12 vs `Look for schedules` |
| The calendar query finds nothing | `Look for schedules` has *Always Output Data* on, so one empty item reaches the IF node, `id` does not exist, and the alert proceeds | `Look for schedules` |
| The same outage appears twice | The existing event's `id` is present, the IF sends nothing | `If Schedule does not exist yet` |
| An advisory is posted just after a run | Picked up within four hours | `Schedule Trigger` |

### The end-time gap

This is the one defect worth knowing about before trusting a silent workflow. The
prompt says, twice, that a missing end time does not invalidate an advisory:

> If YOUR_CODE has no explicitly stated end_time, return end_time as an empty string.

The calendar step then builds `scheduled_date + ' ' + end_time` and parses it with
`'MMMM d, yyyy h:mm a'`. An empty end time yields an invalid date, so an advisory
without an end time is accepted by the decision step and rejected by the recording
step — the run errors after it has already decided there is an outage.

Two ways out, neither implemented here:

- Default the end to the start plus an assumed duration (two hours is typical for
  these advisories), and say so in the Discord message.
- Treat an advisory with no end time as an all-day event, which needs no end time.

The second keeps the message honest but widens the window; the first keeps the
window and invents a value. Either is a one-line change in the calendar nodes and
worth making before relying on the workflow.

## Deliberate non-features

- **No database.** The calendar is the record. Adding one would mean two sources of
  truth for "was this announced".
- **No retry queue for missed posts.** Three results per run covers a four-hour gap
  because the page posts rarely; a busier page would need a cursor.
- **No image stitching.** One photo per post. A multi-image advisory is read from
  its first photo only.
