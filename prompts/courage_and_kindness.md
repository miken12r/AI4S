# Prompt: Friday "Courage & Kindness" post (draft)

## Purpose
A weekly variant of "Humanity Moment of the Day" (Fridays): instead of a
quote from the humanities, the center of the post is a **real act of
bravery or kindness** from history or the news. The tone, voice, card
format and "AI for Society Online" byline stay the same as
`generate_post.md`. Only the source material changes.

Status: draft (2026-10-14). First used 2026-10-16
(`posts/2026-10-16-syndrome-k`, the Fatebenefratelli hospital in Rome).
Revise after the first few runs.

Notes from the first run:
- Footer on the card reads "Courage & Kindness · Humanity Moment of the
  Day" so the Friday post is marked but stays in the series.
- Yad Vashem's Righteous database (collections.yadvashem.org) renders
  with JavaScript, so WebFetch returns an error; read it in a Chrome tab.
- Pairing worked: the Righteous medal's own inscription (Mishnah,
  Sanhedrin 4:5) carried the card, with the story in the post text.

## Where to find stories

Prefer sources that have already verified the facts:

- **Carnegie Hero Fund** (carnegiehero.org): investigated, documented
  awards for civilian heroism, announced several times a year.
- **Yad Vashem, Righteous Among the Nations**: people who risked their
  lives to save Jews during the Holocaust, each case formally
  researched.
- **Nobel Peace Prize laureates**, **Profile in Courage Award**
  recipients, and similar honors with a public citation.
- **Anniversaries** of well-documented acts (e.g. Chiune Sugihara's
  visas, July–August 1940; Rosa Parks, Dec 1, 1955). Check what falls on
  or near the posting date first.
- **Solutions journalism** (e.g. Reasons to be Cheerful) for recent,
  reported stories.

Avoid viral clips, "heartwarming" aggregator accounts, and anything with
only one secondhand source. Those are where hoaxes and garbled details
live.

## Rules

1. **Public record only.** Feature people whose act is already part of
   the public record: honorees, historical figures, or people named in
   reporting where they took part willingly. Never build a post around a
   private person's viral moment, a minor who isn't named in an official
   citation, or anyone who appears to want privacy.
2. **One primary source per fact.** Every factual claim in the post
   (names, ages, places, what happened) must trace to the award
   citation, the institution's own record, or original reporting.
   Record those links in `post.md`'s source note.
3. **Handle death with care.** Many Carnegie medals are posthumous.
   It's fine to feature them, but state plainly that the person died.
   Never frame a death as "inspiring," and never use a grieving family's
   words beyond what they made public.
4. **No business lesson.** Same rule as the daily posts: don't turn
   courage into "what this teaches us about leadership."
5. **Let the act carry the post.** Describe what the person did
   concretely and briefly; skip the adjectives ("heroic," "incredible").
   Specifics are more moving than praise.

## Optional pairing

If a line from literature, music or art genuinely fits the act, the
card can carry that line (attributed as usual), with the story in the
post text. This keeps the Friday post visibly part of the same series.
Don't force it: a story with no fitting quote can carry the card on its
own, with a short factual headline instead of a quote.

## Output format

```
STORY:
<who, what, where, when: 2-3 plain sentences, with primary source links>

CARD TEXT:
<either a paired quote with attribution, or a one-line factual headline>

IMAGE DIRECTION:
<as in generate_post.md, people first (2026-11-03): prefer a photo of
the person who acted, if it's public domain or openly licensed (e.g. a
Nobel laureate or historical figure; use a split card, with credit if
required). Otherwise evoke the mood, ideally with a human presence. Never
a photo of a private individual, a minor, or anyone named only in
passing>

POST TEXT:
<the story in 2-4 short lines, then 1-2 lines of commentary, then
"— AI for Society Online", then #HumanityMomentDaily>

ALT TEXT:
<per generate_post.md step 4>

FIRST COMMENT:
<one short line plus the award citation or primary record link, per
generate_post.md step 7>

REPOST NOTES:
<2-3 verified facts with links for the user to write their own repost
comment from, per generate_post.md step 6>
```

Run the "generic AI" check in generate_post.md step 8 on the POST TEXT
too. It matters even more here: a story post that reads as generic
inspiration is exactly what LinkedIn's "Seems like AI slop" flag is for.
