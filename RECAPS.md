# Recaps

Running log of completed work on the PaddleBoard marketing site, newest first. Each `## YYYY-MM-DD` groups a day; each `### ` is one coherent unit of work.

## 2026-12-27

### Current release set to v0.4.0 (#59)
- `params.version` in `hugo.toml` still said v0.3.1 two weeks after v0.4.0 shipped, so the home page eyebrow, the footer release link and `softwareVersion` in the structured data were stale. Found while checking Search Console. #59 bumps it; merged as `09cf183`, the deploy run started on its own and the live page shows v0.4.0.
- **Kept on purpose:** `params.beta.version` and /beta's "Current as of 0.3.1" known issues. Bumping the beta version would label a 0.3.1 list as 0.4.0; the list needs Jay's review for 0.4.0 first.
- **Search Console, no change needed:** `docs.paddleboard.dev/introduction.html` is reported as "Alternate page with proper canonical tag" because mdBook writes the intro twice and that copy canonicalizes to `/`. `index.xml` is "Crawled - currently not indexed" because it's the RSS feed, which Google never indexes; GitHub Pages can't send `noindex`, and dropping the feed would cost RSS readers.
- **Follow-up:** the version param still needs a bump by hand on each release.

## 2026-11-02

### /beta marked current as of 0.3.1 (#57)
- "Current as of 0.3.0" now reads 0.3.1, and the "Coming in 0.3.1" note is gone because both its fixes shipped. A dated entry went into `CHANGELOG.md`.
- **Kept on purpose:** the keymap and status-bar known issues. Their fixes (jasonsmithio/paddleboard#377, #378) slipped to the v0.3.2 milestone, so removing them, as the 2026-10-05 note planned, would have claimed fixes that hadn't shipped.
- The site version param needed no change: Jay had already bumped it to v0.3.1 in `def1827` on 31 October.
- ⚠️ **The merge's push never triggered a deploy.** GitHub returned a GraphQL error mid-merge: the merge landed (`3814d34`) but the branch wasn't deleted and no `hugo.yml` run started. Deployed by hand with `gh workflow run hugo.yml --ref main`, then checked the live page. After a merge here, confirm a deploy run exists for the new commit.

## 2026-10-28

### `main` protected by a ruleset

- **"Protect main" (ruleset 26079203)** blocks force-pushes and deletion on the default branch.
  The same ruleset went on both PaddleBoard repos, recapped there. No bypass actors: to
  force-push for a real reason, switch the ruleset off, push, and switch it back on.
- **No required PRs, reviews or checks.** This repo has no checks, and Jay is the only
  collaborator. Outside contributors can only open PRs anyway.

### SEO pass: article structured data and a launch-matched description (#53, #54)

- **Audit of the live site came back mostly clean.** Every page has its own title, description,
  canonical URL, one H1, and full Open Graph and Twitter tags. robots.txt and sitemap.xml are
  right, the RSS feed is linked, `www` and `http` both 301 to the apex, and the home page has
  `SoftwareApplication` structured data. The two logo `<img>`s have empty alt on purpose: the
  brand text sits next to them.
- **#53 (`49d183e`): blog posts get a `BlogPosting` block** (headline, dates, author, publisher,
  image). The author is one shared `$author` dict in `baseof.html`, so the post and the home
  page resolve to one person. The home page's JSON is unchanged. Checked live after the deploy.
- **#54 (`38a3ee8`): `params.description` now matches the launch message.** It had led with
  PERSONA.md and bring-your-own-keys and said telemetry was "off by default", which undersold a
  hard-disable. Jay picked option A of three. C kept "coding-agent harness" for search, and B was
  a feature list. One param feeds meta, OG, Twitter and the structured data. Checked live.
- **Left alone:** the site-wide `keywords` meta (Google ignores it, and it does no harm), the
  title and the tagline. Cards for links shared before #54 keep the old text, because each
  network caches the card.
- **Search Console was already set up** (sitemaps submitted 30 June for the site and docs, so it's
  verified through DNS, which is why no meta tag showed). But Google had last read the site
  sitemap on 14 July and found 1 page. Jay resubmitted it and requested indexing for the post.
- No CHANGELOG lines: nobody using the site would notice either change.

### Sandbox card corrected before the Show HN (#51)

- **The card claimed the built-in tier needs "nothing to install". That was false.** v0.3.0 ships
  the krun helper but not the libkrun libraries, so a fresh Mac gets "libkrun is not installed".
  Found while checking the Show HN copy against the v0.3.0 cut. Bundling them is
  jasonsmithio/paddleboard#387, in the v0.3.1 milestone.
- **Also fixed: "never on your filesystem".** The project folder is mounted, so the card now
  says "with only your project mounted".
- **Jay picked option A, which named `brew install libkrun`. That command was dropped.** libkrun
  isn't in homebrew-core: the repo's setup script uses the `slp/krun` tap, while this Mac's copy
  came from `libkrun/krun`. So the card says "installed from Homebrew" and no command, until #387
  settles which tap is canonical.
- The comment above the card says to restore "nothing to install" once #387 ships. The live page
  was checked after the deploy (`1e55d80`).

### Launch: site flipped for v0.3.0, and a changelog started

- **#48 squash-merged at about 8:25am PDT** (`1ebfcc2`) on Jay's "flip the site", inside the
  7–8am window he picked. The Pages build and deploy passed, and the live site was checked
  afterwards: the post renders with its header art and is on /blog/, /beta/ has the 0.3.1 note,
  the date strip is gone, and the Reddit link is in the footer.
