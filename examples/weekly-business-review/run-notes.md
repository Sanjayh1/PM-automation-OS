# Run notes: weekly business review loop

**Run date:** Dec 30, 2026. **Data:** the fictional files in `demo-workspace/`. **Run by:** Claude, in a chat session.

This was a manual test run. It wasn't scheduled or posted to Slack. The same session drafted and checked the review, with the arithmetic recomputed in code.

## Files

- [`wbr-2026-08-03.md`](wbr-2026-08-03.md): the review the loop produced.
- [`wbr-state.md`](wbr-state.md): the memory it leaves for next week's run.

## What the checker found

| Check | Result |
|---|---|
| Recompute every percentage | All match the export |
| Compare like periods | DM spam compared 72 hours with a full week. Restated per day |
| Test the stated cause | The shorter-Reels explanation isn't supported by the estimated minutes per view |
| Match totals to source records | The export says 26 tickets, the log lists 25. Flagged |
| Trend claims match the state file | No earlier entries, so the review claims no multi-week trend |

**Gate:** passed. Metrics changed materially, and every number comes from the demo files or is an estimate explained below.

## What changed from the original loop

The original checker confirms that numbers trace to the export and that week-over-week claims match the state file. This run added three checks:

1. Compare like periods before reporting a change.
2. Test any stated cause against the other metrics.
3. Match totals to the source records where they're available.

The original sample output says payouts per 1K views dropped "two weeks running". The demo data only covers one week-over-week change, so this run doesn't repeat that claim.

## Prompt used

```
Weekly business review loop: synthesize this week's metrics vs last
week, with memory of prior weeks.

Read this week's metrics export and the state file. Write the story, not
just the table: what changed, what it means, and whether a footnote from
last week has become a headline.

Before finalizing, check the draft:
- Recompute every percentage from the raw values.
- Compare like periods. Convert to a daily rate if they differ.
- Test any stated cause against the other metrics. If it doesn't fit,
  say so.
- Match totals to source records where available. Flag differences.
- Only claim a multi-week trend if the state file shows it.

Hold the review if any number can't be sourced. If nothing material
changed, write one line saying so. Then append this week to the state
file.
```

## How the estimates work

- **Paid views** = total payouts / payout per 1K views x 1,000
- **Total watch time** = DAU x watch time per user
- **Cost of the lower rate** = this week's paid views x the drop in rate

These assume payouts are based on views, and that payouts and watch time cover the same Reels. Because the inputs are rounded, the change in minutes per view could be anywhere from about -1% to +2%. That's enough to question the stated cause, not to rule it out.
