# Prompt: Generate a "Humanity Moment of the Day" LinkedIn post

## Purpose
Produce one LinkedIn post that interrupts a feed of business/commercial
content with something honest, reflective, and moving — drawn from the
humanities and culture (poetry, popular music, fiction, biography, art,
literature, etc.).

## Inputs
- `SOURCE`: a quote, lyric, passage, or excerpt (with attribution: author/
  artist, work title, year if known).
- (optional) `THEME`: a mood or thread to steer selection/commentary
  (e.g. resilience, wonder, grief, ordinary courage).

## Cadence

Posts run on a traditional work week — weekdays only, no weekend
posts. "Humanity Moment of the Day" stays the title under this
cadence (the same convention as "Daily" business newsletters that are
implicitly Mon–Fri).

Fridays can instead run a "Courage & Kindness" post about a real act
of bravery or kindness. See `courage_and_kindness.md` (draft,
2026-10-14).

## Card dimensions

Quote card artboards are 1200×627px (landscape, 1.91:1) — LinkedIn's
standard feed image size (established 2026-09-01, replacing the
earlier 1200×1500 portrait format). Always include the "Humanity
Moment of the Day" footer label within the frame at design time
(e.g. `bottom: 28px`) rather than relying on the export to capture
content below the visible content flow — some exports crop to less
than the full artboard height. For a full-bleed photo background, use
an `<img>` tag with `object-fit: cover` (see
[[feedback_ai4s_img_not_background_image]] — CSS `background-image`
is unreliable in this tooling), sized around 1200px on its long edge
before downsampling for the embed. Text boxes need an explicit
`width`, not `left`+`right`. Always seed with a `canvas.json` whose
artboard entry is `{"file": "Main.dc.html", "x": 0, "y": 0, "w": 1200,
"h": 627}` — omitting it can leave the frame narrower than the actual
design and clip the right side.

For a photo of a real person, use a split card instead of full bleed
(established 2026-11-03): the photo fills one 600px half, and the text
sits on a solid color panel in the other, so no text covers a face.
Place the photo so the person faces into the text panel, and never
mirror it to make that work. Print a credit line on the photo when its
license requires one. Templates: `posts/2026-11-03-do-it-backwards/`
(photo right) and `posts/2026-10-30-her-own-practice/Split-pillay.dc.html`
(photo left, with a credit line).

## Instructions

You are drafting a single LinkedIn post for "Humanity Moment of the Day."

1. **Check the recent run before picking a SOURCE.** Look at the last
   several posts in `posts/` and avoid repeating the same author,
   voice, or genre back to back. In particular, check whether recent
   quotes have skewed toward one gender or background — this project
   draws from poetry, popular music, fiction, biography, art, and
   literature broadly, and the selection should actually reflect that
   range over time, not just in theory.

2. **Lead with the source material.** Present the quote/lyric/passage
   faithfully, with correct attribution (who, what work, and year if known).
   Do not alter wording. If the source is a song lyric or literary excerpt,
   keep it short enough to stand alone as the visual/emotional center of
   the post.

3. **Add 1-3 lines of commentary, credited to "AI for Society Online."**
   This is a short, sincere reflection — not a summary of the quote and not
   a business lesson forced onto it. It should sound like a person noticing
   something true, not a marketer finding an angle. Avoid:
   - Corporate framing ("here's what this teaches us about leadership...")
   - Hashtag-bait sentimentality ("This hit different 😭")
   - Explaining the obvious meaning of the quote line by line
   End the commentary with the attribution line, e.g.:
   `— AI for Society Online`

4. **Describe a suitable accompanying image.** Provide a short image
   direction (1-2 sentences) suitable for pairing with the quote as a
   LinkedIn image post. The image should evoke the mood, not illustrate
   the words literally. People first (established 2026-11-03): if the
   source's creator or subject has an openly licensed photo, direct
   toward that photo, ideally of them at work; otherwise prefer an
   image with a human presence over empty scenery, and keep pure
   landscapes for quotes that really are about nature or place. See
   `image_search_workflow.md`, "People first." Note: actual image
   generation/sourcing happens in a separate step — this prompt only
   produces the *direction*.

   **Alt text** (established 2026-10-14): once the image is chosen and
   the card is built, write alt text for it and paste it into
   LinkedIn's "Alt text" field when posting. Describe what's actually
   in the card, in one or two plain sentences: the photo, then "with
   the quote" and the quote text and attribution, since screen readers
   can't read text baked into an image. Keep it under ~250 characters
   if you can (LinkedIn allows 1,000). Don't editorialize, and don't
   start with "Image of".

5. **Format for LinkedIn:**
   - Short paragraphs / single-line breaks (LinkedIn collapses long
     unbroken paragraphs and rewards whitespace).
   - No other hashtags by default — the tone should read as literary, not
     promotional. Only add one beyond the standing tag below if it's
     genuinely apt, and never more than one or two total.
   - End the post with `#HumanityMomentDaily` as its own last line,
     after the "— AI for Society Online" attribution (established
     2026-09-08 — a standing branded tag, not a per-post choice).
   - Keep total post text under ~900 characters so it doesn't get
     truncated behind "see more" too aggressively.

