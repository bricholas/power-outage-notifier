# Runbook

From a fresh n8n instance to a workflow that posts on its own. Fifteen minutes if
the credentials already exist.

## 1. Import

n8n → **Workflows** → **Import from File** → pick one of:

- `workflows/power-outage-notifier.json` — notification only, calendar event deleted afterwards
- `workflows/power-outage-notifier-keep-history.json` — calendar event kept

Both import **inactive**. Nothing runs until you turn it on, which is what you want:
the workflow will hit Apify and post to Discord the moment it is active.

## 2. Create the credentials

Every service here is an account you already own. In n8n you can either connect the
account through its OAuth flow or paste a token you generated yourself — nothing in
this workflow points at the author's accounts or quotas.

| Credential | Used by | Notes |
| --- | --- | --- |
| Apify OAuth2 (or API token) | `Get Provider Posts` | The free plan covers three results per run |
| Discord bot | `Send a message` | The bot needs *Send Messages* in the target channel |
| Google Calendar OAuth2 | `Look for schedules`, `Create…`, `Delete…` | Same Google account that owns the calendar |
| Google Gemini (PaLM) API | `Google Gemini Chat Model`, `Analyze an image 1..3` | One key is the minimum |

The export contains **no credentials**, by design: an n8n export normally carries
credential ids and names, which is account structure you should not publish. Every
node opens with an empty credential field.

Because the three analyzers are a quota fallback, they are only useful with
**different** keys. Point all three at the same credential and the chain degrades to
one analyzer retried three times. Add extra keys on the same Google account or on
separate free accounts, then assign one per analyzer.

## 3. Fill in the placeholders

The workflow carries a sticky note with this list. Miss one and the run is either
silent or wrong, so do them in this order.

| Value | Node | How to get it |
| --- | --- | --- |
| `YOUR_PROVIDER_PAGE` | `Get Provider Posts` → start URL | The Facebook page slug, e.g. `https://www.facebook.com/SOMEUTILITY/` |
| `YOUR_DISCORD_GUILD_ID` | `Send a message` | Discord → Settings → Advanced → Developer Mode, then right-click the server → *Copy Server ID* |
| `YOUR_DISCORD_CHANNEL_ID` | `Send a message` | Right-click the channel → *Copy Channel ID*. The field expects the bare ID, not the channel URL |
| `YOUR_CALENDAR_ID` | `Look for schedules`, `Create the power outage schedule` | Google Calendar → calendar settings → *Integrate calendar* → Calendar ID. Switch the field to *From list* if you would rather pick the calendar by name |
| `YOUR_FEEDER` | Decision prompt, Discord message, calendar title | The feeder exactly as the utility prints it |
| `YOUR_CODE` | Decision prompt, Discord message | The short code, e.g. `DF3` |

`YOUR_FEEDER` and `YOUR_CODE` appear in three nodes each. The decision prompt is the
one that matters — if the prompt still contains the literal `YOUR_CODE`, the model
will look for a feeder that does not exist and always answer `alert: false`.

The three calendar nodes use `YOUR_CALENDAR_ID` in *By ID* mode, so the placeholder is
the literal you replace. The Discord guild and channel fields are in *By ID* mode for
the same reason: paste the numeric IDs rather than the invite or channel URL, which
is what the export contained before it was cleaned.

## 4. Adjust the timezone if needed

Three expressions hardcode `zone: 'Asia/Manila'` while parsing the outage window.
If your utility is elsewhere, change it in:

- `Look for schedules` — `timeMin` and `timeMax`
- `Create the power outage schedule` — `start` and `end`

## 5. Test before activating

Run each stage by hand from the editor; the **Execute step** button stops at the
node you select.

1. **`Get Provider Posts`** — expect three posts. If the page posted recently, at
   least one should carry a photo.
2. **`Prepare Images for Analysis`** — every item should have an `image_url`. An
   empty list here means every post was text-only, and the pipeline cannot continue
   (see `docs/architecture.md`).
3. **`Analyze an image 1`** — the output should be transcribed text, not a summary.
4. **`Basic LLM Chain`** — should return the JSON block from `docs/prompt.md`.
   Check `scheduled_date` against the poster by eye; this is the step that is worth
   verifying manually once.
5. **`Look for schedules`** — on a fresh calendar this returns one empty item, which
   is what lets the IF node continue.
6. **`Send a message` / `Create the power outage schedule`** — run them against a
   throwaway channel and a scratch calendar the first time.

Then delete the test event and the test message, and check that a second run does
**not** post again: that is the duplicate check working.

## 6. Activate

Toggle the workflow on. The trigger then fires every four hours, counted from
activation — so the next run can be up to four hours away. Run it once by hand if
you want an answer immediately.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Calendar event created, no Discord message | `Send a message` has no credential, or the bot lacks *Send Messages* in that channel |
| `Invalid DateTime` in a calendar node | The advisory has no end time. Rule 12 accepts it; the calendar cannot. See the end-time gap in `docs/architecture.md` |
| Nothing happens, no error | Every post was text-only, or `alert` was `false`. Open the `Basic LLM Chain` output and read it — the decision is a single JSON object |
| `alert` is always `false` | The prompt still contains `YOUR_CODE`, or the feeder name does not match how the poster prints it |
| Repeated alerts for the same outage | Wrong calendar ID, or the event was already deleted by an earlier run |
| `429` / quota errors from an analyzer | That key is spent for the day. The error output should route to the next analyzer; if all three are spent, the run fails |
| Scraped posts are empty or stale | Apify actor limits, or the page changed its markup |
