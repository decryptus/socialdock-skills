---
name: socialdock-pack
description: Build a SocialDock pack ZIP (YouTube titles/descriptions and per-network captions in several languages) from a video and a short brief, ready to import into the SocialDock extension or app.
---

# SocialDock pack builder

Turn a video and a few words about it into a **SocialDock pack**: one ZIP that the
SocialDock Chrome extension or Android app imports to publish the same video on
YouTube, Instagram, Facebook, LinkedIn, TikTok, Pinterest and Threads, in several
languages. You write the texts and build the ZIP. Nothing is published: the user
reviews everything in SocialDock before publishing.

## 1. Gather the inputs

Ask only for what is missing:

- **Video edits**: one MP4 per language with that language's voice (for example
  `en.mp4`, `fr.mp4`). One video for all languages is fine when it has no voice or
  burned-in text; a language without its own edit must not claim a dubbed voice.
- **What the video is about**: subject, audience, tone, links or call to action,
  hashtags wanted or refused, brand words to keep untranslated.
- **Networks** (default: YouTube, Instagram, Facebook, LinkedIn, TikTok) and
  **languages** (default: the languages of the edits).
- **Thumbnails** (optional): cover images the user already has, PNG or JPEG, shared or
  per language. Never generate an image.

Never invent facts, prices, dates, results or quotes. If the brief is thin, write
neutral texts and say what could be improved.

## 2. Write the texts

Write natively in each language (not a literal translation) and adapt to each network:

| Network | What to write | Hard limit |
| --- | --- | --- |
| YouTube | Title (searchable, front-loaded) and description (summary, chapters if given, links) | Title 100 characters, description 5,000 UTF-8 bytes, tags 450 characters in total |
| Instagram | Reel caption: hook in the first line, short paragraphs, 3–8 relevant hashtags at the end | 2,200 characters |
| TikTok | Short, conversational caption, 3–5 hashtags (the user pastes it in TikTok) | 2,200 characters |
| Facebook | Page Reel caption, one clear call to action | 63,206 characters (keep it short) |
| LinkedIn | Professional post: insight first, line breaks, 0–3 hashtags | 3,000 characters |
| Pinterest | Pin title (keywords) and description as caption | Title 100, caption 800 characters |
| Threads | Very short, conversational | 500 UTF-8 bytes |

Counting: an emoji counts as 2 characters in every limit above except the YouTube title
(1 per emoji). YouTube descriptions and Threads count UTF-8 bytes: an accented letter
takes 2, an emoji 4. Leave a margin rather than writing up to the last character.

No `<` or `>` characters anywhere. Write every web address in full with `https://`
(add it to a bare address such as `example.com`): networks do not all turn a bare
address into a link, and Instagram and TikTok captions show none clickable. Keep the
address itself as given. Each network counts differently (characters, or UTF-8 bytes
where stated): count before writing files, and shorten anything over a limit at the end
of a sentence, or at least of a word, never in the middle of one.

## 3. Build the ZIP

Write exactly this layout with Python's `zipfile` (or any ZIP tool):

- `common/<lang>/video.mp4`: each edit, **stored uncompressed** (`ZIP_STORED`;
  enable ZIP64 for large files). Check that each file starts with an MP4 `ftyp` box.
- `youtube/post.json`:
  `{"version":1,"video":"<source>/video.mp4","sourceLanguage":"<source>","languages":["en","fr"],"categoryId":"28","tags":[]}`.
  The source language's edit is the YouTube video; the other languages become its
  translations. Do not set `"thumbnail"`: covers go in `thumbnails/` (below).
- `youtube/<lang>/title.txt` and `youtube/<lang>/description.txt` (UTF-8) for every
  language listed in `languages`.
- `<network>/<lang>/caption.txt` (UTF-8) for each social network (`instagram`,
  `facebook`, `linkedin`, `tiktok`, `pinterest`, `threads`) and language, plus
  `pinterest/<lang>/title.txt` when a Pin title is given. Every `<network>/<lang>/`
  needs a matching `common/<lang>/video.mp4`.
