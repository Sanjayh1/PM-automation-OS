# PM Automation OS

Claude prompts, goal templates, and recurring loops for the work product managers repeat every week: business reviews, interview synthesis, backlog triage, competitor monitoring, and stakeholder updates.
 
Each automation is a plain Markdown file you can copy, point at your own data, and run. Fictional demo data is included, so you can test everything before connecting real accounts.

## Start here: 15 minutes

1. Open [`prompts/morning-brief-routine.md`](prompts/morning-brief-routine.md).
2. Copy the prompt into a new Routine at claude.ai/code/routines.
3. Attach only Google Calendar, Gmail, and Slack. Detach everything else.
4. Click **Run Now** and watch it finish.
5. Check your Slack DM for the brief.

If you don't use Slack, change the last line of the prompt to send the brief somewhere else.

## What's in here

| Folder / file | What it is |
|---|---|
| `definitions.md` | The six building blocks: scheduled task, goal, loop, workflow, sub-agent, graph. |
| `20-tasks-map.md` | 20 common PM tasks, each mapped to the building block that fits it. |
| `prompts/` | Copy-paste prompts, one per file. |
| `goal-templates/` | A three-part finish-line template, plus three filled examples. |
| `loops/` | 12 recurring loops, from weekly business reviews to metric anomaly alerts. |
| `demo-workspace/` | Fictional emails, interviews, tickets, and metrics for practice. |
| [`examples/`](examples/weekly-business-review/run-notes.md) | A test run of the weekly business review loop on the demo data, with output and run notes. |

## How a loop is built
 
Every loop has the same six pieces:
 
1. **Trigger:** what starts it, such as a schedule or an event.
2. **Skill file:** the full prompt.
3. **Maker:** drafts the output.
4. **Checker:** verifies the draft, for example by tracing each number to its source.
5. **Gate:** decides whether the output gets posted.
6. **State file:** carries memory from one run to the next.
 
## How to use it
 
1. Find a task you do every week in [`20-tasks-map.md`](20-tasks-map.md).
2. Open the matching prompt, goal template, or loop, if there is one.
3. Run it against `demo-workspace/` first.
4. Swap in your own data and review the first few outputs before you put it on a schedule.
 
## Credits
 
Based on the PM Automation webinar ([landpmjob.com](https://landpmjob.com)). The original prompts, templates, loops, and demo data come from that session.