- **Posts are deliberately later.** Show HN, Bluesky/Mastodon and LinkedIn are Jay's to send
  once the site is confirmed live. Jay's call: "the first thing is the site".
- **`CHANGELOG.md` created at deploy time**, not before. The site ships through Pages, so an
  entry written on the launch branch would have been false until the merge. It uses dated
  headings because the site has no versions of its own; v0.3.0 belongs to the app.

## 2026-10-27

### The engineering post, back on the launch branch for 28 October

- **`content/blog/worst-bugs-in-a-fork.md`** holds Jay's rewrite from the Google Doc, at the same
  `/blog/worst-bugs-in-a-fork/` slug that the HN reply, the r/rust post and TWiR link to. It is dated
  2026-10-28, because the deploy runs without `--buildFuture` and skips future-dated posts.
- **Conversion was mechanical:**
  - Section headings are `###` (`single.html` renders the title).
  - Identifiers are set as inline code.
  - The guard arrays are a `bash` block, diffed against `script/` and identical.
  - The existing `worst-bugs-in-a-fork` header art is used via `image`/`imageAlt`.
  - A word-level diff against the doc showed only list markers and the fence's language tag.
- **Agent-written, flagged to Jay:** the front-matter `description` and the image's alt text.
- A `hugo --gc --minify` build shows 11 section headings, one code block, the hero image,
  `og:image` set, and the post listed on the blog index. ⚠️ **No visual check:** the browser pane
  won't render a local build. It is the same template as the August post.

### /beta: "Coming in 0.3.1" note on the launch branch

- Added under "Known issues", right after "Current as of 0.3.0": the macOS window-button and tab-bar
  fix, and one security line (rustls 0.23.46 and the removed emSign root). It goes live with the flip,
  not before, as Jay chose.
- **No date on purpose:** the page already says a 1.0 date "would be a guess", so the note says
  "in 0.3.1", not "next week". The extension crash fix was left off as too narrow.
- When 0.3.1 ships, change "Current as of 0.3.0" and remove the keymap and status-bar bullets if
  #377 and #378 land (tracked in jasonsmithio/paddleboard#379).

## 2026-10-05

### Header art for the blog, and the hook that uses it

- **Seven header images** in `static/img/blog/`, generated with Higgsfield (Recraft V4.1) in the
  site's own palette on a `#181825` ground: one for the engineering post (`worst-bugs-in-a-fork`)
  and one for each candidate in the Blog posts writing doc (what the beta is for, no analytics on
  purpose, the local model as first-class path, keeping a fork alive part two, sandboxing the agent,
  agent scaffolding). Flat, geometric, text-free, so they sit inside the editor look rather than on
  top of it. PNG at 1600×914 for link cards (~1 MB each), WebP alongside for the page (20–40 KB).
  The 2688×1536 originals are not in the repo.
- **The hook is opt-in and changes nothing until a post uses it.** `image = "img/blog/<slug>.png"` in
  a post's front matter makes that image the post's `og:image` (1600×914, with `imageAlt` as the
  alt) and renders it as a `.post-hero` figure under the header, framed like body images and capped
  at the body's measure. Without the field, every page keeps the shared social card, and the home
  page is untouched. Verified by building with a throwaway post and checking both cases.
- **Jay's standing note, recorded the same day:** he likes the site design and the logo as they
  are. Generated art is additive only; nothing here restyles anything.
- **Correction carried into the writing docs:** the engineering post is *not* live. It was
  unpublished on 2026-08-11 for Jay's rewrite (`00f12aa`) and `/blog/worst-bugs-in-a-fork/`
  returns 404. The checklist and launch-copy docs said otherwise and now say this; the draft is
  in the writing folder as a reference doc.

## 2026-10-03

### Beta launch moved to 14 October 2026, and a coming-soon strip on every page

- Jay pushed the v0.3.0 launch out one week on 2026-10-03, from **Wed 7 Oct to Wed 14 Oct**.
  Still a Wednesday, so the launch plan's timing logic holds unchanged.
- **The date now lives in exactly one place:** `[params.beta]` in `hugo.toml` (`version`,
  `date`, `iso`). `/beta`'s eyebrow is built from it in `beta.html` instead of being typed
  into `content/beta.md`'s front matter. This is the fix the 2026-09-03 entry argued for
  after the wrong date was live for 25 minutes; the date has now moved four times, and
  each move was a hand edit of a page.
- **New: a coming-soon strip under the nav**, on every page, reading
  *// coming soon · v0.3.0 Beta lands Wednesday 14 October 2026 · what beta means →*, the
  whole line linking to `/beta`. Styled as an editor notification line rather than a
  marketing banner: Lilex, the status-bar palette, a hairline below. It sits *below* the
  sticky nav so it scrolls away instead of permanently taxing a phone's height. On a
  phone it wraps to two lines and the link words fold into an arrow.
- **Removing it is deleting one line.** The strip renders only while `params.beta.date`
  is set; on launch day delete `date` and the strip is gone and the `/beta` eyebrow shows
  the version alone. No template edit needed.
