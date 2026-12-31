# Run notes: weekly business review loop

**What this shows:** the same loop, on the same data, reached the same main finding each time but disagreed on whether the review was ready to send. The cause was a vague rule in the prompt, so the rule was rewritten and tested again.

**Data:** the fictional files in `demo-workspace/`. **Dates:** Dec 30, 2026. These were manual test runs, not scheduled, and nothing was posted to Slack.

## Files

- [`wbr-2026-08-03.md`](wbr-2026-08-03.md): the review, from run 4 with light edits.
- [`wbr-state.md`](wbr-state.md): the memory it leaves for next week's run.

## The runs

| Run | Setup | Decision | What it added |
|---|---|---|---|
| 1 | Claude, in the chat where the example was built | Send | Questioned the shorter-Reels explanation. Missed that ticket dates don't match the week |
| 2 | New chat, first prompt | Send | Caught the ticket dates. Not independent: it could search the run 1 chat |
| 3 | Incognito chat, first prompt | **Hold** | Same main finding, but blocked the review over missing files |
| 4 | Incognito chat, new hold rule, two email threads added | Send, with flags | Caught that the DM spam spike belongs to the previous week |

## What went wrong

The first prompt said to hold the review "if any number can't be sourced", without saying what counts as sourced. Runs 1 and 2 accepted any number in the metrics export. Run 3 also wanted the documents that the export cites, and a state file that can't exist on a first run.

## What changed

The new rule separates problems that block the review from problems that only need a flag.

| Hold | Flag |
|---|---|
| A number isn't in the metrics export | Totals differ from source records, but the headline stands |
| The export is for the wrong week | Sources cover different dates |
| A mismatch would change the headline | A cited document wasn't supplied |

For example, the export counts 26 support tickets and the log has 25. That is now flagged, because it doesn't change the headline.

## Limits

- **The new rule has been tested once.** One send decision doesn't prove it's consistent.
- **Run 4 also had more files than run 3,** so the new rule may not be the only reason it was sent.
- **The memory hasn't been tested.** That needs a second week of data.
- **View counts are estimates:** payouts divided by payout per 1K views. This assumes payouts are based on views.

## Edits made to run 4

- Moved the spam spike's date from the flags into the main text.
- Added that the DM filter shipped on Aug 2, from `demo-workspace/bugs.md`.
- Corrected total minutes from 4.7% to 4.8%, and shortened some wording.

## Prompt used in run 4

```
Weekly business review loop: synthesize this week's metrics vs last
week, with memory of prior weeks.

The week of Aug 3, 2026 is the intended week. This is the first run, so
there is no state file yet. Write the review and the new state file
entry in your reply, not as files.

Write the story, not just the table: what changed, what it means, and
whether a footnote from last week has become a headline.

Before finalizing, check the draft:
- Recompute every percentage from the raw values.
- Compare like periods. Convert to a daily rate if they differ.
- Test any stated cause against the other metrics. If it doesn't fit,
  say so.
- Match totals to source records and check they cover the same dates.
- Only claim a multi-week trend if the state file shows it.

HOLD the review only if:
- a number isn't in the metrics export,
- the export is for the wrong week, or
- a mismatch would change the headline.

FLAG, but don't hold, if:
- totals differ from source records without changing the headline,
- sources cover different dates, or
- a cited document wasn't supplied.

Start the reply with SEND or HOLD and the reason.
```

## Who did what

Sanjay Harkawat ran runs 2 to 4. Claude produced the reviews and drafted the prompt changes and these notes.
