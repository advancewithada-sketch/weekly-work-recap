# The Weekly Work Recap: features and how to change them

Every feature below is a few lines in [`PROMPT.md`](PROMPT.md). Change the words and you change the behaviour. Run the task once by hand after any edit.

## Reads each client's weekly cap straight from the project name

**What it does.** Step 3 parses the hours out of each Timing project title, like `Client A (6h cap)` or `My business (12h weekly)`, and reports hours logged, the cap, and hours over or under. Projects with no cap in the title are left out of the client section.

**Why it's there.** So the rules live in your own tracker, not in the agent. It never guesses a cap that isn't in the title.

**How to change it.**
- Change a cap: rename the project in Timing. Nothing in the prompt changes.
- Different naming: edit the examples and the parsing line in step 3 to match how you name projects.
- Caps somewhere else: replace step 3's parsing with "read caps from [WHERE YOU KEEP THEM]".
- Leave a project out: add it to the list of non-client projects in step 3.

## Checks the week against a client's 90-day plan: what moved, what's due, what's past due

**What it does.** Step 5 reads the `work_plans` doc. For each client with a plan, it says which milestones this week's work moved toward, which are due in the next 14 days, and which are past due and untouched. It judges "moved toward" only from task titles.

**Why it's there.** No reason is written down beyond what it does. When the week's work doesn't map to any milestone, it says so plainly; the prompt treats that as useful information, not a failure.

**How to change it.**
- Change the look-ahead: change "the next 14 days" in step 5.
- Fill a plan: copy [`work_plans.example.json`](work_plans.example.json). The agent never writes plans itself.
- Turn it off: delete step 5 and the plan line in step 8.

## Task titles for the what, screen time for the how

**What it does.** Step 2 reads your logged time entries: the titles are what you did and the project is who it was for. Step 4 reads your screen time and names the 3 to 5 apps or tools that carried each client's time.

**Why it's there.** The "how" only comes from your screen time, never from what the agent assumes you use. If screen time hasn't synced, it says so rather than filling the gap.

**How to change it.**
- More or fewer tools: change "3-5" in step 4.
- No screen time: delete step 4 and the "how" from step 6.
- Better recaps start in Timing: specific task titles give specific paragraphs.

## Says nothing about plans until a plan exists

**What it does.** Step 5 skips any client whose plan entry is empty. Step 8 adds one line when no plans are set yet, and nothing else about plans.

**Why it's there.** Build the week honestly now and leave the plan framing off until a plan exists.

**How to change it.**
- Remove the reminder line: delete the "No 90-day plans set" line in step 8.
- Never use plans: delete step 5 and its storage, as in the README.
