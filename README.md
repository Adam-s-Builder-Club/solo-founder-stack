# The Solo Founder Stack

I run my startup solo. No team, no agency, no ops hire. Three tools cover the work a small company would need, and I've sent 100,000+ outreach emails and shipped product daily off this exact setup. Here's the whole thing.

## The stack

| Job | Tool | What it stands in for |
|-----|------|------------------------|
| Plans my day | GitHub Projects + Claude | A project manager |
| Writes the code | Claude Code | A dev team |
| Runs outreach | Bavlio | A marketing team |

## 1. GitHub + Claude plans my day

Every bug, feature, and content task lives on one GitHub Projects board. Mine is called "Team Daily" and it's just `Todo -> In Progress -> QA Testing -> Done`.

The part that changed things: I stopped deciding what to work on. Claude reads the board every morning, weighs what's blocking revenue against what's cosmetic, and hands me an ordered list. I work it top to bottom. No more opening the laptop and staring at 40 cards wondering where to start.

Set it up:
1. Make a GitHub Project (board view). Columns: Todo, In Progress, QA Testing, Done.
2. Turn every unit of work into a card with a one-line finish condition ("done when X").
3. Each morning, ask Claude: "Read my board, rank the open cards by revenue impact, give me an ordered list." Then just execute.

## 2. Claude Code writes the code

Claude Code is the terminal agent that does the building. I describe the outcome, it reads the repo, writes the change, runs the tests, and reports back. I review and ship. I'm at roughly 10% writing, 90% reviewing now.

What actually moves the quality:
- A `CLAUDE.md` in every repo with the architecture, the deploy flow, and the house rules. This is the biggest lever by far. The agent is only as good as the context you hand it.
- One concern per task. Smallest change that works.
- Make it prove the change by running the real flow, not just "tests pass."
- Let it plan before it writes anything non-trivial.

## 3. Bavlio runs outreach as my marketing team

Cold outreach is a full-time job I don't have, so [Bavlio](https://bavlio.com) does it. I set the ideal customer, it sources matching leads, enriches for verified emails, and writes a personalized first line per lead. Then it runs the email and LinkedIn campaigns and follows up on its own.

The flow:
1. Define your customer: industry, title, company size.
2. It sources leads and finds verified emails.
3. It drafts a real opener per lead, not a mail-merge blast.
4. Campaigns send and follow up automatically.

I built this one because I'd already done outreach the hard way and knew what a personalized opener at volume is worth.

## Why three tools beats a team

A team costs salaries, coordination, and months of ramp. These three cost none of that. The whole thing runs off a laptop, and the only real input left is judgment: what to build, what "good" looks like, who to sell to. Everything mechanical is handled.

Start with one. Drop a `CLAUDE.md` in your main repo and let Claude Code make one small change end to end. Once you trust that loop, add the board, then the outreach.

## More

Everything I build and teach is free in my Builder Club: https://www.skool.com/adams-builder-club-5635

Found a broken link or a typo? Open an issue and I'll fix it.
