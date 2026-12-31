# Roadmap

## 1.0.0 — submitted November 22, 2026

- `socialdock-pack` skill: writes YouTube titles and descriptions and captions for
  Instagram, Facebook, LinkedIn, TikTok, Pinterest and Threads in several languages
  from video edits and a brief, then builds a SocialDock pack ZIP.
- Instruction-only plugin (directory rules for non-Verified organisations): no
  scripts, nothing to install.
- Submitted to Anthropic's plugin directory (portal validation passed; waiting for
  the security scan and review). Public page: https://socialdock.studio/skill.

## 1.0.2 — released on `release` November 28, 2026

- The skill and the ChatGPT instructions can write optional `prompt.txt` files (root for
  every text, `<network>/prompt.txt` for one network) that SocialDock sends to the user's
  AI at import; web addresses always in full with `https://`; texts shortened at the end
  of a sentence or word, never in the middle. Copied to `release` on November 28, 2026
  (commit `851f998`); the directory listing update is tracked separately.

## 1.0.3 (ChatGPT connected 0.2.1) — prepared November 29, 2026 (not released)

- Thumbnails: the skill places the user's cover images by format in
  `common/[<lang>/]thumbnails/9x16|2x3|16x9`, checks ratio, size and weight without
  changing them, crops a missing format from a provided image only when the user
  agrees (never upscaled, written as a new file), and never generates an image. The
  hand-over says which cover each network gets. Mirrors SocialDock's pack format
  (socialdock#126) and the private copy with `build_pack.py` (socialdock#127).

## 1.0.4 (ChatGPT connected 0.2.2) — prepared December 1, 2026 (not released)

- Post options: the skill can write, only when the user states them, YouTube
  `privacy`, `madeForKids` and `aiGenerated` in `youtube/post.json`, Instagram
  `collaborators` (up to 3) and `aiGenerated` in `instagram/post.json`, and an end text
  (`footer`) per network, counted in each network's limit. Mirrors SocialDock 0.4.0.43
  (post options on the cards) and its pack format. The connected ChatGPT skill checks
  these options locally (the MCP manifest check does not cover them).

## 1.0.7 — released on `release` December 31, 2026 (`03c6868`)

- README only: the connected ChatGPT plugin is published as 0.2.5 since December 30,
  2026 (#40). The skill itself is unchanged since 1.0.6. Copied to `release` by the
  SocialDock daily delivery (socialdock#258); the directory publishes it after its
  checks.

## 1.0.6 — released on `release` December 27, 2026

- Threads: with a `topic`, the caption and footer are written without hashtags,
  because Threads takes the first `#hashtag` as the topic and refuses a second one
  (error 500 at publish; SocialDock now refuses the pair before publishing,
  socialdock#219) (#35).
- Threads: `replyControl` is left out; SocialDock does not send it until Meta
  approves `threads_manage_replies` (socialdock#220).

## 1.0.5 — released on `release` and approved by the directory December 20, 2026 (`9e8bdcc`)

- Post options: the skill can write, only when the user states them, a place
  (`location`: a Facebook Page ID or a Facebook link that carries it) in
  `instagram/post.json` and `facebook/post.json`, and the Pin's destination `link` and
  `altText` in `pinterest/post.json`. Mirrors SocialDock's pack format (socialdock#193).
  Threads: captions keep their 500-byte limit, and the Android app (Pro) now hosts the
  video when the pack gives no `videoUrl`; `threads/post.json` can carry `altText`
  (1,000 characters), `topic` and `replyControl` (socialdock#200).
- ChatGPT connected 0.2.3: packages this skill; the connected skill relies on the MCP
  manifest check for post option values and warnings (socialdock-core#160). Submitted to
  OpenAI on December 20, 2026 (portal checks: no findings), approved the same day and
  **published**, replacing 0.2.2.
- ChatGPT connected 0.2.4: thumbnails named by format and no caption hashtag with a
  Threads topic (#31, #35); the MCP check flags a Threads topic with a footer hashtag
  (socialdock-core#168). Submitted on December 27, 2026 (portal checks: no findings),
  approved and **published** the same day, replacing 0.2.3.
- ChatGPT connected 0.2.5: Threads packs leave out `replyControl` (not applied by
  SocialDock yet); the review case expects the `option_not_applied_yet` warning (#39).
  Submitted on December 30, 2026 (portal checks: no findings), approved and
  **published** the same day, replacing 0.2.4.

- Directory: 1.0.2 was refused by the automated review on December 3, 2026 ("Images
  or fonts that can't be checked": the README banners). 1.0.5 ships no image besides
  the icon; the README no longer shows the banners. 1.0.5 (`5e5a152`) was still refused:
  a text that names an image file makes the icon count too, and the skill named the
  thumbnail files with their `.jpg`/`.png` extensions. The skill now names them by
  format only (`thumbnails/9x16`, keeping the user's file extension).
  `9e8bdcc` passed the security scan and the directory policy, was approved and its
  publication requested on December 20, 2026 (first public version of the plugin;
  1.0.3 and 1.0.4 were never released on their own).

## Next

- Set up push updates on the plugin's page in the developer portal (Settings →
  Updates) and check the public listing once it is live. The listing still shows the
  first submission's details (author DooWan, app.socialdock.studio links); update them
  in the portal if they need to change.
- Short demo video (scenario to prepare) and a French README section.
- Compare output with and without the plugin (`claude plugin eval`) on a few real
  briefs; tune the per-network guidance.
- Keep the layout and limits in step with the SocialDock pack format; consider a
  second skill for reviewing or adapting existing captions.
- The same assistant now runs inside the SocialDock extension and app (pack
  creator "Suggest with AI", with the person's own Anthropic/OpenAI key, Ollama or
  SocialDock AI; November 23, 2026). Keep its per-network guidance in step with
  this skill.

## ChatGPT

- Custom GPTs were retired by ChatGPT on December 11, 2026 (migrated GPTs become plugins); the custom GPT was never created and that track is dropped. `chatgpt/instructions.md` now points to the shared skill.
- ChatGPT plugins (format: skills only, MCP app, or both): standalone `chatgpt/` (skills only) and connected `chatgpt-mcp/` (skill plus the public read-only MCP server `https://api.socialdock.studio/mcp`, tools `socialdock_pack_rules`, `socialdock_check_text`, `socialdock_check_manifest`). The connected plugin is created in the owner's ChatGPT account as a personal plugin (seen November 28, 2026).
- Submitted to OpenAI review on December 3, 2026: connected plugin 0.2.2 (package `socialdock-mcp`, organization Le New Deal), domain verified through `/.well-known/openai-apps-challenge`, MCP configured with no scan findings, test and negative test cases filled, English walkthrough video unlisted on YouTube (https://youtu.be/RKih251QppM: pack format, YouTube title limit, manifest check, refused publishing request). Approved and published on December 17, 2026; 0.2.3 replaced it on December 20, 2026 (see 1.0.5 above, `chatgpt-mcp/PUBLISHED.json`). The unsubmitted skills-only draft 1.0.1 was deleted from the portal, so only the connected plugin is listed.
