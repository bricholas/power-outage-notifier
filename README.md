# Power Outage Notifier

An n8n workflow that watches a power utility's Facebook page and posts a Discord
alert when your feeder has an outage scheduled for today or tomorrow.

Those advisories are Facebook posts, and the schedule itself is a photograph attached
to each post: one table, every feeder. The post text usually omits the date, the
window and the feeder code, so reading that image is the only way to know. This
workflow scrapes the page every four hours, transcribes the poster with a vision
model, and asks a language model whether one specific feeder appears for today or
tomorrow. When it does, it writes a calendar event and posts to Discord once.

Built as a personal automation, then turned into a template: the feeder name, the
page and every channel ID are placeholders.

**Single file:**
[docs/power-outage-notifier-architecture.pdf](docs/power-outage-notifier-architecture.pdf)
— the same material as a 16-page A4 PDF with the pipeline diagram, for sharing or
printing.

## Two variants

| File | Calendar behaviour |
| --- | --- |
| `workflows/power-outage-notifier.json` | Creates the event, then deletes it an hour after the outage window |
| `workflows/power-outage-notifier-keep-history.json` | Creates the event and leaves it alone |

Import one or the other; they are otherwise identical.

The default keeps no record. The second is for people who want their calendar to
double as a log of past outages — which is how the idea started: the calendar
lookup that suppresses duplicate alerts is the same data used for history.

## What it needs

- **n8n**, self-hosted or cloud, recent enough to have the LangChain nodes.
- **Apify** account, using the `apify/facebook-posts-scraper` actor
  (`KoJrdxJCTtpon81KY`). The free plan is enough at three results per run.
- **Discord** bot with permission to post in the target channel.
- **Google Calendar** OAuth credentials.
- **A vision-capable model and a chat model.** The export uses Gemini because its
  free tier covered the task. Nothing in the design depends on Gemini: the nodes
  are ordinary LangChain/Gemini nodes, so changing provider is a node swap, not a
  redesign.

## Configure

Six placeholders have to be replaced after import. The workflow has a sticky note
listing them, and `setup/runbook.md` walks through the order.

| Placeholder | Where it appears |
| --- | --- |
| `YOUR_PROVIDER_PAGE` | `Get Provider Posts` → Apify start URL |
| `YOUR_DISCORD_GUILD_ID` | `Send a message` |
| `YOUR_DISCORD_CHANNEL_ID` | `Send a message` |
| `YOUR_CALENDAR_ID` | `Look for schedules`, `Create the power outage schedule` |
| `YOUR_FEEDER` | Decision prompt, Discord message, calendar event title |
| `YOUR_CODE` | Decision prompt, Discord message |

Credentials are **not** included in the export. Each node opens with an empty
credential field and asks you to pick one.

## How it works

1. A schedule trigger runs every four hours and asks Apify for the page's three
   most recent posts. The number is small because these pages post rarely — three
   is enough to cover the gap since the previous run.
2. `Organize` flattens shared posts, keeps the first photo of each post, and keeps
   the post text, URL and date alongside it.
3. `Prepare Images for Analysis` drops posts without photos and emits one item per
   post carrying the image URL.
4. Three analyzers are chained, each on a separate free API key. If one is out of
   quota, the image is downloaded again and sent to the next.
5. `Compile all text` groups the analyses back onto their posts.
6. The decision prompt reads the post text and the image analyses together and
   returns JSON: is this feeder scheduled for today or tomorrow, and between which
   times.
7. If there is an alert, the calendar is checked for an event covering that window.
   Only when none exists does it create one and post to Discord.
8. The default variant waits until an hour after the outage ends, then deletes the
   event.

## Why the pieces look like this

**Three analyzers, not three opinions.** They all use the same model. The chain
exists because a shared free tier runs out of quota; each analyzer has a different
key and the error output of one feeds the next. A paid key would make one analyzer
enough, and the chain could simply be deleted.

**The calendar is the duplicate check.** Six runs a day must not produce six
messages, and the calendar is a store that already exists and is pleasant to read.
The same lookup yields a history of outages if you keep the events.

**A language model decides.** The poster is a table with a dozen feeders; matching
must respect which row a time belongs to. Rules in a prompt — exact feeder names,
no adjacent codes, times from the same entry, never invent a missing field — handle
that better than parsing a photograph with regular expressions.

## Why not the scraper's own OCR

Apify already returns OCR text for each photo, so the obvious question is why this
adds a vision model at all. The answer is the layout. A schedule is two columns:

```
Feeder 1            1:00–2:00
Feeder 2            3:00–4:00
Feeder 3            4:00–5:00
```

Text OCR reads left to right, top to bottom, so it produces:

```
Feeder 1 Feeder 2 Feeder 3 1:00–2:00 3:00–4:00 4:00–5:00
```

Every word survives, the **row membership does not**. Nothing downstream can tell
that `4:00–5:00` belongs to Feeder 3 rather than Feeder 1, because that relationship
existed in the position of the text on the page, and position is exactly what
linearisation throws away. A prompt rule cannot recover it, however carefully it is
written — which is why this workflow does not feed the scraper's OCR to the model at
all, and drops the field before the analyzers run. A vision model sees the two
columns, so it can transcribe each row as a unit.

The same failure is why an image is worth more than the post text here: the caption
often has no date, no window and no feeder code, and the table is published only as
a photograph.

## Limitations

- **Single feeder.** `YOUR_FEEDER` is one value in the prompt. Supporting several
  feeders means changing the prompt and the calendar check.
- **Polling, not streaming.** An advisory published just after a run waits up to
  four hours.
- **Photographs are the weak link.** A low-resolution image or a merged table cell
  can yield the wrong time. The scraper's own OCR is not used at all: it flattens
  the table's columns, so a time can no longer be tied to its feeder (see above).
- **A missing end time breaks the calendar step.** The prompt deliberately accepts
  an advisory with no end time (`end_time` may be `""`), but the calendar
  expressions format `date + end_time` and fail on an empty value. The prompt is
  more permissive than the code downstream; see `docs/architecture.md`.
- **Text-only posts are skipped.** Posts without a photo are dropped before the
  analyzers, and if every post in a run is text-only, the run ends without a
  decision.
- **One malformed reply ends the run.** `Text to Json` strips code fences and calls
  `JSON.parse` with no guard.
- **Timezone is hardcoded** to `Asia/Manila` in three calendar expressions.
- **No per-user settings.** One channel, one mention, no quiet hours.

## Files

```
workflows/
  power-outage-notifier.json                # deletes the event after the window
  power-outage-notifier-keep-history.json   # leaves the event in place
docs/
  architecture.md                           # pipeline, data shapes, failure paths
  prompt.md                                 # the decision prompt, rule by rule
  power-outage-notifier-architecture.pdf    # all of the above as a 16-page A4 document
setup/
  runbook.md                                # credentials, import order, first run
```

## Privacy

The published export contains no channel IDs, calendar IDs, API keys, credential
names, node-level pinned data, or feeder names. The feeder, the page and the
instance are all placeholders.
