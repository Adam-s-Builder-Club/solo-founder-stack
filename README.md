# The Solo Founder Stack

The exact setup I use to run my startup solo. No team, no agency, no ops hire. Three tools do the work of a whole company. Here's the full walkthrough.

## The stack

| Job | Tool | What it replaces |
|-----|------|------------------|
| Plans my day | GitHub Projects + Claude | A project manager |
| Writes the code | Claude Code | A dev team |
| Runs outreach | Bavlio | A marketing team |

## 1. GitHub + Claude plans my day

Everything I'm working on lives on one GitHub Projects board (mine is "Team Daily"): a simple `Todo -> In Progress -> QA Testing -> Done` flow. Every bug, feature, and content task is a card.

The trick: Claude reads the board and tells me what to work on next instead of me deciding. Each morning it pulls the open cards, weighs what's blocking revenue vs. what's cosmetic, and hands me an ordered list. I stop context-switching and just execute top-down.

**Set it up:**
1. Create a GitHub Project (board view). Columns: Todo, In Progress, QA Testing, Done.
2. Make every unit of work a card with a clear acceptance line ("done when X").
3. Ask Claude each morning: "Read my board, rank the open cards by revenue impact, give me an ordered list." Work it top-down.

## 2. Claude Code writes the code

Claude Code (the terminal agent) does the actual building. I describe the outcome, it reads the repo, writes the change, runs the tests, and reports back. I review and ship.

**How I get good output:**
- A `CLAUDE.md` in every repo with the architecture, the deploy flow, and the house rules. This is the single biggest quality lever. The agent is only as good as the context you give it.
- Smallest possible change per task. One concern at a time.
- Make it prove the change works (run the real flow), not just "tests pass."
- Let it plan before it codes on anything non-trivial.

## 3. Bavlio runs outreach as my marketing team

Cold outreach is a full-time job I don't have time for, so [Bavlio](https://bavlio.com) runs it. It finds leads, writes personalized openers per prospect, and runs the email + LinkedIn campaigns on autopilot. It's the "marketing team" in the setup: I set the ICP, it does the sourcing, personalization, and sending.

**The flow:**
1. Define your ideal customer (industry, title, company size).
2. Let it source matching leads and enrich for verified emails.
3. It drafts a personalized first line per lead (not a mail-merge blast).
4. Campaigns send and follow up automatically.

## Why three tools beats a team

A team has coordination cost, salaries, and ramp time. These three have none. The whole thing runs from a laptop, and the only real input is my judgment: what to build, what "good" looks like, and who to sell to. Everything mechanical is delegated.

Start with one. Put a `CLAUDE.md` in your main repo and let Claude Code make one small change end-to-end. Once you trust the loop, add the board, then the outreach.

## More

Everything I build and teach is free in my Builder Club: https://www.skool.com/adams-builder-club-5635

Found a broken link or a typo? Open an issue and I'll fix it.
