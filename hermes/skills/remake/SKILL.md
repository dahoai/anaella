---
name: remake
description: Remake a launch film the user likes, shot by shot, for their own product - its scenes, layout, motion and timing, with their words, logo, colours and fonts - by breaking the reference down with Anaella and rendering a new motion video, or, when the reference mixes filmed shots, people talking and graphics, by making each shot with the Anaella tool that fits and joining them. Also rebuilds the user's own video as an editable film (new words, colours, size or language). Use when someone wants a launch video "like this one", "in the style of" a brand's film, or asks to remake, recreate or closely copy a launch film, product film or teaser for their product, or to rebuild their own video. To plan from several references instead, use launch-video-direction.
---

# Remake with Anaella

Read the `anaella` skill and the `motion-video` skill first: the film is built and rendered with
`video.motion.*` exactly as there, and its hard rules hold (their assets untouched, honest
claims, words in `data`, nothing from the network). This skill decides what the film shows.
Spend: `media.breakdown` $0.10, each `video.motion.check` $0.01, the render $0.10. A film with
filmed or talking shots costs more (AI clips, talking video, voice): add it up from
**Shot tools** below and say it first.

## 1. The brief

You need, in one message if anything is missing:

- **The film.** A TikTok, Instagram, X or Facebook link, or the video file (`media.upload`).
  YouTube links can't be downloaded: ask for the file.
- **The product, in facts.** What it does and for whom, and the numbers or claims they want in
  the film. Use only these: a remake copies the reference's shots, never its claims.
- **The brand.** Name, logo (SVG or a large PNG), colours, product shots and screenshots, through
  `video.motion.assets` as in `motion-video`.
- **How close.** By default every scene, its layout, moves and timing; they may ask for less
  ("just the pacing", "its opening only") or another length. Say in one line what you will keep.

**Someone else's film** gets remade for the user's product: its structure and moves, never its
logo, words, footage, images, music or characters. **The user's own film** (they made it or own
the rights) can be rebuilt as close as the engine allows, with their own assets, so they can change
its words, colours, format or language later with `video.motion.variants`.

## 2. Study the reference

`media.breakdown` on the film, with `for` set to "a remake for <product>". Read its `beats`
(each with its start, end, what is on screen, the on-screen words and the stills it rests on),
`hook`, `type`, `colour`, `endCard` and `uncertainty`, and look at the `stills` (download their
links if your tools show images). Cut times are exact (its `shots` and `cuts`); times inside a
shot are only as exact as its stills: for a move you need more exactly, `media.video.frames` with up to 10 `timestamps` around it ($0.01) gives
stills there.

Write a beat list before any code: one row for every change you can see (a card or label
changing, a line appearing or being typed, a move starting or settling, a cut), with its time,
what is on screen and where, and what it becomes for the product. Count what fills the frame
(cards, lines, list items) and keep those counts. Note what each beat ends on.

Then **how each shot is made**: for every shot in `shots`, say what kind it is from its stills
(graphics: type, cards, screens, logo; a person talking to camera; filmed action without talking;
a still photo with a move) and which tool makes it (**Shot tools** below). All graphics is
one motion film, as below. Anything else is a mixed film: read that reference before step 3.

Then the **meaning pass**, row by row: would this make sense to someone who knows the product? A
copied move that means nothing for it goes or changes: a cursor clicking something nobody would
click, the product speaking or acting where it never does, a feature, number or screen it
doesn't have. Show the user the beat list and carry on unless they change it.

## 3. Build

**A mixed film** (filmed or talking shots): make each run of graphics shots as one motion film
(the rest of this step), every other shot with its tool, then join them in order as **Shot tools** below says. Each clip lasts as long as its shot in the reference. The user's
own footage beats a generated clip; ask once if they have some.

Follow `motion-video` from step 2 (assets) to the render, with these changes:

- **Format and length from the reference**: its shape (vertical, landscape, square, portrait)
  and its length rounded to 15, 20 or 30 s (say so when it changes; keep the beat order and
  compress or stretch the holds evenly).
- **Its timing, beat for beat**: every beat starts where the reference's does (scaled to the
  length), on the beat grid. Write lines to fit the reference's holds (about three words a
  second): shorten the words rather than hold them longer.
- **Its look in their brand**: the reference's layout, type traits (`type`: weight, case, size as
  a share of the frame) and colour roles, filled with their palette and the engine's fonts. The
  style closest to the reference (studio, premium, bold, tech) is the starting point.
- **Readable**: at most about 6 words on screen at once, nothing a viewer must read under 45 px
  at 1080 wide.

## 4. Compare and fix