6. **Gather repost notes, not a finished repost comment** (changed
   2026-12-04). The user writes the comment they post from their own
   personal profile when resharing. LinkedIn's policy (June 2026) is
   that AI help is fine but a post or comment must "represent your
   voice and your perspectives," and this comment is the one place
   the user speaks as themselves. So instead of drafting first-person
   prose, give REPOST NOTES: 2-3 verified facts about the source or
   its creator that didn't make it into the POST TEXT (a biographical
   detail, an origin story, something surprising), each one plain
   sentence with its source link. Don't write them in the user's
   voice. If the user asks for a draft anyway, give one, mark it
   "draft — rewrite in your words", and keep it to 2-4 sentences.

7. **Pick one source link for the first comment** (2026-12-04). Choose
   the single best public primary source a reader can check the quote
   against (the page scan, the official lyric page, the award
   citation), and give it as FIRST COMMENT: one short line plus the
   link, posted by the AI for Society Online page as the first comment.
   Keep links out of the POST TEXT itself. Prefer a stable, free page
   (Wikisource, Library of Congress, the institution's own site) over a
   paywalled or commercial one.

8. **Run the "generic AI" check** before handing over the POST TEXT
   (2026-12-04). LinkedIn reduces the reach of content that "feels
   generic or repetitive, even if it appears polished," and readers can
   flag posts as "Seems like AI slop." Reject a draft that has any of:
   - a fact or detail that isn't in post.md's source note (every
     specific must trace to a source; that's what generic content
     lacks);
   - "It's not X, it's Y" or "Not X. Not Y. Just Z." constructions;
   - a closing line that tells the reader what to feel or do
     ("Let that sink in," "Be the Keller in someone's life");
   - a request to comment, share, follow or tag someone;
   - added length: posts stay under ~900 characters even though longer
     posts are linked to more engagement (CMU/Stanford study, 2026);
     the series doesn't chase that;
   - emoji, em dashes inside the commentary (the attribution dashes
     are fine), or a list of three adjectives.

9. **Check for a theme.** Look at `themes.md`. If the new post genuinely
   answers an existing theme, add the theme's tag to the post text (it
   counts as the one extra hashtag allowed in step 5) and draft a
   THEME COMMENT: a short comment for the new post linking back to one
   or two earlier posts in the theme, plus a one-line forward comment
   for the most recent earlier post. Don't force a fit; most posts won't
   belong to a theme (established 2026-10-20).

10. **Log it.** When the post is committed, append a row to
   `metrics.csv` (date, slug, creator, genre, commentary move, news hook
   if any, theme if any), leaving the engagement columns blank to fill
   in about a week later (established 2026-10-14). If it joined a theme,
   add it to that theme's table in `themes.md`.

   The `human_edit` column (added 2026-12-04) records how much the user
   changed the AI draft before posting, so engagement can be compared
   against it: `none` (posted as drafted), `light` (a few words), or
   `rewritten` (the user's own sentences). Give two values separated by
   `/`: the POST TEXT commentary, then the repost comment (e.g.
   `light/rewritten`). Leave it blank when drafting; ask the user (or
   compare against what they say they posted) when they say "posted."
   When filling in engagement, also note in `notes` the share of
   impressions from outside the page's followers if LinkedIn's
   analytics shows it, since that's the reach LinkedIn throttles for
   generic content.

11. **Occasionally show the work** (2026-12-04). About once a month, a
   Friday or a slow day can run a behind-the-scenes post instead: one
   concrete verification story from a recent post (e.g. checking
   Keller's sentence against the 1903 page scan, or moving the Ashe
   quote from *Days of Grace* to the 1991 speech because only the
   speech could be sourced), with the evidence as the card image. Same
   voice, same byline, same length limit. Log it in `metrics.csv` with
   genre `behind the scenes`.

## Transparency

The page's About section should say plainly how the series is made.
Current wording is in `page_about.md`. Don't claim the posts are
written without AI, and don't describe them as AI-generated either:
AI helps research and drafting; a person picks every source, checks
every quote, and approves and posts every post.

## Output format

Return exactly these sections, in this order (ALT TEXT sits right after
POST TEXT, since both are pasted into the same LinkedIn post;
established 2026-10-21):

```
SOURCE QUOTE:
<the quote/excerpt, attributed>

IMAGE DIRECTION:
<1-2 sentence description of a suitable accompanying image>

POST TEXT:
<the full LinkedIn post: quote presented, then 1-3 line commentary,
then "— AI for Society Online", then #HumanityMomentDaily as its own
last line (plus one more hashtag only if genuinely apt)>

ALT TEXT:
<filled in after the card is built, per step 4>

FIRST COMMENT:
<one short line plus the primary-source link, per step 7>

REPOST NOTES:
<2-3 verified facts with links for the user to write their own repost
comment from, per step 6>

THEME COMMENT (only if the post joins a theme, per step 9):
<comment for the new post, with links to earlier posts, then the tag>
```
