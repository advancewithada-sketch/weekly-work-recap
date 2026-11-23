# The Weekly Work Recap

## Make it yours

This is a starting point, not a finished product. It was built for one person's work, and every rule in it is meant to be changed to fit yours. Nothing in here is precious.

- Fill in the `[BRACKETED]` placeholders in [`PROMPT.md`](PROMPT.md) with your own details.
- Read [`FEATURES.md`](FEATURES.md). It explains each feature, why it's there, and which part of the prompt to edit to turn it off, loosen it or swap it.
- Edit the prompt in plain words. If a rule doesn't fit how you work, rewrite it or delete it.
- Run it once by hand after every change and read what comes back.

An AI agent that reads your time-tracking data every Friday afternoon and writes your week back to you, per client: what you actually did, which tools you did it in, how many hours against that client's weekly cap, and who it was for.

It never tracks for you, never decides what mattered, and never talks to a client. It reads, adds up, and writes one message to you. You read it, adjust what it missed, and make your plans.

> "Manual tracking was tricky because I kept on getting out from a workflow and had trouble just getting into a zone. I just wanted that to be one less thing I was doing that wasn't the work of work."
>
> Ada Wogu, Fractional COO, [The Optimized CEO](https://www.theoptimized.ceo)

## Features

- Reads each client's weekly cap straight from the project name
- Checks the week against a client's 90-day plan: what moved, what's due, what's past due
- Task titles for the what, screen time for the how
- Says nothing about plans until a plan exists

**Who it's for:** fractional operators and agency owners who write the same client update by hand every Friday.

**What it replaces:** scrolling back through a week of your own calendar and chat to remember what you did.

## What it does

Every Friday afternoon, at the time you pick (for example [3pm]):

1. Pulls the week (Monday to Friday) from [Timing](https://timingapp.com): your logged tasks per project, plus the auto-tracked screen time that shows which apps and files carried each project.
2. Reads each project's weekly cap straight out of the project name (`Client A (6h cap)`), so the rules live in your own tracker, not in the agent.
3. Writes one paragraph per client: what got done, how, hours against the cap.
4. If you have filled in a 90-day plan for a client, reads the week against it: which milestones moved, which are due in the next two weeks, which are past due and untouched. Until a plan exists it says nothing about plans at all.
5. Sends you one Slack DM and stores the week as a record you can look back on.

## What stays yours

- Deciding what actually mattered, and anything that is bad news.
- What to escalate, and what to say to the client.
- The plans. The agent reads them; it never writes them.

## What it will never do

- Invent a task, a client, a number or an hour. Every figure comes from a Timing call in that run.
- Send an email, post anywhere, or write to a spreadsheet.
- Comment on whether you worked enough, or on your rest.

## Set it up (five steps)

### 1. Name your Timing projects with the cap in the title

The agent parses the hours out of the project name. Nothing else is configured anywhere.

```
Client A (6h cap)
Client B (3h cap)
My business (12h weekly)
Writing (8h weekly)
```

Projects without a cap in the name (Web Browsing, Lunch, Not Working, and so on) are ignored as non-client time.

### 2. Decide where the recap lands

The prompt sends one Slack DM. You need your own Slack member ID and the channel ID of your DM with yourself (open the DM, the URL ends in `/D0…`). If you would rather get it by email or as a note, change step 8 of the prompt to match. Keep it to one destination.

### 3. Create the scheduled agent

In Claude Code, open **Scheduled tasks** (claude.ai/code/routines) and create a new task. Paste [`PROMPT.md`](PROMPT.md) as the prompt after filling in the `[BRACKETED]` placeholders. Schedule: Fridays, late afternoon, in your timezone. Connect the **Timing** and **Slack** connectors.

If you do not want the weeks stored anywhere, delete steps 5 and 7 from the prompt. The recap still arrives in Slack; you just lose the 90-day plan reading.

### 4. Run it once by hand

Hit **Run now** on the task and read what comes back. The first run usually shows you where your project names or caps are messy. Fix them in Timing, not in the prompt.

### 5. Add a 90-day plan when you have one

Copy [`work_plans.example.json`](work_plans.example.json), fill in a client's goal and milestones, and save it where step 5 of the prompt reads from. The next Friday's recap reads the week against it.

## Files

| File | What it is |
| --- | --- |
| `FEATURES.md` | Each feature, why it's there, and which part of the prompt to edit to change it |
| `PROMPT.md` | The agent's instructions, with placeholders for your details |
| `work_plans.example.json` | The shape of a per-client 90-day plan the agent can read |
| `recap.example.md` | What a Friday message looks like (placeholder names and numbers) |

## Shared as-is

This is the agent exactly as it runs in one Fractional COO practice, with names taken out. No support, no roadmap. Fork it and make it yours.

Made by Ada, Fractional COO, at [The Optimized CEO](https://www.theoptimized.ceo). I build the backend your business actually runs on.
