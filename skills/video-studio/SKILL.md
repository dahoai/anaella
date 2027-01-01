---
name: video-studio
description: "Make and edit videos with Anaella: reels from job photos, self-install or before-and-after animations, narrated videos from an article or script, shorts from long recordings, talking-head clips, captions, hooks, voice-overs, music, sound effects and transcripts. Use for Video Studio, content to video, repurposing an article, podcast, document or video into posts, reels, TikToks or Shorts; animating photos; adding text, subtitles, a logo or sound; trimming, merging, converting, removing silences or backgrounds; cloning a consenting voice; separating vocals and music; downloading owned social videos; reading documents; or editing, cleaning up and geotagging images."
---

# Video Studio with Anaella

Read the `anaella` skill first. These tools need no connected account; prices are per call
and `explain` gives the exact one. Every file they make lands in the media library as a
resource whose `id` goes straight into `social.post.create`.

## Text from anything

- **Article, video page or text → posts**: `content.repurpose` with one of `url`, `text` or
  `mediaId`, and the `platforms` (x, linkedin, instagram, threads, newsletter, blog…). It
  returns `ideas` and per platform `text` (plus `items` for a thread or carousel). $0.05.
- **Audio or video → text**: `media.transcribe` with a file or a TikTok / Instagram / X /
  Facebook link (`srt: true` for subtitles). Free.
- **YouTube → text**: `youtube.transcript.get` (uses the video's captions; usually free, $0.005 when YouTube
  turns the first source away and a second one fetches them).
- **PDF (scanned too), Word, slides, spreadsheet, a photo or screenshot of text, a web page →
  markdown**: `document.to_markdown` with a `url`, a `mediaId` or a local file as base64
  `data` + `name`; `language` helps OCR read a scan that isn't in English or French (free).

## Media

