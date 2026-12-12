---
name: launch
description: Take a product launch from idea to post - a creative brief with one committed look and numbered beats grounded in real launch posts broken down with Anaella, a video plan beat by beat (hook, timings, on-screen text, type, colour, end card) or a breakdown of a video the user likes, and the caption written from how real launches in the field read. Use when someone is planning or making a launch, announcement, feature or funding post or video - a teaser, product film, demo, image, carousel, OG image or X header - and wants a brief, a concept, a creative direction, references or a mood board, a video storyboard, a caption, a launch tweet or a hook.
---

# Launch with Anaella

Read the `anaella` skill first. One skill, four phases: start, ground it in real references, the
direction (brief and video plan), the caption. Run the phases the user needs - a one-line idea
goes through all of them; "write my caption" starts at the caption with a quick reference pass.

`media.breakdown` is $0.10 a reference; a full run uses four to eight ($0.40 to $0.80). Say the
total before the first one.

## 1. Start

You need the product (what it is, who it's for), what is launching, and the facts the post may
state (names, numbers, dates, the link). Read their site (`web.page.read`) for the product's own
words and assets: logo, screenshots, UI, footage (their media library: `media.list`). Take the
format from what they say ("a launch video", "a carousel"); when the idea leaves the medium to
you, make it a video only when it holds a transformation or a demo - a number or a statement is
a still. If something is missing, ask in one message; if they'd rather you go ahead, say in one
line what you assumed. Never invent a fact (an investor, an amount, a customer): use a
`[placeholder]` and list the placeholders at the end. When their message and their site disagree
(a date, a name), go with the message and say so. Leave news they haven't announced out of the
post. Its colours and fonts win over a reference's palette and type.

## 2. Ground it in real references

If the idea names a style, a brand or a medium ("like Stripe", "clean and minimal",
"claymation"), say in a sentence what that word pictures: it fixes palette, type and material,
never layout, camera or the move. If the idea says nothing about the look, choose the most
striking look that could carry the subject, not the safest match.

Find five to eight candidates, best first, and stop early:

1. **Their own earlier launches**: `social.posts.list` / `social.post.get` (media links in
   `media`), and what did best from `post-outliers`. A product can post under its own name and
   its company's: check both if both are connected.
2. **Brands in their field or that they name**: a link the user gives, `web.search` with the
   brand and the format ("<brand> launch video", "<brand> carousel announcement", "<category>
   launch on X"), their Meta ads (`ads.competitors.list`, free, EU and UK, text only - bodies
   and opening lines, grouped in `hooks`), their site (`web.page.screenshot` with `url`) and
   link preview (`seo.page.audit` → `openGraph.image`).
3. **The format or look itself**: `web.search` for the treatment ("3D product reveal launch
   video", "minimal type-only announcement post").
4. **A posts.design gallery**, when the user connected it as an MCP server (`mcp.<server>.*` in
   `find`).

Pick three to five that fit the product and the format, preferring different brands and
treatments, and keep each only if it announces the same kind of thing for a similar customer -
not when it just shares a word. Never blend two aesthetics; if a second keeps winning, switch to
it wholesale. Run `media.breakdown` on the two or three strongest (a video link from TikTok,
Instagram, X or Facebook, a video or image file `url`, or a `mediaId`; with `caption` when you
have it and `for` set to what the user is making). It returns the hook, beats or layers, layout,
type, colour (hex palette), end card, moves to `borrow`, what to `avoid`, `captionFacts`, and
for video the timed beats with the stills each rests on. Save the ones worth keeping to their
library with `media.upload` (`url`) as a swipe file.

Rules that keep the grounding honest: base what you say on what the breakdown and you have seen;
never claim to have watched a video, cite a time no still shows, or describe a stretch its
`uncertainty` names. Cut times are exact (its `shots` and `cuts`); what happens inside a shot is
only as exact as its stills. YouTube links can't be downloaded: ask for the file. When nothing
close exists for part of the plan, say so rather than stretching a weak match.

## 3. The direction

Every reference feeds a beat; cut any reference that feeds none. About five seconds carries one
idea, so a longer video takes one more beat for each five seconds; the action fills each beat,
with under a second of end hold. Include a turn for a video: a reveal, a morph, a zoom out to a
larger whole, or one thing becoming another. If the idea already holds a transformation, that is
the turn: make it the biggest beat and add no second one.

For a video, pick a shape first:

| Shape | When | Runtime | Beats |
|---|---|---|---|
| Teaser | before launch, a reveal to come | 6-15 s | hook, one glimpse, date |
| Feature launch | one new thing | 15-30 s | hook, problem in one shot, the feature working, the result, end card |
| Product film | the whole product, a big launch | 30-60 s | hook, claim, three proofs, the turn, brand, end card |
| Demo | it's easier to show than say | 20-45 s | the outcome first, then the steps fast, then the outcome again |
| Raise or milestone | funding, a number | 10-20 s | the number big, who it's for, what's next, end card |

Under the shape's runtime, keep its beat order, compress it, and say so.

Write the hook, the caption and the script first, then the beats. Give three things:

1. **The brief, in a code block,** under about 150 words above its reference list: a first line
   naming the look; numbered beats, each the subject, its action and what it reveals or becomes,
   citing references inline (a1-a5 for stills, m1-m3 for motion); one line on camera and pace in
   plain words; aspect, length and background only where they aren't obvious. Describe the
   mechanism, not an adjective ("the old screen peels from a corner to show the new one
   underneath", not "a slick transition"). One hero element fills at least 40 % of the frame at
   its beat, and no text is smaller than 24 px at 1080p. For video, each beat adds its timing,
   any on-screen text, and what it is for (hook, proof, feature, call to action); the first
   second earns the second second. For a still, the beats are its layers in reading order.
2. **Type, colour, background and the end card:** the product name, the one line and where to
   go.
3. **Under the beats, each reference:** its job (look, palette, material, composition, detail or
   a move), the beat it feeds, what is taken ("m1 0.0-1.6 s, subject swapped for the
   dashboard") and its link. Outside the code block, up to three creative calls you made, each
   with the one alternative worth considering.

Check before showing: the hook lands in the first two seconds with the sound off; the moment
they'd keep if the film were half as long comes early and gets the most time; every word and
interface detail it depends on reads at phone feed size; the end card names the product, the
line and where to go. Style the product's real assets, never a drawn stand-in; if one is needed
and missing, say so in one line above the brief and name what to supply. Keep it original rather
than a copy of one reference, and say which ideas come from which reference plus what would read
as copying (the breakdown's `avoid`). List any fact you assumed for them to confirm.

Only "break down this video"? Run `media.breakdown` on it and give its direction (summary, hook,
beats with times, type, colour, end card, borrow, uncertainty) with its stills' links, then
offer to plan their own.

## 4. The caption

Learn from real captions first. **Their own voice**: `social.posts.list` (published posts) and
`social.post.get` for the full text; their best from `post-outliers`. **Launches that fit**:
`web.search` for launches of the same kind of thing ("<category> launch on X", "<competitor>
introducing", "<feature> now available"), and read the posts it finds (`web.page.read`; X and
LinkedIn often refuse automated readers, so the snippets and the brand's own blog or changelog
may be all you get). Keep a caption only when it announces the same kind of thing for a similar
customer. Aim for five to ten.

Measure each caption: `media.breakdown` returns `captionFacts` when you pass `caption`, or
count yourself (characters, lines, first line, hashtags, mentions, emoji). Across the captions
that fit, say the length (typical characters and lines, and the range - "most are 120-220
characters over two to four lines"), what the first lines do (name the product, state the
outcome, a number, a question, "Introducing") with two or three real examples quoted with their
brand, and how many tag someone or use emoji or hashtags. With fewer than five that fit, say so
first and describe them one by one rather than calling it a pattern. A caption that stops
mid-sentence was cut off: leave it out of the length. Don't rank captions by views or claim a
pattern performs better, except the user's own posts against their own baseline.

When they gave a draft, start there: check it against the pattern (first line, length, line
breaks, emoji, hashtags, mentions) and list the smallest edits. Otherwise give three captions,
each with a different kind of first line, in their voice (their earlier posts, else their own
site copy) and never reusing a reference's wording. Mark each as a draft with its character
count, not counting the link; keep it within the pattern's length and the network's limit (X
280, LinkedIn 3,000, Instagram 2,200, Threads 500, Bluesky 300), and say which reference it
borrows its shape from. Match the tense to the date ("coming" before launch, "now live" after),
and recommend one of the three in a line. Cite each reference you quote or borrow a shape from
with its link.

## Next

- A still: `poster-design`, `og-image` or `x-header`.
- Make the film: `motion-video` renders it from the plan; `content-to-video` for a narrated
  video over footage.
- Post it: `social-publish` (preview first, publish only after a yes).

## Notes

- Adapts posts.design's launch-brief, launch-references, launch-video-direction and launch-copy
  skills (MIT, see THIRD_PARTY_NOTICES.md); launch-brief also carries Stewdio's blank-page skill
  (MIT), which posts.design adapted.
