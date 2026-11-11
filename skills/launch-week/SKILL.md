---
name: launch-week
description: Plans and runs a free launch week for a new app, tool, course or side product so it gets its first users - the five-channel stack from the "nobody using your app?" reel (Peerlist Launchpad on Monday, Microlaunch for a month of rankings, Show HN on Hacker News, Product Hunt, and an owned email-capture page so the traffic doesn't vanish when the week ends). Produces a day-by-day launch calendar, a ready-to-paste post for each platform in its own format, a comment-reply rota, and a tracker. Use when someone says "nobody is using my app", "how do I launch this", "where should I post my app", "get my first users", "launch week", "Product Hunt", "Show HN", "Peerlist", "Microlaunch", or has just finished building an app with Lovable, Bolt, v0, Replit or Claude Code and wants people on it. Pairs with launch-capture (the email-capture page) and, for paid ads, ad-launch-preflight.
---

# Launch week: five places, one week, keep what you get

**Why (teach it this way):** a finished app with no users is a distribution problem, not a product problem. Posting "everywhere" spreads you thin and gets one day of attention per post. Pick a few places where people *go looking* for new products, choose the ones whose format keeps you visible longer than a day, show up in the comments, and, most important, give every visitor a reason to leave their email, because launch traffic spikes on day one and is gone by the weekend.

Source: Dr. Erin Toussaint Jacques, reel "Nobody using your app? Post it in these 5 first" (instagram.com/reels/DfQ0LYlxAxF). Her fifth channel is ChatifyIT, a product from her own company; this skill teaches the *idea* (a free tool on a page you own that collects emails) and lets you build it however fits, see `launch-capture`.

## The five channels

| # | Channel | Why it's on the list | Rules that matter | Shape of the post |
|---|---|---|---|---|
| 1 | **Peerlist Launchpad** (peerlist.io) | Launches go up Monday and stay up all week: 7 days of attention, not 1 | Verified profile needed; project details 100% complete or the launch fails; schedule ahead if you'll miss Monday; staff picks set Tuesday | Name, one-line tagline, 3-5 screenshots, short "why I built it", link |
| 2 | **Microlaunch** (microlaunch.net) | Products stay listed about 30 days and rank on leaderboards (daily/weekly/monthly), so several chances to be seen | Free regular plan; paid "Pro"/skip-queue options exist, not needed to start | Tagline, problem → solution, screenshots, maker comment |
| 3 | **Hacker News: Show HN** (news.ycombinator.com/submit) | HN's own spot for new projects, a technical audience that gives blunt, useful feedback | Must be something people can **try now**: no sign-up wall, landing page or waitlist alone. Title starts `Show HN:`, plain and factual, no hype or exclamation marks. Never ask anyone to upvote. Answer **every** comment, politely, especially criticism | Title `Show HN: <Name> – <what it does, plainly>`, then a first comment: who you are, why you built it, how it works, what's rough, what feedback you want |
| 4 | **Product Hunt** (producthunt.com) | The big general launch board; a good day sends a burst of early adopters | The day runs from 12:01 am Pacific; launch early in that day. Prepare gallery, maker comment and first-hour replies ahead. Asking for upvotes violates their rules; ask people to "check it out and leave feedback" | Tagline (60 chars), description, gallery, maker's first comment, topics |
| 5 | **Owned capture page** linked from every bio | The other four are rented attention; this is the one that keeps paying. Every visitor who uses a free tool leaves an email, so when launch week ends you still have them | Consent-safe (see `consent-preflight`), honest about what they'll get, unsubscribe link | Built with `launch-capture` (in this pack) |

Order: build #5 **first** (it's the one everyone skips), then point #1-4 at it as well as at the app.

## How to run it

1. **Readiness check (stop and fix if any fail):**
   - Can a stranger try it in under 60 seconds, without a sales call? (Required for Show HN; a demo account or guest mode counts.)
   - Does the app or capture page pass `consent-preflight`? Launch traffic is exactly when a pre-consent pixel turns into a problem.
   - Is the capture page live and linked from LinkedIn, Instagram and X bios? (`launch-capture`)
   - Are there 3-5 real screenshots or a 30-60 s demo clip? (Real screenshots beat mockups.)
2. **Write the five posts** from one source: ask for (or read from the repo/README) the name, one-sentence what-it-does, who it's for, the problem story (why you built it), what's rough, and the capture offer. Then write each channel's post in its own shape (table above). Read every post out loud before it goes out and cut anything that sounds like an ad (the `human` skill does this pass if you have it). Don't reuse the same text across channels; HN in particular reads marketing copy as a red flag.
3. **Build the calendar** with `assets/launch-calendar.md`. Default week:
   - **Before (Thu-Sun):** capture page live, bios updated, screenshots made, Peerlist + Product Hunt drafts saved, Microlaunch submitted (it may queue).
   - **Mon:** Peerlist Launchpad goes live (window opens 00:00 UTC). Tell your own list/network it's out (no vote-begging).
   - **Tue:** Show HN, morning US Eastern on a weekday. Clear the next 3 hours for replies.
   - **Wed or Thu:** Product Hunt, 12:01 am PT. First-hour maker comment, reply all day.
   - **Fri:** LinkedIn post on what you learned this week (what surprised you, what users asked for), pointing to the capture page.
   - **Next Mon:** week-1 review (tracker below); Microlaunch keeps running all month.
4. **Comment rota:** reply to every comment on every platform within a few hours, the same day at the latest. Thank, answer, and when someone finds a bug, fix it and reply "fixed, thanks", which is the best proof a launch can show. Log each piece of feedback in the tracker as a fix, an idea, or a no.
5. **Track it** in `assets/launch-calendar.md`: visitors, sign-ups/emails, and top feedback per channel. Use UTM tags on every link (`?utm_source=peerlist&utm_medium=launch&utm_campaign=<name>-launch`) so you know which channel worked. UTMs are fine; any analytics that read them still wait for consent.
6. **Week-1 review:** which channel brought people who *stayed* (used it twice, or gave an email), not just clicks. Next launch, put more into that one. Send the first email to the captured list within 7 days, while they remember you.

## Output

Give the user one document with:
1. Readiness check: pass/fail per item, with fixes.
2. The five posts, ready to paste, each labelled with channel and character counts where limits apply.
3. The filled launch calendar with dates.
4. The comment-reply rules (short) and the week-1 review questions.

Don't post anything yourself. Publishing to these sites is the user's action; Claude drafts.

## For students

Teach it as: **"Don't post everywhere. Post where people look for new things, stay there for the week, answer everyone, and keep their email."** Exercise: take the app you built this week, fill in the readiness check, and write just the Show HN title and first comment. If you can't write a plain, honest Show HN post, the app isn't ready to launch yet.