- Verified locally at desktop and 375px widths, then live: [#40](https://github.com/paddleboarddev/site/pull/40)
  merged 2026-10-03 at 12:32 PT, the Pages deploy went green, and an external fetch of both `/`
  and `/beta` showed the new date within three minutes. The page's own `date = 2026-09-02`
  front matter is still its publish date and was left alone.

## 2026-09-18

### Beta launch date moved to 7 October 2026

- `/beta`'s eyebrow now reads **Version 0.3.0 · 7 October 2026**, replacing 23 September. It's the only
  public place the launch date appears on the site.
- Go-live was pushed on 2026-09-18. Jay asked for Fri 9 Oct and confirmed the nearest Wednesday,
  keeping the launch plan's Wednesday timing (HN morning, weekday Reddit follow-ups).
- The page's own `date = 2026-09-02` front matter is its publish date and was deliberately left alone.

## 2026-09-03

### Launch moved to 23 September — /beta corrected

- Jay moved the v0.3.0 launch from **Wed 9 Sept to Wed 23 Sept** (2026-09-03) for two
  more weeks of polish. `/beta`'s eyebrow updated from 9 to 23 September.
- ⚠️ **The wrong date was live for about 25 minutes.** `/beta` shipped this morning
  saying 9 September; the move landed the same afternoon. Low blast radius — nothing
  links to it publicly yet — but it is the argument for **not** hardcoding the launch
  date in more places than necessary.
- `cache-control: max-age=600` on that page, so the edge holds a stale copy for up to
  10 minutes after deploy. Verify externally rather than assuming.


### Footer byline carries the personal brand

- `layouts/_default/baseof.html` — "Made by Jason (Jay) Smith" becomes **"Made by Jason
  (Jay) Smith — The Cloud Alchemist"**, part of a wider personal-branding goal. It sits in
  `baseof.html`, so it renders on every page including `/beta`.
- **The epithet is inside the link**, not trailing it — the whole phrase is the identity,
  so the whole phrase points at jasonsmith.io.
- **Em dash rather than the hyphen as typed.** That legal line already separates with
  ` · `, and a hyphen between a name and an epithet reads as a compound surname. Trivial
  to change back if the hyphen is deliberate.

### JSON-LD gains an author

- The home page's structured data described a `SoftwareApplication` with **no person
  attached**. It now carries an `author` `Person`: name, `alternateName` "The Cloud
  Alchemist", `url`, and `sameAs`. That is the machine-readable half of the footer byline
  — what search and answer engines read for authorship attribution.
- ⚠️ **Caught two errors in my own first version before committing:**
  - `sameAs` initially reused `.Site.Params.bluesky`, which is **@paddleboard.dev — the
    product's account, not Jason's**. Asserting a person "is also" a product account is
    exactly the wrong signal for entity resolution, and would have actively worked against
    the branding goal. Removed; only the GitHub profile remains.
  - Dropped `jobTitle`. "The Cloud Alchemist" is an epithet, not an employment title;
    `alternateName` is the accurate field. `jobTitle` is a claim schema.org readers may
    surface as fact.
- ⏸️ **Two easy additions once the URLs are known:** a personal Bluesky/LinkedIn in
  `sameAs`, and an `author` on blog posts — the JSON-LD block is `{{ if .IsHome }}`, so
  articles currently carry none.

## 2026-09-02

### Beta promises page — live at /beta, one week before launch

- **`content/beta.md` + `layouts/_default/beta.html`**, from the 2026-08-11 draft. This
  was a **blocking dependency**: the v0.3.0 release notes, the README and the Show HN
  first comment all link to it, and the plan requires it up *before* launch morning.
- **Its own layout, not `single.html`.** The post template stamps a date, a reading time
  and an "All posts" link — right for an article, wrong for a standing statement. A
  visible date invites "is this still true?", the one doubt this page exists to remove.
  The gutter rail stays, since that is what makes the page look like the product.
- ⚠️ **The draft still said "released 26 August 2026"** — the pre-move launch date.
  Corrected to 9 September in the front-matter eyebrow. Anything else drafted before
  2026-08-14 may carry the same stale date.
- **Linked from the footer's Project column, not the top nav.** `main.css` warns that a
  fifth nav link degrades the strip to scrolling, which can push **Download** off a
  phone — the same reason Blog lives there.
- **Known-issues list swept before publishing**, as the draft demands (it went stale
  once, two of five rough edges fixed two days after drafting). All three still hold:
  unlabelled status-bar icons, 5 catalog MCP servers sharing one generic icon, and the
  keymap selector showing "Zed" — each re-verified against the code today.
- ⏸️ **Open question left for Jay, deliberately not decided:** whether to list
  jasonsmithio/paddleboard#200 (the AI Dock intermittently not opening from the command
  palette). It is unresolved and affects a headline feature, and the page's ethos is
  "we'd rather you read this than discover it" — but it is his call, so it is not in
  the diff.
- ⚠️ **Deploy is not done until the Firebase edge cache is purged** and the page is
  verified from an external vantage.

## 2026-08-24

### setsail card — the modal, without ever pressing deploy

- **`static/video/setsail.{mp4,webm}` + poster**, wired into the `set sail` section.
  7.37s at `SPEED=2.0`; loop seam measured at 0.0004 average luma.
- **Shows both halves of the caption without side effects**: the `Quick deploy` /
  `Rig the pipeline` toggle and the 2x3 platform grid (Cloud Run, AWS Lambda, Vercel,
  Azure, Cloudflare, Netlify). The clip clicks platforms and modes, returns to the
  opening state, and **never presses confirm** — that fetches SKILL.md files into the
  project and seeds an agent thread, and on the Cloud Run path leads to billable
  resources. Everything the caption claims is visible before that button.
- ⚠️ **This card is squarer than its neighbours** — the modal is 1084x918 (1.18) where
  the other clips are ~1.56 — so it renders taller in the two-column layout. Cropping
  wider was tried and rejected: the backdrop is the onboarding page, and a margin crop
  put chopped half-words along both edges, which reads as a mistake.
- Requested 15.8s of source but the take yielded 14.7s, so the clip is 7.37s not 7.9s.
  Harmless here — the end state still matches the start — but another reminder that the
  encoder's output length is not the number you asked for.

