# Repository scope

This public repository distributes the SocialDock plugin for Claude
(`socialdock`), listed in Anthropic's plugin directory and installable from
Claude Code with `/plugin install socialdock --marketplace decryptus/socialdock-skills`.
It holds the plugin manifest, the marketplace manifest, the listing icon and
banners and the shared `socialdock-pack` skill. Provider-specific metadata stays
in `.claude-plugin/` for Claude and `chatgpt/` for the standalone ChatGPT plugin.
`chatgpt-mcp/` is the connected ChatGPT plugin; its public remote MCP server runs
in `socialdock-core`, never in this package. Both ChatGPT variants package the
unchanged shared skill (the connected one as a reference); do not duplicate the
pack workflow. `chatgpt/plugin.json` and `chatgpt-mcp/plugin.json` are source
metadata, assembled at the ZIP root as documented in each `PUBLISHING.md`. Do not
put an OpenAI manifest at the repository root, which remains the Claude plugin
root. ChatGPT retired custom GPTs on December 11, 2026; there is no GPT variant.

The SocialDock product lives elsewhere and owns the contracts this plugin
follows: the private [decryptus/socialdock](https://github.com/decryptus/socialdock)
repository owns the extension, the Android app, the pack format
(`docs/PACK-FORMAT.md`), the network limits, the `build_pack.py` helper and its
tests; [decryptus/socialdock-core](https://github.com/decryptus/socialdock-core)
owns the connection service and the public MCP server;
[decryptus/socialdock-web](https://github.com/decryptus/socialdock-web) owns the
public site `socialdock.studio` (including `/skill`). Change a
shared contract in its owning repository first, then mirror it here.

# Engineering requirements

Adapted for this plugin from
[decryptus/monit-docker AGENTS.md](https://github.com/decryptus/monit-docker/blob/master/AGENTS.md)
(blob `efc17bc4913d528c1818be36ce3ee2652ca98c91`) and
[decryptus/socialdock AGENTS.md](https://github.com/decryptus/socialdock)
(blob `e325264444b066f4251e159d484e8aae6ea2aa18`, commit `50a03f3`), reviewed
November 22, 2026.

These are maintainer requirements, not optional preferences. Existing violations
are debt to remove, not examples to copy.

## Dependencies and responsibilities

- The standalone plugins are instructions only. Skills tell the model what to ask,
  what to write and how to lay out a pack; it does the work with its own file tools.
  Do not add runtime code, hosted MCP implementations, hooks or package installs.
  The connected variant may declare the public HTTPS MCP endpoint in its own
  `chatgpt-mcp/mcp.json`; never activate it at the Claude repository root.
- The pack format, folder layout and per-network limits belong to SocialDock. The
  skill restates them; it never extends or reinterprets them. A pack the skill
  describes must be accepted by the SocialDock pack reader unchanged.
- Publication belongs to SocialDock, after the user's confirmation. A skill never
  publishes, schedules, uploads or connects to a social network account.
- Keep each skill focused on one task with explicit inputs, outputs and hand-over.
  A new capability is a new skill folder, not an extra mode hidden in an existing one.

## Style and validation

- Write repository files, manifests, skill instructions and developer messages in
  English. Content Claude writes for the user follows the user's languages; the
  interface language never rewrites imported or generated publication text.
- Declare each limit once per skill in a single table (name, unit, value) and keep
  units explicit: characters versus UTF-8 bytes. Keep values identical to the
  SocialDock pack reader.
- Name files, folders and identifiers with lowercase letters, digits and hyphens;
  keep paths valid on Windows and macOS. Treat network names and language codes as
  exact identifiers (`instagram`, `fr`, `pt-BR`), never as patterns.
- Tell Claude to refuse or shorten invalid input explicitly (over-long text,
  missing edit for a language, unknown network) rather than producing a pack that
  SocialDock will reject or, worse, partially accept.

## Product constraints

- Standalone privacy: a skill reads only the files the user provides and writes
  the pack using the host's file tools. Hosted services process those files under
  their own data controls; do not claim all processing stays on the user's device.
  The standalone plugins make no network requests, send no data to SocialDock or
  social networks, need no SocialDock account, key or token, and add no telemetry.
  Any change to this requires an explicit product decision and an updated README,
  listing answers and privacy page.
- Connected MCP privacy (authorized November 24, 2026): selected text, manifest
  fields and file names can be sent to `https://api.socialdock.studio/mcp` for
  read-only checks. No media bytes, credentials, account access or publication.
  Disclose the transfer before checks; update the public privacy/skill pages
  before a public release. A metadata check is never full ZIP or provider validation.
- Never store or relay customer video bytes on SocialDock servers (same rule as
  SocialDock); the plugin never handles hosting.
- Never invent facts, prices, dates, results or quotes in generated texts; a thin
  brief yields neutral texts and a note on what to add.
- Never present the plugin as official Anthropic software or use another brand's
  name or likeness. The listing name is `socialdock`, publisher Le New Deal.
- Contact for Anthropic and users: contact@socialdock.studio.

## Directory rules (blocking)

- From organisations that are not Verified, the directory accepts only Markdown,
  plain text, JSON, YAML and PNG/JPEG/GIF/WebP images. No scripts (`.py`, `.sh`,
  files starting with `#!`), no SVG other than the icon, no package manager files,
  no `__pycache__`, `.DS_Store` or other system files. Keep `.gitignore` current.
- Keep every non-image file under 256 KiB, the plugin under 512 files, and the
  repository well under the directory size limits.
- `.claude-plugin/plugin.json` keeps `name`, `displayName`, `version` (raised with
  every release), `description`, `author`, `license`, `keywords`, the listing links
  (`homepage`, `privacyPolicyUrl`, `termsOfServiceUrl`, `supportUrl`,
  `documentationUrl`) and `icon`. The directory froze the listing icon
  (`.claude-plugin/icon.png`) at the first submission.
- The README describes everything the plugin reads, writes, sends or fetches, and
  must stay at least 40 words outside code blocks.

## Release branch

- `main` is the development branch. The directory tracks `release` (portal
  setting *Tracked branch or tag*), which holds only what the published plugin
  needs: `.claude-plugin/` (`plugin.json`, `icon.png`, `marketplace.json`),
  `skills/`, `README.md`, `LICENSE` and `.gitignore`. No other image: the directory's
  automated review refuses a new plugin that ships any image or font besides the icon
  (finding of December 3, 2026 on 1.0.2, which shipped the README banners), so the
  README shows no picture and the banners stay on `main` only.
  Published text must not name an image file (no `.png`, `.jpg`, `.svg`… file names):
  otherwise the icon counts as an unchecked image too.
- Contributor and side material stays on `main` only: `AGENTS.md`, `ROADMAP.md`,
  `chatgpt/`, `chatgpt-mcp/`, `assets/icon.png` (ChatGPT packages) and
  `assets/brand/social/social-preview-1280x640.png`. Directories refuse
  `AGENTS.md` and `CLAUDE.md` from organisations that are not Verified.
- The marketplace on `main` installs the plugin from `release`
  (`"source": {"source": "github", "repo": "decryptus/socialdock-skills",
  "ref": "release"}`), so `claude plugin marketplace add
  decryptus/socialdock-skills` never copies `main`-only material into the plugin
  cache. On `release`, `marketplace.json` keeps `"source": "./"`.
- To release, raise `version` in `plugin.json` on `main`, then commit to
  `release` the allowed paths from `main` with
  `git checkout main -- <allowed paths>`, never a merge that would bring back
  excluded files. Do not copy `.claude-plugin/marketplace.json` from `main`.
  Links from the README to excluded material use absolute GitHub URLs on `main`.

## Review and verification

- Run `claude plugin validate .` before every push. Only the directory-only
  warnings (`icon` and listing-link fields) are acceptable.
- Validate in the developer portal (claude.ai/directory/manage) for changes to
  files, manifests or structure; fix every blocking finding before pushing to
  `release`, which the directory tracks and, after the first approval, publishes.
- After a change to a skill, generate a pack from a real brief and read it with
  the SocialDock pack reader in the private repository
  (`tests/test_build_pack.py` there). Compare output with and without the plugin
  (`claude plugin eval`) before releasing behaviour changes.
- Report confirmed issues and remaining limits. A passing validation is not
  acceptance of the generated content; review sample outputs per network.

## Test discovery and execution

- This repository holds no executable tests by design (the directory refuses
  scripts). Tests for the pack contract run in `decryptus/socialdock`
  (`npm test`, `python3 -m unittest discover -s tests -p 'test_*.py'`).
- Do not add Python, shell or Node files here, even for tests or CI helpers. Keep
  any CI limited to YAML that runs public tools without committing scripts.

## Copyright review

- Review project-owned copyright notices and manifest metadata when preparing a
  release. Keep the original start year and attribution (Le New Deal, 2026; published as DooWan until November 24, 2026) and update
  the end year for maintained material to reflect actual project work.
- Keep `plugin.json`, `marketplace.json`, the README and the LICENSE consistent.
  Do not alter the dates in the standard license text.

## Separate user and contributor documentation

- `README.md` is the user entry point (what the plugin does and does not do,
  install, example, limits, privacy, support). `AGENTS.md` and `ROADMAP.md` are
  contributor material; keep maintainer procedures, portal steps and account
  details out of the README and the listing.
- The public FR/EN page (`/skill`, in `decryptus/socialdock-web`) is user
  documentation: update it with the README when behaviour, install steps or
  contact change. Never include credentials or private infrastructure evidence.
- Before delivery, check links in the README, the listing and the public page.

## Internationalization

- Skills write natively in each language the user asks for, never by literal
  translation, and keep brand words and URLs as given.
- User-facing documentation exists in English (README, listing) and French and
  English (public page). A French README section is planned; keep both languages
  equivalent when it exists.

## Development, qualification and release

- Keep merging, building a release candidate, operational qualification and
  stable publication as separate steps. A merge never authorizes a publication
  or a deployment.
- Merge authorized pull requests under the "Merging authorized work" policy
  below; the owner does not approve each merge. Operational qualification, where the project defines one, protects
  stable publication; it does not gate ordinary merges.
- Publish release candidates (`X.Y.ZrcN` or the platform's pre-release
  equivalent) from the exact tested CI artifacts, never rebuilt, and only to
  pre-release channels. Publishing a candidate requires applicable explicit owner authorization;
  an automatic merge alone does not grant it.
- Bind every qualification result to the digest of the exact candidate artifact.
  Never fabricate, hand-edit or reuse evidence produced for a different artifact.
- Publish a stable release only from a reviewed final build that is equivalent to
  the qualified candidate except for its version identity, after the required
  checks pass. Never overwrite tags, releases or registry versions.
- In CI, read release versions from the project metadata; do not hard-code them
  for each release.
- Server operations go through the closed commands of `decryptus/deploy`
  (application deployment) and `decryptus/si` (system maintenance). Application and
  website repositories build and test artifacts; they do not administer servers or
  hold server credentials.

- infra-console ne sert que lorsque l'administrateur doit intervenir lui-même dans la
  console (décision du 2 décembre 2026) : saisir un secret sans écho, répondre à une invite
  (phrase de passe, confirmation) ou valider une opération importante (sécurité, système,
  action de production irréversible). Dans ces cas seulement, livrer un lot fusionné dans
  decryptus/si (`batches/AAAA-MM-JJ-sujet.yaml`, voir docs/CONSOLE.md) qui appelle des
  scripts relus ; jamais de commandes à copier-coller.
- Tout le reste (mise à jour de code, déploiement, relance d'un service, lecture d'état),
  l'assistant le fait lui-même avec les workflows qu'il peut lancer (`gh workflow run`, entrée
  `author` à son nom) : il fusionne, déploie, vérifie et rend compte, sans demander de fusion
  ni de lot à l'administrateur. Si un composant n'a pas encore de workflow, proposer une seule
  fois le lot qui en crée un, pour ne plus dépendre de la console.
- Un secret n'apparaît jamais dans le chat, un lot, Git ou les logs.

## Complete delivery and release synchronization

- Treat every release as a consistency check across: `plugin.json` version, the
  directory listing (validation, scan, review and published version in the
  developer portal), this README, the public `/skill` page, the SocialDock
  roadmap, and the private copy of the skill in `decryptus/socialdock`.
- Distinguish submitted, approved, published and deployed states in `ROADMAP.md`;
  never list a version as published before the portal shows it live.
- Never rewrite published history to change a released version; release a new
  version instead.
- Complete the authorized delivery work before reporting success, and list any
  surface still not updated with its concrete blocker.

## Shared component placement

- Pack-format and limit changes belong to `decryptus/socialdock`; site and
  contact changes to `decryptus/socialdock-web`; MCP server changes to
  `decryptus/socialdock-core`. This repository only mirrors
  them. Record in the contribution which repository owns a new rule.

## Deliverable and deployment contents

- Every deliverable and deployment ships only what the product needs to install,
  run and meet its legal obligations. This covers source tarballs and sdists,
  wheels, Docker images, Debian packages, GitHub release assets, browser
  extensions, mobile packages (APK/AAB/IPA), Claude skills and plugins, ChatGPT
  apps and instructions, and published websites.
- Never ship repository or maintainer material: `AGENTS.md`, `CLAUDE.md` and
  other agent instructions, roadmaps, contribution guides, reviews and acceptance
  records, CI configuration (`.github/`), tests and fixtures, development
  scripts, Dockerfiles and build tooling, editor/VCS files, local configuration,
  secrets or credentials.
- Keep what is required: runtime code and assets, the default configuration and
  examples the product loads or documents for installation, `LICENSE` and
  required notices, and the README or metadata a registry needs to describe the
  package. Ship user documentation only in deliverables meant to carry it.
- Select contents with explicit allow-lists: a `.dockerignore` starting with `*`,
  a `MANIFEST.in` without broad `graft`, explicit package data, a dedicated build
  directory for sites and plugins, and `export-ignore` in `.gitattributes` for
  GitHub source archives. Never publish a repository root or `COPY . .` into a
  final image.
- Before each release or deployment, list the actual artifact contents (sdist and
  wheel listings, image filesystem, archive listing, deployed URLs) and remove
  any non-essential file before publishing. Report this check in the handoff.

## Configuration file format

- Prefer YAML (`.yaml` / `.yml`) over JSON for project configuration files: it is
  easier to read, supports comments and produces clearer diffs.
- JSON remains acceptable when a tool or ecosystem requires it or does not support
  YAML (for example `package.json`, `tsconfig.json`, `composer.json`). Converting
  existing JSON files is not required.
- When a tool accepts both formats, use YAML for new configuration.
- In YAML, quote ambiguous scalars (`"yes"`, `"no"`, `"on"`, `"off"`, versions such
  as `"1.10"`) to avoid implicit type conversion.

## Brand assets placement

- Keep brand assets under `assets/brand/`: `png/` for raster exports and
  `social/` for the GitHub social preview and Open Graph images. Do not add
  `svg/` or any SVG: the directory rules above allow no SVG other than the icon.
- The listing icon stays at `.claude-plugin/icon.png`; the directory froze it at
  the first submission. Never move or replace it.
- Name new files without the project prefix and, for raster exports, with the
  pixel width: `logo-horizontal-1024.png`, `logo-horizontal-dark-1024.png`.
- Keep the GitHub social preview at
  `assets/brand/social/social-preview-1280x640.png` (1280×640, under 1 MB),
  derived from the existing artwork. Do not redesign the brand.
- Do not move or rename an existing asset without updating every reference
  (README, plugin metadata, website) in the same change.

## Commit authorship

Write every commit as `decryptus <decryptus@users.noreply.github.com>`, as both author and committer (run `git config user.name decryptus` and `git config user.email decryptus@users.noreply.github.com` before committing, including when rebasing). Do not add `Co-Authored-By` lines, session links or any mention of an assistant or tool in commit messages. Do not rewrite history already published on the default branch to fix older commits.

## Mobile and mobile web interfaces (where applicable)

- On native mobile apps and mobile web layouts, prefer compact icon buttons over
  text buttons. Use familiar, consistent icons; retain visible text when an icon
  alone would make the action ambiguous.
- Prefer a hamburger menu for navigation instead of a permanently visible row
  of text menu items. Keep clear labels inside the expanded menu.
- Prefer a small, consistent icon before the text of each hamburger-menu item;
  keep the text label visible and avoid redundant screen-reader announcements
  from decorative icons.
- Give icon buttons and the menu toggle localized accessible names
  (`aria-label` on the web or the platform equivalent). Expose the menu's
  expanded/collapsed state and preserve keyboard and screen-reader navigation.
- Preserve adequate touch targets, contrast and visible focus. Check the
  resulting buttons and menu at phone widths and with enlarged text.

## Merging authorized work

- Owner decision, November 30, 2026: for work the user requested or already
  authorized, review the final diff and merge once the required CI checks pass,
  without asking the user to say "merge" again. The agent performs the code review;
  a separate owner review is not required by these instructions.
- Verify checks against the current PR head. If a change legitimately has no CI
  checks, perform the relevant validation and merge without inventing a CI gate.
  Missing expected checks, pending or failed checks are not a passing result.
- Respect GitHub branch protections, required external reviews, merge queues and
  the repository's merge strategy. Never bypass them, dismiss a blocking review
  or disable checks to obtain a merge.
- Fix routine failures within the authorized scope and rerun affected checks.
  Ask for a decision only for an unresolved blocker, a scope change or a material
  risk that is not already covered by the user's authorization. Respect an
  explicit request to pause or to obtain approval before merging.
- After merging, report the PR/commit and validation result in the conversation;
  do not send an extra approval request for the completed merge.
- This permission covers merging only. Releases (including candidates), store
  submissions, deployments and infrastructure-batch execution remain subject to
  their existing authorization and qualification requirements. Reuse applicable
  authorization already given; do not request it again. An automatic merge is
  not a new authorization for these operations. Before merging, account for
  automatic publication/deployment triggers and obtain any missing authorization.