`video.motion.check` with `at` set to the reference's key beat times: put each of your frames
beside the reference still of the same moment. Go down the beat list: does each beat start at its
time, end in the same state, with the same layout, sizes, positions, counts and move? List every
beat that is early, late, missing or extra, fix it, run the meaning pass again on what you see,
and check once more. Two rounds is the norm. Then storyboard approval and the render, as in
`motion-video`.

## Hand over

The film beside the reference's length, the beats you changed and why (meaning, readability,
length), and anything you assumed about the product for them to confirm. Name the reference with
its link. Never claim to have watched the reference: you read its stills. Post only after a yes
on the exact video and text (`social-publish`).

## Notes

- Adapted from posts.design's remake and rebuild skills (MIT, see THIRD_PARTY_NOTICES.md),
  built on Anaella's motion engine instead of HyperFrames.

## Shot tools

Use this when the reference mixes kinds of shots, for example filmed footage plus product screens, or a person talking plus title cards. Pick one tool per shot from the table. A film made only of graphics (type, screens, cards, logos) stays a single `video.motion` film, as in the main skill.

| The shot in the reference | Make it with | What it can do | Cost |
|---|---|---|---|
| Type, cards, screenshots in a device, logo, end card, any motion graphics | `video.motion.render` (a run of such shots is one film) | Exact layout, timing and moves; the brand's assets; 15, 20 or 30 s; every format | $0.10 a film, $0.01 a check |
| A person talking to camera (UGC, founder, presenter) | `media.video.talking` | One face from a photo, lips matched to the speech; up to 30 s; shape follows the photo | about $0.065 a second (turbo), $0.13 (standard) |
| Filmed action or a scene with no talking (hands at work, a street, a product in use, b-roll) | The user's own footage if they have it. Otherwise `media.video.generate` from a `prompt`, or from a start frame (`imageMediaId`) | AI clip up to 8 s, 9:16 or 16:9; the model may round the length | about $0.05 to $0.25 a second |
| A still photo with a slow move (zoom, pan) | `media.video.from_image` | Ken Burns move over one image, 1 to 60 s, any shape; no AI | $0.02 |
| A picture the user doesn't have (a scene, a product in a setting) | `media.image.generate`, then `media.video.from_image` or `media.video.generate` with it as the start frame | | $0.01 to $0.10 an image |
| The voice-over | `media.audio.speech` (a stock voice), or `media.audio.clone` with the user's saved voice | Word timings for captions | $0.01 per 1,000 characters; clone $0.25 up to 1,000 |
| The music bed | `media.music.generate` (a new piece) or the library (`media.music.list`, `media.video.audio.add` with a mood) | Never the reference's music | $0.06 a clip, $0.12 a song; library $0.02 |
| The sound of the user's own film (keep its music, replace the voice; or the opposite) | `media.audio.stems` on their film, then use the `music` or `vocals` stem | Only for a film the user owns | $0.10 |
| Captions burned in | `media.video.captions.add` on the finished film | Styles, position, transcript and SRT | $0.10 |

## Putting a mixed film together

1. Make the shots in the reference's order. Each run of graphics shots in a row is one motion film. Every other shot is its own clip, at the reference's length for that shot (`shots` in `media.breakdown` gives exact cut times).
2. Keep one shape for everything: the reference's shape, or the one the user picked. A talking video takes its shape from the photo, so crop the photo to that shape first.
3. Join the clips with `media.video.merge` ($0.01), up to 10 clips in order. Use `transition: none` for the reference's hard cuts. Use `fade` or `dissolve` only where the reference fades.
4. Lay the sound in the same `media.video.merge` call: `audioId` with the voice-over or the music. `audioMode: replace` drops the clips' own sound; `mix` keeps it under the track. To have both a voice-over and music, merge with the voice first, then `media.video.audio.add` with the music, so it sits quietly under the voice.
5. Add captions last (`media.video.captions.add`) if the reference has them.

## Limits to say before you start

- **AI clips:** at most 8 s each, and only 9:16 or 16:9. A longer filmed shot is two clips joined with a hard cut, or a shorter shot. A 1:1 or 4:5 film uses `media.video.from_image` or motion for those shots instead.
- **Talking video:** at most 30 s of speech per clip, one face, from a photo of someone who agreed or a generated person. A generated person is never presented as a real customer.
- **Labels:** AI-generated clips in a film posted to YouTube or TikTok mean the post gets `aiGenerated: true` (see `social-publish`).
- **Spend:** a mixed film costs far more than a motion-only one. Add up the clips (for example 3 AI clips of 5 s at up to $0.25 a second is up to $3.75) and say the total before making anything.