### dock card — the agents list, scrolled and looped

- **`static/video/dock.{mp4,webm}` + poster**, wired into the `dock` section. 7.07s:
  the Agents list from Claude / Codex / Copilot / Cursor / Antigravity down through
  ADK / LangGraph / CrewAI / AutoGen / A2A, and back to the top.
- **Verified the loop numerically** rather than by eye — first frame against last
  differs by 0.00017 average luma, so the seam is invisible.
- **Shot the agents list rather than the tab sweep the plan called for.** Two of the
  five tabs are unshootable on a real machine: **MCP Servers** shows personal servers
  (and had a live `Context server request timeout`), **Usage** shows real token counts.
  The caption is about Agents anyway, and eleven agents overflow the modal, so the
  scroll is honest motion.
- **New `SPEED=` in `encode-clips.sh`.** The round trip ran 12s — too long for a card,
  and cutting half of it would have broken the loop. 1.7x keeps both ends.
- ⚠️ **`-t` caps the duration AFTER the speed filter**, so a raw `-t 12` returned 9.57s
  of a differently-framed window. The script now divides by `SPEED`, keeping the
  caller's duration meaning "seconds of the source take" either way. Second time in one
  session that trimming silently produced the wrong length — check durations, always.

### Feature cards can carry video — persona is the first

- **`layouts/index.html` renders `<video>` when a section defines `video`**, and falls
  back to `<img>` otherwise, so the five un-shot cards are untouched. webm `<source>`
  first, mp4 second; `autoplay muted loop playsinline preload="metadata"`.
- **Reduced motion is handled without JS.** Each motion card also emits its poster as
  `.shot-still`, hidden by default and swapped for the clip under
  `prefers-reduced-motion: reduce`. A card that loops forever is exactly what that
  preference is for, and this site carries no JS beyond JSON-LD.
- **New assets:** `static/video/persona.{mp4,webm}` (82KB / 124KB) and
  `static/img/persona-poster.jpg`. 6.5s, cropped to the AI Dock modal so the persona
  rows stay legible at card width (~590px on a desktop layout).
- The clip shows the QA Engineer row flipping from "Add to project" to
  "Installed (Project)" — a starter persona adopted in one click, which is the half of
  the caption a still could never carry.
- ⚠️ **`-ss`/`-t` before `-i` silently mis-cuts these takes.** `screencapture` writes
  variable-frame-rate movies, so fast input seeking lands on the nearest keyframe: a
  6.5s cut came out 7.5s in both encodes. `encode-clips.sh` now seeks after the input.
  Verify the duration of anything it produces rather than trusting the arguments.
- ⏸️ **Unverified:** autoplay and looping in a real browser. The markup, CSS, decode
  and durations all check out, but the pane used for verification reported a 0x0
  viewport, which cannot autoplay. Eyeball before merging.

### models card re-shot — the old asset contradicted its own caption

- Replaced `static/img/models.png` on branch `models-card-refresh` (**uncommitted**).
  1600x1004 as before, downscaled from a 3022x1896 2x capture; 258KB → 156KB.
- ⚠️ **The July asset undercut the caption it sits under.** Captioned *"Every provider
  in one list — including Local Models"*, it showed the model **picker** with
  **Google AI marked `default`** and **Local Models marked ✗ (unconfigured)** — a cloud
  provider as the default, on the card arguing local is first-class. The new shot is
  the **LLM Providers settings page** with Local Models ✓ and no cloud default.
- **Zed now sorts last** in that list (PaddleBoard PR pending on the app side), so the
  card no longer opens on upstream's name.
- **Stays a still, deliberately.** Zoomed, all nineteen providers fit one screen — there
  is nothing to scroll — and expanding Local Models reveals the bring-your-own llama.cpp
  section with an empty `sk-...` **API key field**, which contradicts the local-models
  message. Five video takes established this before the still was chosen.
- No window chrome (traffic lights) because the panel is zoomed. Consistent with
  `dock.png`, which is a bare modal; `hero.png` keeps its chrome. The set already mixes.
- ⏸️ **Follow-ups:** `persona` / `dock` / `setsail` / `sandbox` clips unshot — those four
  have real interactions and stay motion. The `<img>` → `<video>` swap at
  `layouts/index.html:34` still waits on the first real clip. Nothing committed yet.

## 2026-08-11

### The first post is live — and it revealed that syntax highlighting never worked here

