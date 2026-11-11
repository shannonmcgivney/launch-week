---
name: launch-capture
description: Builds the owned email-capture page that keeps launch traffic after the spike ends - a small, genuinely useful free tool (generator, checker, calculator, quiz, mini-guide) on a page you own, linked from your LinkedIn/Instagram/X bio, where using the tool gives the visitor a result and, with clear opt-in, joins your list. Picks the tool idea from the product, writes the page copy, builds it (Lovable prompt, plain HTML or inside the existing app), wires the email list, and checks consent. Use when someone says "link in bio", "lead magnet", "capture emails", "build my list", "free tool", "keep launch traffic", "ChatifyIT", "people visit but leave", or as step 5 of launch-week, even if they don't say "lead magnet".
---

# Launch capture: a free tool that keeps the visitors

**Why (teach it this way):** launch platforms send traffic in a spike: big on day one, close to nothing by the weekend. If all you have is a link to your app, most of those people are gone forever. A free tool on a page you own turns a passing visitor into someone you can email next week. A tool beats a PDF because people use it right away and get a result, so the email feels like a fair trade, not a toll.

Source: the "Nobody using your app?" reel by Dr. Erin Toussaint Jacques (instagram.com/reels/DfQ0LYlxAxF). She recommends ChatifyIT, a product from her own company, for this; it's one option. The lesson is the pattern, and you can build the page yourself.

## 1. Pick the tool (15 minutes)

A good free tool: takes one input, gives one useful result in under a minute, and sits right next to what the paid product does. Offer three ideas, recommend one.

| Product | Free tool idea |
|---|---|
| Grant finder | "Grant fit check": describe your org in 2 lines, get the 3 grant types to look at and one to skip |
| Training program or course | "Which skill first?" quiz for a job role → a 3-step starter plan |
| AI writing assistant | "Rewrite my work email" or "turn my task into a prompt" mini-tool |
| Any app | Name generator, readiness score, cost calculator, checklist grader |

If the tool needs Claude, keep it cheap (Haiku, short output, rate-limited per visitor) and put the API key server-side only.

## 2. Decide what happens to the email

Show the result **on screen first**, then offer "email me this + tips" with an opt-in checkbox that is **unchecked** by default, or a clearly labelled "Send it to my inbox" button. Don't hold the result hostage behind an email unless the user chooses that; if they do, say plainly next to the field what they'll receive and how often.

Every capture page needs:
- One line saying what they'll get and how often ("one email a week about grants, unsubscribe anytime").
- A link to the privacy notice.
- An unsubscribe link in every email (CAN-SPAM; GDPR/CASL if you have visitors from those places).
- Double opt-in if the email platform supports it (fewer fake addresses, clearer consent).
- No email or name sent to ad pixels or analytics.

## 3. Build it

Pick the lightest route that works:
- **Inside the existing app:** a public `/free-tool` route with no login. Best when the tool reuses app logic.
- **Lovable:** generate a build prompt containing the tool spec, the copy, the opt-in rules above, and "no tracking pixels, analytics, or third-party scripts load until the user clicks Accept on the cookie banner."
- **Plain HTML page** on an existing site (a course platform's custom HTML block, GitHub Pages, Netlify).

Store emails in the email tool the user already has (Mailchimp, ConvertKit/Kit, Beehiiv, etc.); otherwise a Supabase table `leads(email, source, consent_text, consented_at, utm_source)` so consent is provable later. Record `utm_source` so `launch-week` can tell which channel each email came from.

Page shape (top to bottom): headline that names the result → the tool → the result → opt-in → one line about who made it and the paid product → footer with privacy link. Keep the copy plain and specific; the `human` skill helps if you have it. Use the product's own brand colors and fonts.

## 4. Check before linking it anywhere

- Open the live URL in a fresh private window: nothing tracks the visitor before they accept cookies (the `consent-preflight` skill checks this).
- Submit a test email yourself: did the result show, did the email arrive, does unsubscribe work, is the row in the list with source and consent text?
- Try it on a phone; most bio-link traffic is mobile.

## 5. Link it from every bio

LinkedIn (Featured section + contact info website), Instagram link in bio, X bio, and the maker comment on every launch post. Use a short, memorable URL.

## Output

1. The chosen tool with a one-paragraph spec (input, result, cost per use if AI).
2. Page copy.
3. The build: code in the repo, or a ready-to-paste Lovable prompt.
4. Test results from step 4.
5. The first follow-up email draft (sent within 7 days of sign-up), never sent by Claude.

## For students

**"Rented attention leaves. Owned attention stays."** Your launch posts borrow someone else's audience for a week; your list is yours. Exercise: name one free tool your app could offer in one sentence: "Type ___, get ___." If you can't fill in both blanks, the tool is too big.