- Optional, only with thumbnails the user provided: `common/thumbnails/<format>` (the
  user's JPEG or PNG file, renamed to the format and keeping its extension) for every
  language, `common/<lang>/thumbnails/<format>` when a
  language has its own. SocialDock gives each network its format (see section 3b).
- Optional, only when the user wants SocialDock to adapt the texts at import with their
  own AI (for example "add Hindi on YouTube", "formal on LinkedIn"): `prompt.txt` at the
  root for every text and `<network>/prompt.txt` for one network (UTF-8, at most 2,000
  characters each, plain instructions, no model settings). SocialDock sends them to the
  AI configured in the user's profile, then the instructions typed at import, which win
  on conflict.
- Optional, only when the user names Pinterest boards: `pinterest/boards.txt` (UTF-8), one
  board name per line as the user wrote it, or `pinterest/<lang>/boards.txt` when the
  boards differ by language. Never invent a board name: without this file SocialDock
  uses the profile's default boards or asks the user.
- Optional, only for post options the user states (never answer them for the user):
  - In `youtube/post.json`, next to the fields above: `"privacy": "private"`,
    `"unlisted"` or `"public"` (final visibility), `"madeForKids": true|false` and
    `"aiGenerated": true|false` (realistic altered or synthetic content). Without them,
    SocialDock uses the profile's YouTube settings or asks before publishing.
  - `<network>/post.json` for a social network, top-level fields only (no `posts` list,
    the caption files stay where they are): `{"version":1,"collaborators":["name"]}`
    (Instagram only, up to 3 usernames, each accepts the invitation in Instagram) and
    `"aiGenerated": true` (sent as Instagram's AI label; other networks have no such
    API field and SocialDock warns).
  - `"location"` in `instagram/post.json` or `facebook/post.json`: the place, as the
    numeric ID of its Facebook Page (the Page must have an address), a Facebook link
    that contains that ID (`facebook.com/profile.php?id=…`, `/p/Name-ID/`), or
    `{"id":"…","name":"…"}`. Ask the user for it; never guess or look up an ID. A link
    made only of the Page's short name does not carry the ID: ask for the ID shown under
    the Page's About › Page transparency.
  - `pinterest/post.json`: `"link"` (the Pin's destination, a full `https://` address)
    and `"altText"` (what the video shows, for screen readers, up to 500 characters).
  - `threads/post.json`: `"altText"` (what the video shows, up to 1,000 characters),
    `"topic"` (one topic for the post, 1 to 50 characters, without `#`, `.` or `&`; Threads
    also uses the first `#hashtag` of the caption as the topic, so with a topic, write the
    Threads caption and footer without hashtags) and
    `"replyControl"` (who can reply: `"everyone"`, `"accounts_you_follow"`,
    `"followers_only"` or `"mentioned_only"`).
    SocialDock does not apply `"replyControl"` yet (it needs a Meta permission that is
    not approved), so posts accept replies from everyone: leave it out.
  - `"footer"` in any of these files: end text (hashtags, link, signature; up to 1,000
    characters) that SocialDock adds after every caption of that network, or after each
    YouTube description. Do not repeat it in the caption files. The caption plus the
    end text must stay within the network's limit (YouTube description 5,000 UTF-8
    bytes, Instagram 30 hashtags in total). `""` adds none; without it the profile's
    end text applies.
  All of these stay editable on the task card in SocialDock until the post is sent.
- Lowercase network and language folder names, valid language codes (`en`, `fr`,
  `pt-BR`), nothing else in the archive. YouTube is optional: a pack can target only
  social networks, but `common/` alone publishes nothing.

After writing, list the archive, re-read each text file and check it against the
limits above.

## 3b. Thumbnails

SocialDock picks the cover per network from three formats:

| File | Ratio | Recommended size | Used by |
| --- | --- | --- | --- |
| `thumbnails/9x16` | 9:16 | 1080 × 1920 | Instagram, Pinterest (without 2x3), YouTube Shorts, vertical LinkedIn |
| `thumbnails/2x3` | 2:3 | 1000 × 1500 | Pinterest |
| `thumbnails/16x9` | 16:9 | 1280 × 720 | YouTube, horizontal LinkedIn |

Facebook, TikTok and Threads take no cover through their APIs.

- **Reuse first.** Sort the user's images into these formats by their real pixel
  ratio (2 % tolerance). When every needed format is present, use them as they are:
  copy the files, never re-encode, resize or retouch them.
- **Check each one** and report, without changing it: ratio off by more than 2 %,
  smaller than the recommended size, heavier than the network accepts (YouTube 2 MiB,
  Instagram 8 MiB, Pinterest and LinkedIn 10 MiB).
- **Missing format.** Say which networks lack a cover and offer to crop one from the
  closest provided image (for example a 2:3 or 16:9 crop of a 9:16 image, centred, or
  where the user says). Crop only after the user agrees, never upscale, keep the
  original untouched and write the crop as a new file; say which files are crops.
  Without a 9:16 or 2:3 image, Instagram and Pinterest use a frame of the video that
  the user picks in SocialDock.
- Instagram crops a 9:16 cover to 4:5 in the feed and 3:4 in the profile grid: remind
  the user to keep titles and faces inside the central part. SocialDock shows these
  zones on each card.

## 4. Hand over

Give the user the ZIP and a short table of what it contains (network × language,
first words of each caption, the cover each network gets: which file, cropped or
provided, or a video frame, and any post options set in `post.json`). Remind them to import it in SocialDock
(**Publications → Import a pack**), review the captions and destinations, then
publish. Local packs can hold videos up to 16 GiB.

More about SocialDock and the pack format: https://socialdock.studio/skill