- **Published the fork-hygiene engineering post** (#30) at `/blog/worst-bugs-in-a-fork/`, the beta campaign's T-2wk piece. The blog section built on 2026-08-06 had rendered nothing but its empty state until now. 1,725 words, 9 sections; dated the day it merged, per the `--buildFuture` trap.
- **Three mechanical edits during extraction:** dropped the H2 title (`single.html` renders `.Title`, so keeping it printed the headline twice), excluded the draft preamble and the internal notes section, trimmed a trailing horizontal rule.
- **Added a code excerpt** (#31) — the whole configuration both guards need, `RENAME_MAP` and `DELETED_DIRS`, placed against the paragraph that claims those two lists partition the space. **Diffed verbatim against `script/` before committing**, because the post's whole credibility rests on being checkable and a drifted excerpt would undercut it.
- ⚠️ **The excerpt exposed that Chroma highlighting had never actually run on this site.** Hugo defaults `markup.highlight.noClasses` to **true**, so code blocks carried inline **Monokai** (`#272822` on `#f8f8f2`) — a brown-black box in a blue site, exactly the foreign-element problem the section was built to avoid. Meanwhile `main.css` already had `.post-body .k` / `.c1` / `.s2` rules mapping tokens onto the editor's colours, **dead since the section shipped** because no post had a code block to reveal them. `noClasses = false` activates them.
- **Also mapped `.nv`** (shell variable names), which was missing — without it the array names the excerpt is *about* rendered as plain body text while their comments and strings were coloured.
- ✅ **Verified live, not locally:** background `#1e1e2e`, comments `#6c7086`, strings `#a6e3a1`, variables `#89b4fa`; the block scrolls inside itself at 1280px and 375px, and the page scrolls horizontally at neither.
- ⚠️ **Polling "the latest run" right after a merge races the workflow's creation.** A deploy check reported success for the *previous* run because #31's had not been created yet, and the verification off the back of it tested the old page. Caught because `<pre>` count was 0 while the arrays looked present. **Poll by run ID, or match the run to the merge commit.**
- ⚠️ **A layout measurement taken while the browser pane was collapsed reported `pageOverflow: true` with `clientWidth: 0`.** Re-measured with a real viewport rather than acting on it — there is no overflow. A zero-width viewport invalidates every layout number, not just that one.
- **Both commits are unsigned** — gpg-agent was not cached, per the standing decision not to rewrite merged history to re-sign.

## 2026-08-08

### Verified the blog section against the live site, and fixed the share card it left behind

- ✅ **Mobile is now visually verified** — the flag this section shipped with on 2026-08-06, when headless Chrome couldn't emulate a device. Checked in a real emulated viewport at 375px: **Blog correctly absent from the nav, Download intact**, Blog present in the footer's Project column, and `scrollWidth == clientWidth` with zero elements extending past the viewport. That last check matters because this page has shipped sideways-scroll bugs twice before.
- **The breakpoint is `max-width: 900px`, so Blog is hidden *at* 900, not below it.** The original recap said "below 900px" — off by one pixel, harmless, but the media query is the authority. Visible from 901px up; confirmed at 1280.
- ⚠️ **`single.html` had never rendered a real post anywhere** — the section shipped with no content, and the one preview attempt produced nothing because of the future-date trap. Exercised it locally with a throwaway post covering headings, lists, a blockquote, inline code and a Rust fence: rail gutter, reading time, Chroma classes, the all-posts link and the download CTA all render; the list page drops its empty state; the post appears in `blog/index.xml`.
- ⚠️ **Found a real bug that only shows up once a post exists: `twitter:description` was hardcoded to the site description** while `og:description` was correctly per-page. Anything preferring Twitter-card tags — Slack, Discord and LinkedIn unfurlers — would have described the product on a link someone shared to read the post, which is the exact failure the og: work was meant to prevent. One-word fix (`$desc`), verified per-page on a post and still site-level on the home page.
- **Note for the day the post lands:** the deploy still runs `hugo --gc --minify` with no `--buildFuture`, so a future-dated post silently does not appear. Date it on or before the merge day.

## 2026-08-06

### A blog section, built for the beta engineering post — scaffolding only, nothing published

- **The site had no blog at all.** `content/` held exactly one file (`_index.md`) and `layouts/` had only `index.html`, `robots.txt` and `_default/baseof.html`. Adding `list.html`, `single.html`, a `content/blog/` section, a nav entry and post styling is what "put the post on paddleboard.dev" actually costs — worth knowing two weeks before the launch rather than the morning of.
- **Built from the existing tokens, not a new palette.** The whole character of this site is that it looks like the editor; a stock Hugo article page would read as a different site bolted on. Posts keep the `.rail` line-number gutter, the `// ` comment eyebrow, Lilex for headings/code/metadata, and Chroma classes mapped onto the app's own syntax tokens so a code block here is coloured exactly like the same code in PaddleBoard.
- **Body copy is Plex at 68ch, deliberately not Lilex.** Long-form is the one place on this site where reading comfort outranks the monospace look.
- ⚠️ **The nav gained a fourth link, which is the exact case `main.css` warned about** — *"if a fifth link is ever added the strip degrades to scrolling"*, and a scrolling strip can push **Download** out of view on a phone. Rather than let that happen, **Blog is hidden below 900px** and lives in the footer's Project column instead. It's the only nav item that isn't a conversion path, so it's the one that yields.
- **Per-page `og:description` and `og:type: article`.** Every page previously shared the home page's description, so a shared post link would have described the product instead of the post — the whole reason someone clicked. Also emits `article:published_time`, and an RSS `<link rel="alternate">`.
- ⚠️ **The deploy runs `hugo --gc --minify` with NO `--buildFuture`, and Hugo silently drops future-dated content.** A post dated 11 Aug merged on 10 Aug simply will not appear — no error, no warning, a successful deploy with a missing post. Found by accident when the preview build produced no post page. Set a post's `date` to on-or-before the day it is merged.
- ⚠️ **Mobile is NOT visually verified.** Headless Chrome's `--window-size` does not emulate a device, so `<meta viewport>` isn't honoured and captures clip — the *existing, known-good* home page clips identically at 390px, which is how the artifact was identified rather than "fixed". Check on a real device or with DevTools emulation before merging.
- **Nothing is published.** No post content is committed; the empty state renders "Nothing published yet." Merging deploys the section, not the post — the deploy workflow is `push: [main]`.

## 2026-07-30

### Give the site a share card

- **Found while answering a different question.** Jay asked where the *GitHub* social preview gets uploaded; checking that turned up a bigger gap on this side — **the site had no `og:image` at all**, and `twitter:card` was `summary`.
- **Why that mattered more than the GitHub one.** The launch plan is Bluesky/Mastodon + LinkedIn, and the link being shared is mostly **paddleboard.dev**, not the repo. With no `og:image` those posts render as a bare text card. The weakest possible presentation, on the exact surface the launch runs on.
- **Reused the app repo's card** rather than making a second one — `assets/branding/social-preview.png` → `static/img/social-card.png`. It was already built at 1280×640, which is exactly the ratio a large summary card wants, so the GitHub preview and the site share card are now the same image.
- ⚠️ **`og:image` must be an absolute URL.** Every consumer silently drops a relative path, and the result is indistinguishable from having no card — nothing warns, the tag is simply there and ignored. Used Hugo's `absURL`, and verified the built HTML emits `https://paddleboard.dev/img/social-card.png` rather than `/img/...`.
- ⚠️ **`summary` → `summary_large_image`.** The old value renders a small square thumbnail, which crops a 2:1 card into nothing useful. Having the image without this change would have looked broken rather than absent.
- Added `og:image:width`/`height` (lets consumers reserve layout before fetching) and `:alt` on both tag families.
- Lives in `baseof.html`, so every page gets the card, not just the home page.

## 2026-07-29

### Fit the nav on a phone, and stop the hero shot running off

- **Two more mobile issues from Jay, both on surfaces the earlier fix touched.** Same day as the sideways-scroll fix below, which is worth noting: that fix stopped the *page* moving but did not make the nav usable.
- ⚠️ **"Let the strip scroll" solved the wrong half of the nav problem.** It removed the page-level overflow — the actual defect — but left `Download` rendered off screen, cut mid-word at 375px. The one item on the strip that has to be visible was the one you had to swipe to find, and "it's repeated in the hero below" was reasoning about the fix rather than about the user. Jay's ask was explicit: shrink it to *fill* the screen.
- **The wordmark is what buys the room.** Measured: the brand cell was 143px of the 436px the strip needed, ~100px of that the "PaddleBoard" text at 13px — more than any two links, and redundant with the h1 directly beneath it. Hiding the span below 900px and trimming link type (12.5→12px) and padding (11→9px) brings the strip to 320px at a 320px viewport.
- **`flex: none` was the reason it didn't fill.** With the links sized to content, `margin-left: auto` on Download had no free space to consume, so the strip ended 60px short of the right edge — it fit, but with a dead gap, which is not what "fill the screen" means. `flex: 1 0 auto` grows the row to fill while refusing to shrink below content width; plain `flex: 1` would let the links compress into each other on a narrower phone.
- **`overflow-x: auto` deliberately kept** as a fallback rather than deleted. It is no longer the mechanism, but it means a fifth nav link degrades to a scrolling strip instead of pushing the page sideways again.
- **The hero shot was inheriting the desktop treatment.** `border-right: 0` and `border-radius: 6px 0 0 6px` — the intentional right-edge bleed, since the page is not centred. At 1280px the cut edge reads as composition; at 375px there is no width left for the eye to infer the image continues, so it just looks broken. Gave it a 20px right inset matching `.inner`, all four borders, and a full radius.
- **Verified by measurement, not eyeball:** no horizontal overflow at 375px or 320px (`nav-inner.scrollWidth == clientWidth`, `document.scrollWidth == viewport`), Download flush right at both, and desktop confirmed unchanged at 1280px — wordmark back, `border-right: 0`, `radius: 6px 0 0 6px`.
- ⏸️ **Not fixed, and worth a decision:** a 1600×1004 desktop screenshot displayed at 301px is illegible on a phone — contained now, but unreadable. Every product shot on the page has this problem. The options are a phone-specific crop of each shot, or accepting them as texture rather than as evidence.
- 📸 **Tooling note, same class as the cached-CSS trap below:** the browser pane reported itself hidden, which silently suspends `window.scrollTo` — it returned `scrollY: 0` with no error while the page was 8012px tall. Shifting the document with a temporary negative `margin-top` got the off-screen element into frame for a screenshot. A scroll that reports no movement is worth reading as a stuck pane, not a mis-measured offset.

### Stop the page scrolling sideways on a phone

- **Jay found it on his own phone** — "you have to scroll a bit to the right to see the whole screen" — and guessed it was not an issue. It was: horizontal scroll on mobile is a real defect, and mobile-usability problems surface in Search Console, which matters on a domain with deliberate SEO standing.
- **Measured rather than guessed.** At 375px the document was 436px wide — 61px of overflow — and walking every element for `right > viewport` pinned it on the nav: brand + Features + Docs + GitHub + Download in a non-wrapping flex row simply do not fit a phone.
- **Fix: let the tab strip scroll, not the page.** `overflow-x: auto` on `.nav-inner` below 900px, scrollbar hidden, links `nowrap`. That is also what an editor's tab strip does when tabs outrun the window, so the fix is on-brand rather than a patch. Download drops out of first view but is repeated in the hero immediately below.
- **Verified at 375px and 320px:** `document.scrollWidth` equals the viewport at both, so no page-level horizontal scroll; the strip carries the overflow internally (436px inside 375px).
- ⚠️ **Process note:** the first verification said the fix had not worked — the browser was serving cached CSS (`overflow-x: visible`). Confirm the *computed* value changed before concluding a CSS fix failed.

### Rebuild the home page as an editor-native design

- **Ported the approved prototype into the real Hugo templates.** The diagnosis was structural: centred hero + radial glow → eyebrow pill → 999px buttons → three-across icon-card grid → CTA band, in a `-apple-system` stack. That is the default shape of an LLM-generated dev-tool page, so **most of this change is deletion.**
- **Type and colour are the product's own.** Lilex + IBM Plex Sans (what `.ZedMono`/`.ZedSans` resolve to) self-hosted from the app's OFL files with licences; every colour lifted from `paddleboard.json`. That makes "editor-native" literal, and costs nothing — the page and the screenshots inside it now agree rather than merely coordinate.
- **The device:** a line-number gutter down the page, section labels coloured as real syntax tokens, and the app's status bar as the final line (static, not fixed — a pinned bar is a real cost on a phone).
- **Six narrative sections replace ten icon cards**, each anchored to a real v0.2.0 screenshot shot against `samples/demo`. Copy lives in `hugo.toml` under `[[params.sections]]` so wording stays editable without touching markup. Scion is last and deliberately quieter (muted label, dashed rule, "add-on" in the label) because it is opt-in and self-installed.
- **Preserved deliberately:** every SEO surface (title, description, keywords, canonical, OG/Twitter, `SoftwareApplication` JSON-LD, `robots: index, follow`), the keyword-bearing prose section from `content/_index.md`, all footer attribution, and the release CTAs from PR #22. The ten feature descriptions survive as a dense two-column list rather than a card grid, so no content was lost.
- 🐛 **Two bugs found by measuring rather than looking**, both of which would have shipped silently: `overflow:hidden` on `main` (added to clip the gutter) made it a scroll container and **broke in-page anchors including the nav's own `#features` link**; and flipping alternate rows with `order` left the screenshot in the narrow `7fr` track, so **every other image rendered 22% smaller** (measured 457/587, now uniformly 587).
- **Fidelity call:** the gutter was first a repeating CSS gradient — cheaper, no DOM — but it renders as tick marks, and "line numbers" is the entire device. Reverted to real numbers, clipped.
- **Re-verified the prototype's specificity trap** (`.feat p` at `0,1,1` beating `.tok-kw` at `0,1,0`, which silently greys every token). All six colours compute correctly; the CSS carries a comment explaining why that specificity is load-bearing.
- Shipped as [PR #23](https://github.com/paddleboarddev/site/pull/23), not merged — this one changes what every visitor sees and wants a look on a real screen first.
- **Follow-ups:** `/update-site` still writes an `icon` field nothing renders and knows nothing about `[[params.sections]]`. The "Also in the box" list is the most likely cut — it preserves content and SEO but is not in the approved design, and is one `{{ range }}` to remove.

### Point every call to action at the signed release

- **The page contradicted itself.** The hero read `alpha (build from source)` with a primary button of **Get the source**, and the **header nav's primary button said the same** — while the CTA band at the foot of the same page correctly described a code-signed, notarized macOS build. The top told visitors to compile it themselves; the bottom offered them a binary. PR #20 fixed the band and missed the other two. The "alpha" framing stopped being true at **v0.1.14**.
- **All three primary actions** (nav, hero, band) now read **Download** and point at `releases/latest`. The eyebrow states the real status: `v0.2.0, signed & notarized`.
- **Intentionally preserved:** the hero's secondary **Read the docs** button, and the **GitHub** nav link — people who want to build from source still reach the repo in one click, so nothing was lost by demoting "Get the source".
- **JSON-LD `downloadUrl`** moved from the repo root to `releases/latest`, so structured data describes the artifact rather than the source tree.
- **Verified against the live release rather than assumed** — this mattered because the version number now appears in the hero: `v0.2.0` is public, not a draft or prerelease (published 2026-07-21); `releases/latest` returns 200; assets are `PaddleBoard-aarch64.dmg` (161 MB) and `paddleboard-linux-x86_64.tar.gz` (163 MB), so both the signed-macOS and Linux-tarball claims hold. Clean `hugo --gc --minify`; rendered output has three `releases/latest` links and zero occurrences of "alpha (build from source)", "Get the source", "binaries are on the way", or "Gatekeeper bypass".
- ⚠️ **Process note:** I first reported this as "the notarization copy never reached main" from a stale `origin/main` I had not fetched. That was wrong — #20 merged (`9802aee`). Reading the live page is what found the real, narrower defect. **Fetch before asserting what is deployed, or just read the deployed page.**
- Shipped as [PR #22](https://github.com/paddleboarddev/site/pull/22); deploys to paddleboard.dev on merge. Independent of the redesign — it fixes copy that is wrong for every visitor today.

### Product screenshots, and the three defects taking them exposed

- **Scope granted by Jay, narrowly:** capture PaddleBoard screenshots for these assets only, nothing else on the machine. Implemented as window-scoped capture — enumerate via `CGWindowListCopyWindowInfo` (a `swift` one-liner; no pyobjc here), filter to windows owned by PaddleBoard, then `screencapture -o -l<windowID>`. **No full-screen capture was ever taken**, so nothing else on his desktop could enter frame. Recorded in [[feedback-marketing-screenshot-access]].
- **Apple Events are blocked on this Mac** (`-1743`), so windows cannot be positioned or clicked by script, and the CLI has no flag to open a panel. Editor shots were driven via `Contents/MacOS/cli <path>`; every panel shot needed Jay to open it. That split — he clicks, I frame and name — worked well and is the pattern to repeat.
- **Shot against `samples/demo` only**, so no private repo, path, or account appears. One redaction was needed: the Usage tab renders `/Users/jaysmith/...`, painted out with the modal's own sampled background before cropping.
- **Six sections now carry real assets:** hero (editor), persona (AI Dock → Personas), models (18 providers with Local Models in the same list), dock (AI Dock → Agents), sandbox (Sandbox Backend, cropped), setsail (six platforms). MCP-tab variant kept in `alt/`.
- 🐛 **Photographing the product found three defects that reading code had not:**
  1. **"Zed Agent" led the Agents tab, described as a "First-party agent"** — true for Zed, false for a fork, and the first thing a visitor would see in the flagship panel. Fixed in app [PR #111](https://github.com/jasonsmithio/paddleboard/pull/111): moved below Antigravity, reworded. **Antigravity turned out to already be in the catalog** — it was simply below the visible fold.
  2. **My own sandbox copy overclaimed.** "Zero setup" — but the modal shows the built-in microVM tier covers *one-shot commands only*; services, sandboxed MCP and REPL kernels still need Podman. Copy narrowed to match, with a comment recording why so it cannot drift back.
  3. **Usage tab rejected as a section**: `Today 0`, `7 days 0`, three provider rows of zeros. The image argues against the feature it illustrates. Capability stays legible via the AI Dock tab strip.
- **Scion added as a deliberate final section**, styled quieter than the built-ins (muted label, dashed rule, "add-on" in the label) because it is opt-in and self-installed via `go` — presenting it alongside built-ins would promise a one-click experience that does not exist. Jay's call, explicitly reversible.
- **Prototype is complete and live** at `jasonsmithio/paddleboard-demo` (GitHub Pages, `noindex`). ⚠️ **The Pages site is publicly reachable even though the repo is private** — unlisted, not secret.
- **Open:** `persona` and `dock` are now both AI Dock modal shots and may read as similar frames down a scrolling page. Next real work is porting the design into the Hugo templates — everything so far lives outside this repo.

## 2026-07-28

### Redesign direction settled, and a first prototype to react to

- **Diagnosed *why* the site reads generic**, which Jay had summarised as "looks like a generic OSS site made by Claude." Reading the actual layout/CSS: centered hero + radial gradient glow, eyebrow pill, `border-radius:999px` buttons, a three-across icon `feature-card` grid, everything inside a centered ~1080px container, a `cta-band` before the footer, and a `-apple-system, BlinkMacSystemFont…` font stack. That is the full default shape of an LLM-generated dev-tool page — **so most of the fix is deletion, not addition.**
- **Direction chosen (Jay): product-led + editor-native. Typography and product shots only** — no illustration, no commissioned mark, no designer. The logo is already the work of a human designer and stays as-is.
- **Typography answer came free.** The editor renders in **Lilex** (mono) and **IBM Plex Sans** — the real identities behind `.ZedMono`/`.ZedSans` — both OFL, both already in the app repo's `assets/fonts/`. Using them makes "editor-native" literally true rather than a mood, at zero licensing cost.
- **Prototype A built** (`prototype-a.html`, self-contained, fonts embedded): tab-strip nav, a line-number gutter running the page height, section labels coloured as **real syntax tokens** pulled from `paddleboard.json` (keyword/function/string/type/number), a fixed status-bar footer mirroring the app's own, left-aligned hero with the shot bleeding off the right edge, and alternating feature sections. Gone: glow, eyebrow pill, pill buttons, icon-card grid, CTA band, reflexive centering.
- ⚠️ **Caught only by reading computed styles:** the syntax-token colours were silently dead on the first build — `.feat p` sets the muted prose colour at `0,1,1` specificity and beat `.tok-kw` at `0,1,0`, so every label rendered grey and the page's signature device simply wasn't there. It looked fine in a screenshot. The CSS now carries a comment explaining why that specificity is load-bearing.
- **Blocking dependency:** the five product screenshots. The campaign plan schedules them at T-2 (week of Aug 4), but this direction depends on them *now* — capture has to move earlier. Open question with Jay: whether he shoots them or grants scope for me to (my app-driving permission is Glowup-scoped and marketing capture sits outside it).
- **Not yet decided:** hero mono at 68px (striking vs too much), whether the gutter reads as intentional, whether the status bar earns its permanent 34px. Nothing merged — the prototype lives outside the repo pending Jay's reaction.

## 2026-07-20

### Correct release status and add a first-launch feature card

- **Fixed a materially wrong CTA band.** `layouts/index.html` still told visitors PaddleBoard "built from source today — released binaries are on the way" and that builds "aren't notarized by Apple yet, so distributed macOS apps will need a Gatekeeper bypass." All untrue since **v0.1.14** — every release publishes a signed, notarized macOS DMG plus a Linux x86_64 tarball. Verified against the actual published release assets before rewriting. The primary button was also sending people to build from source; it now points at Releases and reads **Download**.
- **New feature card** (`hugo.toml`): *🎨 Ready from first launch* — PaddleBoard's own default theme, onboarding that connects a model (locally with no API key, or bring your own), and a short guided tour. The v0.2.0 headline.
- **Intentionally left alone:** the `version` param (`publish-public.sh` bumps it at release time, and the `v0.2.0` tag isn't public yet), the tagline/subtitle/SEO params (the README's pitch didn't drift), and all layout/CSS.
- Built clean with `hugo --gc --minify` (4 pages, no warnings). Shipped as [PR #20](https://github.com/paddleboarddev/site/pull/20); deploys to paddleboard.dev on merge.

## 2026-07-05

### Add maintainer credit to the footer

- Added "Made by [Jason (Jay) Smith](https://jasonsmith.io)" to the footer's legal line in `layouts/_default/baseof.html`, appended to the existing copyright line with the same ` · ` separator style used for the version badge.
- Built locally with `hugo --gc --minify` (4 pages, no errors) and confirmed the credit renders in `public/index.html` with the link pointing at https://jasonsmith.io. `public/` is gitignored (built by CI on deploy), so the change is template-only.
- Shipped as [PR #17](https://github.com/paddleboarddev/site/pull/17).