- **A short video**: `media.video.create`, narrated with burnt-in captions (`language`,
  `voice`, `orientation`, `captionStyle`). About 1.5 minutes. Pick the `style`:
  - `footage` (default): `topic` or `script` over stock footage. $0.30 up to 60 s, $0.60 above.
  - `captioned`: a `script` (or the user's own voice-over, `audioId`) over one image or video
    of theirs (`backgroundId`).
  - `story`: a `script` told with karaoke captions over a background (`backgroundId`, or one
    generated from `backgroundPrompt`); `narratorImageId` and `narratorName` add a presenter.
  - `scenes`: 2-30 `scenes` (`text` + `mediaId` or `imagePrompt`), each line over its own image
    or video: the user's product shots, or generated images.
  captioned, story and scenes: $0.10 up to 60 s, $0.20 above. They take a caption `font`
  (`media.fonts.list`), and can be read by the user's cloned voice (`voiceId`) or the
  expressive `voice: chatterbox` (23 languages, set `language`; adds `media.audio.clone`'s price). Show the user the
  script first.
- **A motion-graphics video** (a launch, a promo, an ad from their logo, product photos and
  screenshots, with an original soundtrack, no narration): the `motion-video` skill.
- **Shorts from a long video** (a podcast, a webinar, a talk): `media.video.shorts` finds the
  `count` best self-contained moments, crops them to 9:16 and captions them; `instructions`
  steers the choice ("the pricing advice"). Each comes with a `title`, `hook` and `score`. Show
  the user the picks; `cut: false` returns only the picks, cheaper. $0.01 a minute of video plus
  $0.04 a short. Not for YouTube links: ask for the file. `captionStyle` also takes the animated
  Video library looks (`gold_word`, `mint_pill`...) at the same price, with `highlightColor` for the
  user's brand colour. Tell the user when a short came back in the plain look instead, or with no
  captions (its `captionStyle` says `bounce` or `none`): for example over 90 seconds, or in a language
  those looks can't write. For `none`, run `media.video.captions.add` on it.
- **A photo into a video**: `media.video.from_image` (slow zoom or pan, `duration`, `aspect`,
  optional `music` mood or own audio). Free. Several joined with `media.video.merge` make a
  slideshow.
- **A new AI clip** (a scene that doesn't exist yet, or a photo brought to life with real
  motion): `media.video.generate` from a `prompt` (what happens, the camera, the style), with an
  optional start frame (`imageMediaId` / `imageUrl`), `duration` up to 8 s, `aspect` 9:16 or 16:9.
  An optional end frame (`endImageMediaId` / `endImageUrl`) requires a start frame and a
  configured model that supports both; inspect the result because matching is not guaranteed.
  Cost = configured model cost per second × supported duration + 30%, minimum $0.05, maximum
  $2 per clip. Each clip needs a $2 wallet hold; unused funds are released. Takes a minute or more. Show the user the
  prompt and the price first. Real footage of the user's own business beats a generated one:
  use this for b-roll, a hook shot or an idea with no footage.
- **A person talking to the camera** (a talking-head, UGC-style or spokesperson video): `media.video.talking`
  makes a photo speak, lip-synced, with natural head and hand movements. The photo
  (`imageMediaId` / `imageUrl`) is one face looking at the camera, framed as the video should be
  (9:16 for a reel). The speech is a `text` script (read with `voice` in `language`), or the
  user's own recording or cloned voice (`audioMediaId` / `audioUrl`, e.g. from
  `media.audio.clone`). At most 30 s; for longer, make several and join them with
  `media.video.merge`. `quality` turbo (default, about $0.065 a second, so $1.30 for 20 s) or
  standard (about $0.13 a second). Then add captions (`media.video.captions.add`). Show the user
  the photo and the script first. Only a photo of someone who agreed, or a generated person; a
  generated person never poses as a real customer or a real testimonial, and the post says the
  presenter is computer-generated.
- **Captions on the user's own video**: `media.video.captions.add` (free, 20 a day). Any video
  takes the 8 plain `style`s (classic, karaoke, highlight...). A vertical video up to 90 s in English,
  French, Spanish, Portuguese or German also takes the animated Video library looks: `mint_pill`,
  `gold_word`, `marker_word`, `clean_white` and 13 more, which highlight the key words (`explain` says
  how each one looks; offer the user two or three that fit the video).
  Misheard names are common, so for those looks hear first: `media.video.captions.words` (free)
  returns `words` and `keyWords` without making a video; show the user the text, correct it
  (keep each word's `start` and `end`), then pass both to `media.video.captions.add` with the
  same `style`. The highlights take the user's brand colour with `highlightColor` (`#1D4ED8`); left
  out, the style keeps its own. The user can see the looks playing and do all of this themselves in the app,
  under Library > Video library.
- **Sound effects at a moment** (a whoosh on a cut, a pop on a title): `media.sounds.list` gives the
  40 sounds, `media.video.sounds.add` places up to 20 at chosen seconds (free, 100 a day). A sound with
  a `peakAt` builds up: start it that much before the moment it should land on. A few per video.
- **A ready-made animation with the user's words** (a hook, a number, a checklist, a review, prices, a call to
  action; full screen, 3-10 s, silent): `media.animations.list` gives the 20, with the `fields` each takes and
  an example; `media.video.animation.create` makes one (free, 20 a day) over any of 10 backgrounds, with the
  user's brand colour as `highlightColor`. Good as an opening, an ending or a cutaway: join clips with
  `media.video.merge`, then add music or sounds. Only real numbers, reviews and conversations: never invent one.
  English, French, Spanish, Portuguese and German, no emoji. The user can fill them in themselves under Library > Video library.
- **Text on a video** (a hook, a title, labels): `media.video.text.add` takes 1-30 `texts`,
  each with `start` / `end` seconds, a `style` (classic, box, dark_box, neon, meme, headline,
  typewriter, minimal), a `position` clear of the apps' buttons (or `x`/`y`) and an `animation`
  (fade, pop, slide_up, typewriter). Free. Keep a hook short and on screen for the first 2-3 s.
- **Text on a photo** (a hook on a stock photo, a pin title, a quote card): `media.image.text.add`
  takes 1-10 `texts` in the same styles, plus `aspect` (4:5 for Instagram, Facebook and Threads,
  1:1 for LinkedIn, 2:3 for Pinterest, 9:16 for stories), `shade` (top, bottom or full: keeps
  white text readable) and per text `highlight` (words drawn in `accent`, default yellow). Text
  wraps and shrinks to fit. Free. A stock photo needs a hook; on a real photo of the work keep
  it short.
- **Voice-over**: `media.audio.speech` (`text`, `language`, `voice`; `words: true` adds when
  each word is said); put it under a video with `media.video.audio.add` (`audioMediaId`).
  The studio voices (`studio-<name>`, listed by `explain`) sound the most human, in 15 languages:
  offer them for a final version, 20 a day, no `words`. Check `voiceUsed` in the answer: if the
  studio was busy, another voice read it, so say so.
- **Music**: `media.video.audio.add` with `music` (a mood) puts a royalty-free library track
  under a video, quiet and looped (free); `media.music.list` lists the tracks (free).
  `media.music.generate` composes new music from a description: a 30 s clip ($0.06) or a
  3-minute song ($0.12), instrumental unless they want vocals (`lyrics`).
- **Voice and music apart**: `media.audio.stems` splits a song or a video's sound into
  `vocals` and `music` (or `stems: "four"`: vocals, drums, bass, other), each saved to the
  library ($0.10, up to 10 minutes). Use it to keep a video's music and replace the voice,
  clean a voice before `media.voice.create` or transcription, drop the music to dub, or make
  an instrumental. A little music can stay in the voice; say so if it matters.
- **Dead air**: `media.silence.remove` cuts the pauses out of a voice-over, podcast or
  talking-head video (free; `listOnly: true` only lists them).
- **The user's own voice**: `media.voice.create` saves a 5-30 s recording as a voice, only with
  consent: read them the statement `explain` gives and set `consent: true` after they confirm
  it is their voice or they have the speaker's permission. Then `media.audio.clone`
  (`voiceId`, `text`, and `language` when it isn't English: 23 languages, whatever the
  recording's language) reads any text in it: $0.25 up to 1,000 characters, $0.05 per
  1,000 more. `media.voices.list` / `media.voice.delete` manage them.
- **Edit**: `media.video.trim`, `media.video.merge`, `media.video.frames` (thumbnails or
  carousel slides; `sheet: true` adds a contact sheet), `media.convert` (MOV→MP4, HEIC→JPG, a lighter file). All free.
- **Branding**: `media.watermark.add` puts a logo (`logoMediaId`, a transparent PNG) on a photo
  or a video, in one of 9 `position`s at a `width` and `opacity`. Free.
  `media.video.overlay` lays a full-frame layer or a green-screen video (`mode: colorkey`).
- **Photo location**: `media.image.geotag` reads a photo's GPS and place, writes one
  (`latitude`/`longitude` or a `place`, e.g. for Google Business photos) or removes it before
  sharing (`action: remove`). Free.
- **Check a file**: `media.info` gives duration, size and dimensions (free): check a video
  against the platform's limits before scheduling it.
- **Photos**: `media.image.background.remove`, `media.image.upscale` (`factor` 2-4 enlarges;
  `naturalLook: true` makes a generated image look less AI), `media.image.stitch` (2-36 images
  in one grid: collage, before / after).
- **Bring a file in**: `media.upload` takes direct file URLs, video pages (TikTok, Instagram,
  X, Facebook, YouTube: the video is fetched) and local files as base64 `files`. Only
  download videos the user owns or has the right to reuse.

The media tools are async: pass `wait: true` to `do`, or poll `get_job`.

## Job photos → a self-install reel

The user's real photos show one job from the same spot. Animate each into the next so the
parts appear to assemble themselves. This is an AI illustration made from job photos, not
footage of the work being performed. No promise of views or virality.

1. **Photos and plan.** Import the ordered photos with `media.upload`. Confirm their order,
   one small change per transition, no people or hands, and a real finished-job photo last.
   Inspect framing and `media.info`: all images must already share the same crop and 9:16
   aspect. If they do not, request aligned/cropped photos; `media.convert` changes format,
   not crop. Do not fabricate missing construction steps from one photo: edits can shift
   the room. Aim for 20–40 s; choose the number of transitions and supported duration to fit.
2. **Estimate.** Use `explain` for current tool prices. List the clips and any paid optional work;
   frame checks, merge, hook and library music bed are free. If the configured
   per-second rate is unavailable, quote the $2 maximum per clip, never a guessed model price.
   Get approval for the plan and total spending ceiling, including retries, before generation.
3. **One preview first.** `media.video.generate` with photo N as `imageMediaId`, photo N+1 as
   `endImageMediaId`, `aspect: "9:16"`, `duration: 5`, `audio: false`. Prompt: “Static locked-off
   camera. The [part] [one action] by itself. No people, no hands. Everything else stays still.
   Land on the ending photo.” The configured model may round duration. If no end-frame model
   is configured, stop and report that requirement; do not substitute start-only generation.
4. **Check, then continue.** Use `media.info` for actual duration; `media.video.frames` with
   `timestamps` at 0, just before the end and intermediate points, `sheet: true`. Compare the
   endpoints against their photos; watch the clip for jumps, melting objects, moving camera
   and dead time. Show that first clip and wait for acceptance before making the remaining
   clips **one at a time**. Inspect every clip and join. A contact sheet is a spot check, not a
   frame-by-frame proof. For detailed numeric checks use `code.run` only after checking its
   available libraries/tools, with the supplied video and photos: mean absolute grayscale
   difference at 72×128, reject endpoints above 14; inspect consecutive frames for jumps and
   roughly one-second windows for dead time using the clip's actual frame rate. The metric
   is a screening aid; visible drift fails even below 14. Retry only within the approved
   ceiling; otherwise show the issue and ask before spending more.
5. **Assemble.** `media.video.merge` with ordered clip `mediaIds`, `transition: "none"`.
   Keep matching endpoints; trim only a visibly duplicated pause with `media.video.trim`,
   never blindly remove every first/last frame. Add a music bed with `media.video.audio.add`
   (`music` from `media.music.list`), or approved original music from `media.music.generate`.
   Do not promise synchronized clicks or screw sounds unless actual audio assets are supplied.
6. **Hook.** `media.video.text.add`: one `texts` entry with `text: "How to install\nA bathroom fan"`
   (replace the object), `start: 0`, `end: 3`, `style: "dark_box"`, `x: 0.5`, `y: 0.25`,
   `animation: "none"`. Bold white text, readable on a phone, clear of platform controls.
   Check the final duration, dimensions, sound and clean finished-job ending with `media.info`
   and a playback. Do not claim 1080×1920 if the generated file is smaller.
7. **Deliver a draft.** Show the finished reel and actual job receipts. A caption can say
   “Our job photos, animated with AI.” Use facts from the user, not invented installation
   instructions or results. Publish only after approval of exact video, caption, accounts and
   time (`social-publish` / `preview_post`). Set YouTube/TikTok `aiGenerated` labels; disclose
   AI animation in captions on other networks too, without inventing unsupported API fields.

**Independent photo edits:** `media.image.generate` accepts `imageMediaId` or `imageUrl`
plus the change in `prompt`. This requires an image-edit model. Show the result; do not assume
it preserves framing, and do not present a generated change as the customer's actual work.

## A talking-head ad with proof (UGC style)

A person says the script to the camera, the video cuts to proof while they keep talking, and
it ends on what to do next. Any product, any language; only the script and the proof change.
About $1.20 for 20 s.

1. **Script**: 3-6 short sentences, 15-25 s spoken. A hook the viewer has lived, what changes,
   one call to action they can really do. Show it to the user before spending anything.
2. **Voice, kept as one file** (the cuts reuse it): the user's own recording (`media.upload`),
   their cloned voice (`media.audio.clone`, only with consent), or `media.audio.speech` with a
   `voice` that matches the person in the photo (every default voice is a woman's).
3. **Talking video**: `media.video.talking` with the photo and that file as `audioMediaId`.
4. **Proof cutaways**, if there is proof (a screenshot of the product doing the thing, a review,
   a result): `media.info` for the length, `media.video.trim` the talking video into the parts
   before, between and after the proof, `media.video.from_image` each proof image (the same shape as the talking video, e.g. a 9:16 phone screenshot; `zoom: 1.05` keeps it near still) for the length
   of the speech it covers, then `media.video.merge` the parts in order with `audioId` = the
   voice file (`audioMode` replace), so the voice runs on unbroken over the cuts.
5. **Captions**: `media.video.captions.add` on the merged video.
6. **Labels and the ending**: `media.video.text.add` for what must stay on screen (a
   "Computer-generated presenter" label whenever the person is generated, the link or offer on
   the last seconds).
7. Show the user the finished video before it is posted.

Proof is real: a screenshot of the product as it is, never a made-up chat, review or number.
A generated person is never presented as a customer.

## Typical flow

1. `content.repurpose` the source for the platforms the user names; or `media.video.create`
   from its main idea.
2. Show the drafted posts and the video's script; adjust on request.
3. Schedule with `social.post.create` (see `social-publish`) only after an explicit yes on the
   exact text, media, accounts and time.

YouTube sources can be temporarily unavailable; the error says so. Then ask the user for
another link or the file itself.
