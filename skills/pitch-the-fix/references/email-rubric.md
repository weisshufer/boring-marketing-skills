# The email rubric, two calibrated emails, and the sending rules

Load before the first score of a session. Uncalibrated scoring drifts generous. Scores are an internal check: the user sees the passing email, never the scores or this rubric.

## Five dimensions, 1 to 5 each

| Dimension | 5 looks like | 1 looks like |
|---|---|---|
| Specific | Their business, their page, their words quoted | Could be sent to any business in the trade |
| Evidence | A stranger could re-check it in a minute (the ad text, the page, the date) | A claim with nothing behind it ("your SEO needs work") |
| One thing | One problem and one fix | A list of problems, or a menu of services |
| Proof | Says how both of you will know it worked, with a number they already trust | No way to tell if it worked, or a promise of results |
| Plain | Under ~120 words, no jargon, no "AI", sounds like one person writing to another | Agency copy, buzzwords, long paragraphs |

Ship at 21 of 25 with nothing under 4. Honesty and compliance are pass or fail (below), not a score.

## A weak email, 6 of 25: don't send

```
Subject: Quick question

Hi there,

I hope this email finds you well! I'm reaching out because I help home
service businesses like yours leverage AI-powered marketing to generate
more leads and grow revenue. After reviewing your online presence, I
noticed several opportunities for improvement in your SEO, website design,
Google Business Profile and social media.

Our proven system has helped clients achieve up to 300% more leads. Would
you be open to a 30-minute strategy call next week to discuss?
```

Specific 1 (fits any business), evidence 1 ("several opportunities", none named), one thing 1 (four areas), proof 1 ("up to 300%" is a promise with nothing behind it, and likely a borrowed number), plain 2 (filler opener, "leverage", "AI-powered"). Total 6 of 25. The subject line is the classic bait, and the ask is a half-hour meeting with a stranger.

## A strong email, 23 of 25: send

The Hartline Plumbing sample in SKILL.md, Phase 4 (a sample business; the ad text is invented).

Specific 5 (their ad, their page, their promise quoted), evidence 5 (the ad text and the page are both re-checkable), one thing 5 (one page, one fix), proof 4 (calls from the page before and after; a 5 would name where the count comes from, such as the tracking number already on the site), plain 4 (about 100 words; "the way a customer would" earns its place, though line 1 could be shorter). Total 23 of 25. Ship.

What separates them is not writing skill. It is one real observation, their own words, and a fix small enough to picture.

## Subject lines

Good: their thing in two to five words, lower case is fine. `your 24/7 ad` · `the call button on your site` · `last month's reviews`.
Bad: "Quick question", "Partnership opportunity", their name and an emoji, "Re:" on a first email, anything in all capitals.

## Sending rules (DACH)

The US CAN-SPAM rules do not apply to recipients in Germany, Austria or Switzerland. The DACH rules are stricter, and they change the first step. Load `dach-outreach-rules.md` first.

1. **No cold email, and no pitching LinkedIn or XING message, to a company in Germany or Austria.** A prospect must agree in advance. One unwanted email can already lead to a cease-and-desist letter (Abmahnung) with costs.
2. **The first contact is a letter, a visit, or (Germany, Switzerland) a call with a written reason.** The rubric below scores the *content* of that first contact in the same five dimensions. A letter and a call script are scored like an email.
3. **An email is allowed after the owner agrees.** Record the date, the channel and the words of the agreement in the pitch file. Then this rubric applies to the email as written.
4. The sender is named with a real postal address, and the text makes clear it is a pitch.
5. Opt-out and objection are honored the same day. The business goes on the do-not-contact list.
6. If someone sends for you, you are still responsible.

Rows 1 to 3 are hard rules. Rows 4 to 6 are the floor for every channel.

## Delivery, kept small

- Letters: a real envelope with a printed address, a signature by hand. A window envelope with a company-style label reads as mass mail.
- Email after consent: send from a real inbox with a real signature, SPF, DKIM and DMARC set up before the first send. No tracking pixels or link tracking in the first email.
