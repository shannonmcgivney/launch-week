# Launch Week: Claude skill pack

You built the app. It works. Nobody's using it. That's a distribution problem, not a product problem. Posting it "everywhere" spreads you thin and buys one day of attention per post. What works better: post where people go looking for new things, pick the places that keep you visible for more than a day, answer every comment, and, the step almost everyone skips, **give visitors a reason to leave their email**, because launch traffic is gone by the weekend.

These two Claude skills plan that launch week and build the page that keeps the visitors.

**[⬇️ Download the pack](https://github.com/shannonmcgivney/launch-week/releases/latest/download/Launch-Week-Pack-UNZIP-FIRST.zip)** (or grab just the 2 skill zips from the [latest release](https://github.com/shannonmcgivney/launch-week/releases/latest)).

Use this link, not GitHub's green Code button, which zips the whole repo instead of just the skill.

## What's inside

| Skill | What it does |
|---|---|
| `launch-week` | **Start here.** A readiness check, one ready-to-paste post per platform in that platform's own format, a Monday–Friday calendar, a reply-to-every-comment routine, tagged links so you know which site worked, and a week-1 review |
| `launch-capture` | Builds the page you link from your bio: a small free tool (a checker, quiz, generator or calculator) that shows a result right away, then offers to email it, with an unchecked opt-in box, a privacy link and an unsubscribe link |

## The five places

| # | Where | Why |
|---|---|---|
| 1 | **Peerlist Launchpad** | Launches go up Monday and stay up all week: 7 days of attention, not 1 |
| 2 | **Microlaunch** | Listed for about a month and ranked on leaderboards, so you get more than one shot at being seen |
| 3 | **Hacker News (Show HN)** | The spot for new projects. It has to be something people can try right now, and you answer every comment |
| 4 | **Product Hunt** | The big launch board. One good day brings early adopters |
| 5 | **A free tool on a page you own** | The other four are borrowed attention. This one keeps it: an email list you still have after launch week |

## Install

### Option A: Claude.ai or the Claude desktop app

> **Don't upload the pack zip itself.** Claude takes one skill per file, so uploading the whole pack shows "Zip cannot contain nested zip files." Unzip the pack first, then upload the 2 small zips inside.

1. **Unzip** the pack you downloaded (double-click it on a Mac; on Windows, right-click → *Extract All*).
2. Open the `claude-ai-uploads/` folder inside. It has 2 zips, one per skill.
3. In Claude, go to **Customize → Skills**, click **+ Add → Upload skill**.
4. Select both zips, then click **Upload**. If only one goes in at a time, repeat for the other.
5. Check **Customize → Skills → Yours**: you should see both, each switched on.
6. Start a new chat and type: **"Nobody is using my app. Plan my launch week."** and give it your app's link.

### Option B: Claude Code

```bash
cp -R skills/* ~/.claude/skills/
```

Or install the whole folder as a plugin (it already has `.claude-plugin/plugin.json`).

## How to use it

- **Plan the week:** "Plan a launch week for https://my-app.lovable.app. It helps small nonprofits find grants."
- **Just one post:** "Write my Show HN title and first comment."
- **The capture page:** "Build a free tool for my link in bio that collects emails."
- **Afterwards:** fill in the tracker in `launch-week/assets/launch-calendar.md` and ask "Run my week-1 review."

## Works well with

These are optional. The pack mentions them, but works without them.

- [Consent Before Tracking](https://github.com/shannonmcgivney/consent-before-tracking): check that nothing tracks your launch visitors before they click Accept.
- [Human](https://github.com/shannonmcgivney/human-writing): a final pass so your posts don't read like AI or like an ad.
- [Ad Launch Preflight](https://github.com/shannonmcgivney/ad-launch-preflight): if you later pay for ads.

## What it won't do

Claude drafts; you post. The skills never publish to Peerlist, Microlaunch, Hacker News or Product Hunt for you, and never send email to your list. Platform rules change, so check each site's current guidelines before you launch. Collecting emails comes with rules (CAN-SPAM in the US, GDPR in the EU, CASL in Canada): get clear opt-in and include an unsubscribe link. This isn't legal advice.

## Credit

Based on Dr. Erin Toussaint Jacques's (@dr.erinjacques) Instagram reel "Nobody using your app? Post it in these 5 first." Her fifth channel is ChatifyIT, a product from her own company; this pack teaches the idea behind it so you can use any tool. The skill text, templates and checklists are original material by McGivney Media.
