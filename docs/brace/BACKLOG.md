# BACKLOG — BRACE

Raw reservoir of every idea/feature envisaged. Never purged — enriched and
archived. Statuses: `[ ]` to do · `[~]` in progress · `[x]` done · `[-]`
abandoned. Effort S/M/L, value ⭐–⭐⭐⭐.

## Open

- [ ] **Rebrand BRACE's look, by impeccable's standards** (L, ⭐⭐⭐) —
  decided 2026-12-15 by the owner. The identity delivered on 2026-11-27 is
  not settled: BRACE's look is redone following impeccable's
  recommendations (its paper is the same warm cream impeccable flags), and
  the brand must be flawless before it is offered to clients. Then it
  dresses the agency's house style and the portfolio (below), and the
  logo, avatar and share image go on the README and GitHub. 2026-12-15:
  the November look and its renders removed for a clean base, the logo
  family archived in `docs/brace/brand/archive/2026-11-27/`.

- [ ] **The client space, redesigned** (M, ⭐⭐) — raised 2026-12-15 by
  the owner during the look rebrand. The page should carry a visible
  "client space" title (in the working language), not only the brand's
  name. And it needs a real redesign: the owner finds it not very
  aesthetic, and it does not feel like a client space yet. Goes with the
  house style below, once BRACE's new identity is settled.

- [ ] **The agency's house style, redesigned** (M, ⭐⭐) — surfaced
  2026-12-07 when the impeccable skill reviewed the 1.2 trial's decks and
  documents. Already fixed: small labels grown and less tracked, title
  emphasis set in roman, the "BRACE" kicker removed from documents. Left:
  the warm cream paper (`--paper`, `--paper-2` in `deck.css` and
  `doc.css`) reads as the default "tasteful AI" surface; choose the
  agency's palette deliberately, then check the decks, documents and
  client space again with impeccable (a client's brand still dresses them
  through `brand.css`). Waits for the rebrand above: the house style
  becomes BRACE's identity once it is settled. The portfolio always
  wears BRACE's identity, never a client's (owner, 2026-12-15).

- [x] **Brand agency: what the 1.2 trial left open** (M, ⭐⭐⭐) — surfaced
  2026-12-07 when closing BRACE's own 1.2 brand mission (the lessons
  already fixed are in `JOURNAL.md`, 2026-12-07). (1) **Working files in
  git**: the creative director's screenshot folders (`*-draft*`, 17 MB)
  and `docs/brace/agents/designer/files/` (20 MB, copied into `brand/` at
  the delivery) are left untracked; the skill must keep them out of git
  itself, like `brand/sources/`. Fixed 2026-12-15: `render.py sources`
  also ignores them, run before the first draft is shot; the 1.1
  screenshots committed on 2026-11-06 stay in git. (2) **Tokens**: about 66 M tokens and
  31 dollars over the three measured sessions (creative routes,
  refinement, handover), the look alone above the 20 to 35 M the proposal
  announced; Julie's context grew from 93k to 175k per request. Run the
  team's work outside her session, `/clear` between meetings, fewer
  creative-director rounds in one live meeting (four at the handover),
  a lighter `track` skill loaded at every session. Done 2026-12-15:
  agents return a path and a summary, one review per live meeting, a
  lean resume; the lighter `track` goes to "Lighter files read at every
  session". (3) **Slide types**:
  persona portraits, a timeline, a first-class before/after of images. Done
  2026-12-15: `persona`, `timeline`, `before-after`.
  (4) The portfolio question at the first contact was confusing, and the
  portfolio does not wear the brand. 2026-12-15: nobody remembers what confused;
  the question was rewritten in plain words (what, why now, what each
  answer changes), one wording instead of two, asked with the language
  question and never in the middle of a brand meeting. The portfolio
  wears BRACE's identity once it is settled (owner, 2026-12-15), with
  the house style. (5) The 1.1 minutes are titled
  "Compte rendu du rendez-vous N": retitle them. Done 2026-12-15. (6) The trial's voice
  edits to `README.md` and `.claude-plugin/marketplace.json` wait for the
  1.2.0 release, with the logo. Shipped in 1.2.0 (2026-12-15), the logo
  waits for the rebrand.

- [x] **Brand decks and documents: four rendering gaps seen at BRACE's
  handover** (S, ⭐⭐) — surfaced 2026-11-23. The palette slide prints
  ratios against pure white and black, not the brand's paper and ink; the
  type slide shows its second font as body text (a mono pair puts the
  paragraph in mono); the mood grid crops wide images into squares;
  `render.py doc` shows no images, so guidelines and brand board carry
  none. Worked around with a deck theme (`deck-theme.css`) and slide
  splits. Also: on a light remark ("slightly too grey") the agency
  retouched the whole page; say in `references/adjustments.md` that a
  light intent gets a light retouch, the validated version staying the
  reference. Fixed 2026-12-15, the light-retouch rule included.
- [x] **Mood slide: reference cards look like missing images** (S, ⭐⭐) —
  surfaced 2026-11-18 at the creative meeting of the BRACE rebrand. In
  code mode the `mood` slide's `@ref` cards keep a tall empty white area
  under the text, so the client asked whether images failed to load. Fix
  the layout in `render.py` / `deck.css` (cards sized to their content,
  or a flat-colour / type-specimen block in the empty area). Also: the
  creative deck went to `presentations/04-creation/` while the spec fixes
  creation at `05-creation`; check how `render.py` picks the folder.
  Same family, found at the refinement: `@image` uses `object-fit:
  cover` in a square tile with the exploration placeholder printed over
  it, so logo SVGs, the 16 px zoom and application PNGs come out cropped.
  The refinement needs a whole-image block (contain, no placeholder) or a
  two-SVG `logo` slide to show both directions side by side.
  2026-12-07: SVG and PNG images are now shown whole (`contain`) and the
  placeholder no longer shows behind them. 2026-12-15: the cards' mark
  fills the empty area, a `logo` slide takes two SVGs side by side, and
  the folder number belongs to the phase (`05-creation` even without a
  naming meeting).

- [ ] **Folder organisation and a default `ARCHITECTURE.md`** (M, ⭐⭐⭐)
  — surfaced 2026-12-15. BRACE knows how to sort and tidy a project's
  folders. Every tracked project gets an `ARCHITECTURE.md` by default
  (today optional, asked at bootstrap for a complex project), instead of
  that knowledge sitting in `CLAUDE.md`: for code, the architecture as
  today; for every project, code or not, how the folder is organised, the
  sorting rules, and where each kind of thing goes. BRACE reads it before
  filing anything and proposes a tidy when the folder drifts from it. To
  settle: what moves out of `CLAUDE.md`, how existing projects get one
  (the re-prompt infra), and how tidying is proposed (never a silent
  move).

- [ ] **Sub-projects as self-contained leaf projects** (L, ⭐⭐⭐) —
  surfaced 2026-12-15. A sub-project holds everything that concerns it
  and only it (its own status, journal, decisions...), which lightens the
  parent: the parent keeps what is shared and a one-line pointer per
  sub-project. A session opened in a sub-project works fully and inherits
  from the parent (conventions, glossary, brand, architecture); a session
  opened in the parent spots from the context (files touched, what the
  user says) which sub-project the work is in, and writes there. Revises
  the "never the full nine files" rule of `references/subprojects.md`.
  To settle: which files a leaf gets, what is inherited and how (read the
  parent's files, never copy them), how the parent's view is rebuilt
  (portfolio, `SUBPROJECTS.md`), the move of existing sub-projects, and
  the token cost of reading two levels at session start.

- [ ] **Claude Code's memory and BRACE: to discuss** (?, ⭐⭐) — surfaced
  2026-12-15. Claude Code's auto memory is per project, machine-local and
  Claude-only; it overlaps BRACE for project facts and complements it for
  the user's own preferences. Kept on for now. To weigh: switching it off,
  moving the preferences to the global `CLAUDE.md`, or a BRACE-owned
  user-preferences file in `~/.brace/` that Antigravity would read too.

- [ ] **Lighter files read at every session** (M, ⭐⭐⭐) — surfaced
  2026-12-15, widens "Tidy a bloated `AGENTS.md`" and "Lighten the files
  before `brace:design`". Every file loaded when a session opens costs
  tokens in every session (`AGENTS.md`/`CLAUDE.md`, the skill, the hook
  messages, the `STATUS.md` frontmatter). (1) A review BRACE can run on
  them: remove what no longer serves, shorten sentences, make the whole
  concise, moving rather than deleting what belongs elsewhere. (2) A rule
  checked before every write: only what is needed, said concisely. Ties
  in with the "Optimize tokens" principle and the 1.2 token readings.

- [ ] **Help the user get the most out of their AI** (L, ⭐⭐⭐) — surfaced
  2026-11-07 at meeting 3 of the BRACE rebrand. People know their AI can
  do a lot, but often not how to use it best, what is possible, or how it
  fits their needs. BRACE already proposes tools at the right moment (the
  superpowers plugin for phases, the Apple Reminders tool, a glossary, the
  brand agency); the idea is to go further. When it proposes a tool,
  BRACE presents it quickly with its advantages and drawbacks, if any,
  based on facts: a short up-to-date research (the analyst) so what it
  says stays current, and feedback from people who use it. Stays within
  the brand: it reads the project first, proposes rarely and only what
  is useful ("stay light"), the user decides. Nothing in public texts
  until shipped; the manifesto only says what exists today. The tools
  named above are examples: BRACE proposes others and will propose more.
  Probably needs one document in BRACE that lists every tool it can
  propose (what it is, when BRACE offers it, its pros and cons), kept as
  the single source the skills read and the user can browse.

- [ ] **Brand: work alongside an existing agency or the user's own docs**
  (M, ⭐⭐⭐) — surfaced 2026-11-06 at meeting 2 of the BRACE rebrand.
  BRACE backs the user up, it does not have to replace a real agency. The
  user may bring brand documents they or an agency already made: `brand`
  takes them in, keeps what holds, and builds only the rest. A second use:
  checking that the project keeps following an existing branding (beyond
  the voice drift hook). How documents come in and are marked as
  "provided", to design first.

- [ ] **BRACE on social networks** (S, ⭐⭐) — surfaced 2026-11-09 at the
  1.1.0 release. BRACE has no social account yet, so the short social post
  in the rebrand announcement
  (`docs/brace/agents/copywriter/2026-11-07-announcement.md`) waits. To
  discuss later: which networks, under what name, who posts, and whether
  `brand` should one day help a client open theirs.

- [ ] **Several agents per trade, working routes in parallel** (?, ⭐⭐) —
  surfaced 2026-11-09 during the 1.2 design. A question to weigh: one
  `copywriter` or `art-director` per route, run in parallel, instead of
  one agent doing every route in turn. Weigh speed and route diversity
  against tokens.

- [ ] **Lighten the files before `brace:design` (1.3)** (M, ⭐⭐) — surfaced
  2026-11-09. Before the design work, trim the README and the other heavy
  files where possible.

- [ ] **BRACE in the Claude plugin directory** (S, ⭐⭐⭐) — surfaced
  2026-11-08. Community listing after a basic automated review, "Anthropic
  Verified" after a further quality and safety review (no guarantee).
  Submitted from the developer portal (paid plan; check the current route
  on Anthropic's site first). No plugin installs itself for everyone: the
  listing makes BRACE findable and one click to install. After 1.1, once
  the README and manifests are polished.

- [ ] **BRACE in Claude Code inside the Claude desktop app** (M, ⭐⭐) —
  surfaced 2026-11-08. A way to reach people who never open a terminal,
  the wider audience of the new brand. Check first what works there:
  hooks, the `/clear` and `/exit` instructions, opening pages,
  notifications, the Calendar tool.

- [ ] **A writing skill (to think about)** (?, ⭐⭐) — surfaced 2026-10-22
  in the first brand session. Rules that make writing more human and carry
  the voice of whoever speaks: no slash, no semicolon, no vertical bar in
  prose (tables and where truly needed excepted), no long dash, and more
  to find. Would apply the project's `VOICE.md` when there is one. Scope,
  and how it relates to `brand`, to discuss first.

- [ ] **All BRACE session messages in one file** (M, ⭐⭐) — surfaced
  2026-10-20 in the first brand session. The hook messages and fixed
  questions are the brand's most heard voice but are scattered in the
  scripts. Gather them in one catalogue the hooks read (Bash 3.2, stdlib,
  self-relative, like the i18n catalogues), then list that one file as a
  brand touchpoint so the voice check covers it. Hook tests that assert
  message text move with it.

- [x] **Brand: fixes found by the first real brand session** (M, ⭐⭐⭐)
  — surfaced 2026-10-19, fixed on `feat/brand` 2026-10-26 (agents write
  in their own folder through a hook, analyst browser, touchpoints from
  list items, and the owner's notes answered by the agency rewrite). (1) The analyst
  runs in the background, and a background agent cannot ask for a
  permission: its writes to `docs/brace/agents/analyst/` were all denied,
  so it returned its reports as text and the brand skill saved them. Fix
  so the reports land without a prompt (or the skill saves them by
  design). (2) It cannot read pages its fetch tool is refused (Reddit,
  some help pages): let it use a browser when one is available (Claude in
  Chrome on Claude Code), and say so when none is. (3) The touchpoints
  helper reads every backticked text in the section, so a file named in a
  note there (say the voice file) becomes a touchpoint: read list items
  only, or say so in `references/strategy.md`. (4) The owner also noted
  several small issues in how the skill runs during that session: to
  collect from them at the next session, never reconstructed by guess.
  Each fix needs a workable solution, discussed first.

- [x] **Brand agency: minor findings from the final review** (S, ⭐) —
  surfaced 2026-10-26 on `feat/brand`, fixed 2026-11-02. (1) A fake project nested inside
  another agent's folder lets an agent write there (the marker is found
  with `rfind`): reject a path where the marker appears twice. (2) The
  code in `~/.brace/language.txt` is used as a catalogue path unchecked
  (falls back to English). (3) A `language:` line separated by a tab is
  not matched by BSD sed. (4) The notification text only strips double
  quotes, a backslash would break the AppleScript. (5) The creative
  director's "rendering not checked" verdict is not handled in
  `references/backstage.md`.

- [x] **Brand agency: fixes from the real trial on Claude Code** (M,
  ⭐⭐⭐) — surfaced 2026-11-01, fixed on `feat/brand` 2026-11-02 (spec
  `docs/superpowers/specs/2026-11-02-brand-trial-fixes-design.md`; the
  deck assembly by an agent is split out below). The first full mission (workshop to
  delivery) on a throwaway project with `--plugin-dir`. Before the 1.1.0
  release. (1) **No notification**: the final presentation was filed
  with `cp draft.html <date>-strategy.html` in Bash, and the
  `PostToolUse` hook only watches `Write` and `Edit`. Either file it with
  `Write`, or watch `Bash` too. The notification itself works: the hook
  run by hand on the trial deck showed it. (2) **Language**: the decks came
  out in English (`language.txt` is `en`) while the owner spoke French,
  and `brand` drifted into English in its progress messages. Ask at the
  workshop, pre-filled, for two languages: the working language (workshop,
  decks, documents) and the brand's language (tagline, public texts).
  (3) **Say up front** what the mission is: the five steps, about an hour
  of active time, what needs the owner and what runs alone, and a
  measured token range. Measured on this trial: about 14 to 15 M tokens
  read (98% from cache) and about 115 k written; the four agents are only
  5% of it, the main conversation 95% (87 calls, context growing from 76 k
  to 232 k). (4) **Token diet**, from that measure: move the deck
  assembly and the rendering check (screenshots read one by one) to a
  Sonnet agent, cut main-conversation round trips, avoid re-reading whole
  references at each step; changing the agents' model barely matters.
  (5) The creative director could not see the render (it asks for a PDF,
  `pdftoppm` is missing on the machine): give it PNG screenshots from
  headless Chrome, as `brand` did itself. (6) A new fact on a settled
  choice (the name's package taken on PyPI) was asked again as a
  question, and the owner rejected it: report it, do not reopen the
  decision. Good: no permission prompt during the background work; the
  presentation and the workshop questions were "straight to the point";
  to check again on other kinds of projects.

- [x] **The agency feels like a real agency** (L, ⭐⭐⭐) — surfaced
  2026-11-05 after the first real trial, built on `feat/brand` 2026-11-05
  (spec `docs/superpowers/specs/2026-11-05-vraie-agence-design.md`). Settled
  with the owner: (1) no AI barrier felt, but never posing as humans (BRACE
  is an AI tool, asked sincerely it says so); (2) the account director
  opens with the client and the project, a word on the agency and how we
  will work together, then the concrete; agency vocabulary throughout
  (kickoff, framing workshop, strategic recommendation, brand platform),
  kept in the i18n catalogues; (3) every team member has a first name and
  signs their work; test names first, then the agency runs on BRACE itself
  to choose the real ones (a second trial too); (4) a commercial proposal
  before kickoff (scope, schedule, budget in tokens): where the measured
  cost goes; (5) the real documents an agency writes (proposal, workshop
  minutes, benchmark, personas, brand platform, routes, strategic
  recommendation, editorial guide, manifesto, test plan), each written by
  the agent whose trade it is, in Markdown, rendered to HTML by a stdlib
  script shipped with the plugin in BRACE's house style; presentations
  rest on them; a client space page lists documents, meetings and the
  next step; (6) minutes after each meeting, validated before the team
  goes to work; (7) meetings: everything is settled before the team goes to
  work (questions answered, minutes validated, the next meeting set and
  put in the calendar), so the client is free during the work; the
  session stays open while the team works (background agents live in it);
  when the work is done and filed, the agency says to `/clear` and go on,
  or `/exit` and come back at the meeting; the next session (or the one
  after `/clear`) resumes the agency on its own; never a fake wait;
  coming back early gets "move on now, a question, or a change?";
  (8) the real-people test explained (what, how long, what it brings),
  with written personas checked by the agency offered as the alternative,
  labelled as hypotheses, not a test; (9) no repo words with the client
  ("do you approve the tagline and the one-liner?"), then applied,
  committed and pushed under the durable authorization of the tracking
  item below; (10) "tu" in French, the agency is close to its clients.
  Open: the client's own visual identity in the rendering script waits for
  1.2 (`design`).

- [x] **Rebranding as a real agency mission** (M, ⭐⭐⭐) — surfaced
  2026-11-05, before the trial on BRACE itself; built on `feat/brand`
  2026-11-05. Settled with the owner: a
  rebrand runs the meetings like a new mission, with what a real rebrand
  adds: "why now" first, the current brand archived before anything
  changes, an audit (document inventory, perception, where the brand
  appears, the equity to keep, the recommended extent), the extent chosen
  by the client (refresh, repositioning, new name), a before and after for
  each route, the documents never made produced along the way, a test
  with current users too, a transition plan and an announcement. If the
  name changes: availability checked (not legal advice), and the folder
  rename proposed at the end and done by the agency as the session's very
  last action (folder and Claude Code memory in one command; fallback: the
  command to run after `/exit`), the GitHub rename under a separate
  confirmation. Spec `docs/superpowers/specs/2026-11-05-rebranding-design.md`.
  The trial: a rebrand of BRACE in the real repo.

- [ ] **Pick up exactly where the last session stopped** (?, ⭐⭐) — a
  user capture (Reminders, 2026-11-04), kept as an idea for BRACE: read
  the end of the last session to resume at the exact point it left. Scope
  to discuss first (what is read, when, how it relates to the session
  start and to the agency's resume).

- [ ] **BRACE's welcome in tracking** (M, ⭐⭐⭐) — surfaced 2026-11-05.
  (1) First use: BRACE introduces itself in the first question, asks for
  a nickname to address the user (else their name), says what the
  tracking files are, asks the global language once; kept in
  `~/.brace/`. (2) Later openings, new projects included: hello with the
  nickname, one sentence on what tracking is, then the questions; the
  language only if never chosen. (3) Questions that fit any project, not
  only code (no stack or architecture question for a project without
  code; "an online backup?" rather than git words). (4) The backup
  question is also where BRACE asks, once, whether it may commit and push
  by itself whatever the user validates; the answer is kept. (5) After an
  update, the first opening says in two or three lines what changed for
  the user (a short user-facing "what's new" written at each release).
  BRACE the tracker is "he", the agency (its account director) "she".

- [ ] **Brand: assemble the deck in an agent, if the measure says so**
  (M, ⭐⭐) — split out of the trial fixes 2026-11-02. The main
  conversation still writes the deck HTML itself. Moving it to a Sonnet
  agent is heavier (an agent writes only in its own folder, so the draft
  and its `deck.css` would live there and be copied out). First measure the
  next real trial without the screenshots in the main conversation, then
  decide.

- [ ] **Redo the presentation frame with BRACE's visual identity** (M,
  ⭐⭐) — surfaced 2026-11-01. `skills/brand/assets/deck.css` is a neutral
  frame set while BRACE has no visual identity (cream paper, dark green,
  Fraunces and Inter). Once BRACE's own identity exists (1.2, `design`),
  rebuild the frame with it.

- [ ] **Design as a tracked dimension (new `project-tracker:design` skill)**
  (L, ⭐⭐⭐) — surfaced 2026-09-02. **Retargeted 2026-10-05: ships as BRACE
  1.1, `brace:design`; paths below move from `docs/project-tracker/` to
  `docs/brace/` (see the BRACE 1.0 item).** **Settled 2026-10-16: two
  skills, not the ladder below** (see `DECISIONS.md`): `brace:design`
  owns everything visual, logo included (`DESIGN`, `logo.md`,
  `applications.md`, `assets.md`, its own `DECISIONS`, the `kind:` key, the
  design-skill delegation); `brace:brand` (item below) owns the
  substance. **Revised 2026-10-19:** a brand's face (art directions,
  logo, brand palette and type, `assets.md`, `brand/` binaries) moves to
  `brand`, shipped in 1.2 alongside `design`; `design` keeps applying it
  to interfaces and the style of non-brand projects (their simple mark
  and favicon included, still driven by `kind:`). `design` reads `docs/brace/brand/` when present, else
  `IDENTITY.md` (stays in `track`). `kind:` drops its `brand` value.
  **Order swapped 2026-10-17: `brand` is 1.1, `design` 1.2.** **Settled
  2026-10-17 for the design spec:** it plays three roles in one loop
  (guide the creation, route each step to an installed design skill,
  record every choice and have UI work read it first); the creation path
  depends on `kind:` (short for tool/library: one direction, palette, type,
  a simple mark; full for app; full on request anywhere); the first UI work
  in a project without `design/` brings one question (set a quick direction
  first / just record what we build / no design tracking here; answer kept,
  never re-asked); a non-brand project with an existing UI seeds `DESIGN.md`
  from the code, rationale left "to fill in"; a brand project needs its
  brand identity first (design asks for it if missing); code drifting from
  `DESIGN.md` is flagged in one line and the user picks: back to the system,
  or extend it (recorded). Also, per the 1.0
  rules: machine prefs go to `~/.brace/design/`, per-project favourites to a
  file under `docs/brace/design/` (not the frontmatter). Give the plugin the ability to own a
  project's design / brand direction, the way it owns state and progress.
  Two tiers:
  - **N1 — always-on, in `track`.** One light file
    `docs/project-tracker/IDENTITY.md` (name + working name, one-liner,
    audience, 3–5 tone adjectives + a "not this" list, which tier is
    active, pointers to N2 files). Filled **passively during normal
    sessions** — same discipline as glossary enrichment, needs a clear
    trigger. Synergy with the "log every discussion" item above.
  - **N2 — a new skill `project-tracker:design`.** Full direction under
    `docs/project-tracker/design/`. **File model FROZEN 2026-09-02** (from
    the 23-video research pass — full detail in
    `docs/superpowers/research/2026-09-02-design-branding-SYNTHESE.md` § 5):
    - `FOUNDATIONS.md` — *durable* character sheet: the brand's purpose
      (why→how→what), personality/values/vision + archetype, core emotion,
      brand story (StoryBrand: customer = hero, brand = guide, an enemy),
      tone essence.
    - `STRATEGY.md` — *revised, like STATUS.md*: objectives, personas (demo +
      psychographic + emotional starting state, revisited periodically),
      competitive landscape + mapping + the gap, differentiators, positioning
      statement, the "mechanism", non-goals.
    - `DESIGN.md` — visual system (universe/concept + rationale, adjective
      sliders, colour = 5 layers + jobs + OKLCH + saturation/contrast
      register + rationale, type, grid/layout + temporal-flow notes, motion,
      iconography, component conventions, signature treatments, stylistic
      latitude, do/don't). Splits by section when it grows.
    - `DECISIONS.md` — **separate** from the project's main `DECISIONS.md`;
      3P structure (tried → why rejected → chosen); heritage notes for rebrands.
    - Brand-tier: `VOICE.md` (detaches from `FOUNDATIONS.md`), `logo.md`,
      `applications.md`, `assets.md`, plus `brand/` (binaries at repo root).
    Triggered by: explicit request, a UI being built (the portfolio counts),
    or "this is a brand" declared at bootstrap via the **`kind:` frontmatter
    key** — decided: `kind: tool | app | library | brand` (one key, four
    values; drives the logo strategy and the DA tier proposed; `brand`
    triggers the full brand layer).
  - **Brand layer = superset** (progressive ladder: N1 `IDENTITY` →
    N2 product `FOUNDATIONS` + `STRATEGY` + `DESIGN` + `DECISIONS` →
    N2 brand + `VOICE` + `logo.md` + `applications.md` + `assets.md` +
    `brand/`), not a separate track.
  - `track` keeps the always-on N1, the detection, and the hand-off to
    `design`. New `DECISIONS.md` entry — revisits the 2026-08-31 "one
    coherent workflow / no skill split": one workflow to *track*, a new
    entry point to *create*.
  - **Anti-duplication rule** (cousin of "never guess"): a fact lives in
    exactly one file. `FOUNDATIONS` = the why + who we are; `STRATEGY` =
    where we play + against whom; `DESIGN` = visual only; `VOICE` = verbal;
    `IDENTITY` = the seed (keeps only name + tagline + one-liner + tier +
    pointers once `design/` exists). Colour/type: `DESIGN.md` only.

  **Tool integration.** The creative work is delegated to installed design
  skills (`impeccable`, `ui-ux-pro-max`, `dataviz`, `apple-design`,
  `emil-design-eng`, the animation family), the way phase plans are
  delegated to `superpowers`. Never a hard-coded priority list.
  - Per-category prefs in `~/.claude/project-tracker/prefs.txt`, flat keys
    `design_skills_<category>:` (categories: identity, screens, charts,
    animation), up to **2 skills each**.
  - Asked **lazily, per category**, the first time that category's work
    comes up — one `AskUserQuestion`: installed matching skills, then the
    curated suggestion ("install & use …") if absent, then "none / handle
    inline" at the bottom; pick 2 max; a one-line explanation of the
    category. Curated catalogue in `skills/design/references/design-skills.md`
    (i18n'd, deliberately tiny, advisory, dismissible, flags "you already
    have X which does similar").
  - The plugin **can** run the install command on an explicit yes; Claude
    Code built-ins (`dataviz`) need no install.
  - Routing: identity → `impeccable` (brand mode); screens → `ui-ux-pro-max`;
    charts → `dataviz`; nothing installed → inline.
  - **A/B**: both skills on the first significant task of a category → user
    picks a favourite → then only the favourite, the other on "show me an
    alternative". Favourite is **per project** (global `design_skills_*`
    order = default, per-project frontmatter override, changeable on
    request), same cascade as `language`. Only meaningful when 2 are set.

  **Assets.** Binaries (`logo.svg`, `favicon`, `og.png`, fonts) in
  `brand/` at the **repo root**, not under `docs/`. `design` frames the
  specs first (`logo.md`); can propose the design tool for actual logo
  work, user chooses. Version in a public repo: SVG logos / favicon / OG
  image — yes; fonts only if the licence permits redistribution (skill
  **warns**, prefers CDN/package); no heavy rasters or design-source files
  (`.fig` / `.ai` / `.sketch` / `.psd`). Track them with a **light
  inventory** (`design/assets.md`: file → purpose, spec, status), which
  `design` reconciles whenever it touches `brand/`.

  **Decided 2026-09-03:**
  - **No `docs/project-tracker/track/` subfolder** — the core files stay
    flat at the namespace root, only `design/` nests (see `DECISIONS.md`).
  - **i18n**: same as the standard files — section headings in
    `references/i18n/{en,fr}.md`, content in the project's language.
  - **`PORTFOLIO.html` surfacing a project's DA**: **v2**, after the
    portfolio detail sub-pages item — not part of this spec.
  - **Migration / re-prompt** for already-tracked projects: reuse the
    re-prompt infra built with nested tracking (v0.12.0). N1 `IDENTITY.md`
    fills passively (no re-prompt); the N2 opt-in can be lazy.
  - **Ships as v0.13.0**, reusing that infra. Its own spec → plan cycle.

  **Added 2026-09-21:** the design/branding research corpus exists to teach
  this skill to work on **any tracked project**, so it must carry a
  **personal-brand profile** (account packaging: bio, description, handle,
  pinned content, a hub demo; an ICP close to the founder; numeric goals;
  content cadence), not only the tool/app/library cases. Open question:
  does `kind:` need a fifth value (`person`), or does `brand` cover it?

  **Still to define in the spec**: the N2 workflow itself (research →
  strategy → 2 named art directions → logo → … → presentation with an
  adjective rubric + targeted questions — sketched in
  `docs/superpowers/research/2026-09-02-design-branding-SYNTHESE.md` § 5);
  the exact category list + question wording for tool integration; the
  curated `design-skills.md` catalogue contents.

- [ ] **Brand / visual identity (the project's "DA")** (M, ⭐⭐) — **2026-11-10:
  built into `brace:brand` for 1.2; BRACE's own look comes from its full
  1.2 mission (the release trial).** Surfaced by
  the website discussion (2026-09-02). Prerequisite for the public website:
  the user wants that site "at least as clean as impeccable.style" and holds
  that a tool site's polish reflects on the skill's author. Today the
  project's identity is implicit and scattered across `SKILL.md` /
  `CLAUDE.md`. This item produces a durable identity the website, the
  generated `PORTFOLIO.html`, the `README`, and screenshots all share:
  applying the frozen file model to project-tracker itself:
  `docs/project-tracker/design/{FOUNDATIONS,STRATEGY,DESIGN}.md` (+ a
  `design/DECISIONS.md`). Gets its **own spec → plan → implementation
  cycle, before the website spec** but **in parallel with the plugin
  releases** — no plugin version bump (docs + a `PORTFOLIO.html` re-skin).

  **Decided 2026-09-03:**
  - **Name**: keep **`project-tracker`** — descriptive is a feature for a
    dev tool; renaming a published marketplace plugin is costly.
  - **Visual direction**: the **"reduce" pole** (Muji / Apple: calm,
    restraint, air, near-monochrome) over "express" — coherent with the
    plugin's ethos (plain Markdown, terminal, never guess, stdlib only:
    the constraints *are* the identity).
  - **Brand type**: a **tool brand with a light personal touch** (a small
    maker's note on the "Why" page), not maker-forward personal branding.
  - **Re-skin `PORTFOLIO.html`**: **yes**, as part of this work — once
    `DESIGN.md` exists, apply its tokens to `generate_portfolio.py` + the
    `STRINGS` table.
  - Still open for the spec: the enemy for the "Why" page (context loss /
    re-explaining every session), the concept/mood, the palette, the type.
    `impeccable` is the execution tool.

  Prerequisite for the **Public website** item below. Pre-brief:
  `docs/superpowers/research/2026-09-02-design-branding-SYNTHESE.md` § 5.

  **Added 2026-09-22, updated same day — BLOCKING, DA work paused:** a DA
  brainstorming session (FOUNDATIONS/STRATEGY fully worked through; DESIGN.md
  colour + typography explored with provisional picks; logo not started —
  see `docs/superpowers/specs/2026-09-22-brand-visual-identity-design.md`,
  marked paused, nothing acted) surfaced a bigger open question than the DA
  itself: **should the plugin be renamed** from a functional single-purpose
  name (`project-tracker`) to a **persona/umbrella name** (candidate:
  **"Steward"**) under which several skills would live
  (`steward:track`, `steward:design`, future ones) — because the real WHY
  settled in that session is broader than tracking ("make working with AI
  frictionless and reliable in general"), and `project-tracker:design`
  (the v0.13.0 skill above) already reads oddly for exactly that reason.
  Real costs on the table: renaming a published plugin (GitHub repo,
  marketplace listing, `plugin.json`, `install-project-tracker.sh`, any
  installed users' `/project-tracker:*` muscle memory), and checking
  `steward` isn't already taken. **Decided 2026-09-22: pause the DA work
  entirely and resolve the naming question first, in a fresh session**
  (logo work especially would be wasted if the name changes) — before
  resuming DESIGN.md and before v0.13.0 ships the design skill under
  whatever name is settled on.

  **Added 2026-10-03 — second candidate:** **"BRACE"** (*Barely
  Remarkable, Admittedly Capable Engine*), surfaced from a Jarvis-flavoured
  naming exercise, alongside "Steward" above. Nothing decided — both names
  are on the table for the same fresh-session naming decision.

  **Resolved 2026-10-04 — UNBLOCKED:** the plugin is renamed **BRACE**
  (see `DECISIONS.md`, 2026-10-04). The DA work can resume; the BRACE name
  feeds it directly (curly braces `{ }` as a candidate logo motif,
  coherent with the "reduce" pole). The 2026-09-03 "keep `project-tracker`"
  name decision above is superseded.

- [ ] **Public website** (L, ⭐⭐) — surfaced 2026-09-02, **depends on the
  brand / visual identity item above.** A marketing + docs site for the
  plugin. Firm constraints from the user: visually striking, at least as
  clean as `impeccable.style`; **100% free** for now (nothing else is
  fixed). Established in the discussion:
  - **Astro**, bespoke design (same stack impeccable uses: static, hand-written
    CSS). Lives in a `site/` sub-folder of **this repo** with its own
    `package.json`, so the plugin at the root stays dependency-free — needs a
    `DECISIONS.md` entry recording that the "no deps" rule scopes to the
    *shipped plugin*, not the site. Keep `site/` out of the generated
    installer (`build_installer.sh`) and the plugin manifests.
  - **Host: Cloudflare Pages** — free, `project-tracker.pages.dev` subdomain
    to start (clean subdomain, unlike a `github.io/project-tracker` subpath);
    a paid custom domain can be added later with no migration. GitHub Pages
    was the fallback; Vercel rejected (third-party account, free tier is
    non-commercial-only, features unneeded for a static site).
  - **Pages (not fixed):** landing (pitch; before/after — nine hand-kept files
    → one generated `PORTFOLIO.html`; screenshot or GIF; install one-liner);
    "how it works" (the flow, and the questions the skill asks); a detailed
    install guide; docs (the nine standard files explained, hooks,
    `/project-tracker:config`, phase model, backlog model); changelog
    generated from `CHANGELOG.md`; an optional "Philosophy / Why" page (flat
    Markdown over an app, "never guess" — gives the site character); repo link
    visible everywhere.
  - **Docs generated from the canonical Markdown** via Astro content
    collections — single source of truth, one PR changes behaviour + docs
    together.
  - **i18n:** a languages **dropdown button** (options unfold below), not a
    binary en/fr toggle — so more languages stay cheap to add later. Ships
    with en + fr. Tension to resolve in the spec: the repo convention is
    "shipped strings are English" — site copy is probably authored EN + FR,
    generated docs may lag behind in fr.
  - **Analytics:** **Cloudflare Web Analytics** (decided 2026-09-03 — free,
    cookieless, no consent banner, one script; publishing blind otherwise).
  - Use the `impeccable` skill for the visual execution.
  - **Visual direction / concept**: settled by the DA spec — the "reduce"
    pole, so the site is calm and restrained, not the loud impeccable
    register.

- [ ] **Portfolio: a graph / overview views** (M, ⭐) — surfaced 2026-09-19,
  from the Obsidian discussion. To be **discussed during the DA work** (the
  portfolio re-skin). Open question before anything: *what relationship
  would a graph show?* No cross-project link is recorded today — the only
  real one is parent/sub-project (a tree), and per-project file links would
  be a trivial star. A meaningful graph needs a new, user-filled
  relationship (e.g. a `related:` frontmatter key — never guessed by the
  skill). Cheaper alternatives with data that already exists: an activity
  timeline (`JOURNAL.md` / `last_updated`), ROADMAP phase progress, a
  "stale projects" view. Would be inline SVG from the stdlib-only generator.

- [ ] **Skill audit: pressure-test three behavioural rules with subagents**
  (M, ⭐) — surfaced 2026-09-17, **scoped down 2026-09-19**. `SKILL.md`'s
  prose rules have never been verified with the RED/GREEN
  pressure-scenario methodology from `superpowers:writing-skills` — only
  the deterministic code (hooks, portfolio generator, manifests) has tests.
  Decided scope: **3 rules only**, the most fragile ones —
  1. the session-start check is not deferred (the v0.12.1 bug: it was
     postponed when the session opened on an unrelated request);
  2. silence when everything is up to date;
  3. a retroactive question is asked exactly once.
  Method: per rule, a subagent gets a realistic scenario with pressure
  (e.g. an unrelated opening request), run with and without the skill,
  several trials each since results are non-deterministic. **On demand, no
  permanent suite, nothing in CI**; scenarios kept in the gitignored
  `docs/superpowers/`, not shipped. No date — take it up when a break from
  design work is wanted; no dependency on the DA.

- [ ] **Keep the Antigravity copy up to date** (S, ⭐⭐) — surfaced
  2026-10-16, after the 1.0 release. Claude Code updates BRACE on its own
  (GitHub marketplace with auto-update), but `agy` has no update command:
  the Antigravity copy stays on the version it was installed with until
  the user reinstalls it (`agy plugin install https://github.com/doui445/brace`).
  Idea: when a Claude Code session starts on a newer BRACE than the copy
  in `~/.gemini/config/plugins/brace` (compare the `version` of both
  `plugin.json`), reinstall it, the same way `migrate_plugins.sh` already
  installs brace into Antigravity during the swap. Impose, not propose:
  the choice brings the user nothing. To settle: bounded by the same CLI
  time budget and backoff; a user who never uses Antigravity has no copy,
  so nothing happens; a newer Antigravity copy than Claude Code's is left
  alone (never downgrade). A minor (behaviour change); moved out of 1.1
  on 2026-11-08, lands after `brace:design`.

- [-] **`reader` agent (fresh eyes)** (replaced 2026-10-26 by `researcher`, see Agency agents) (M, ⭐⭐) — surfaced 2026-10-19. A
  BRACE agent that reads a text as a newcomer: its blank context is the
  point. Would run `track`'s fresh-eyes readability pass (done inline
  today) and a pre-test for `brand` (what a tagline conveys in 5 seconds),
  never in place of a real human test. After `analyst` has run for real.

- [-] **`auditor` agent (brand audit)** (replaced 2026-10-26 by `strategist`, see Agency agents) (M, ⭐⭐) — surfaced 2026-10-19. A
  BRACE agent that reviews every touchpoint (README, site, public
  profiles) against the brand at a revision and lists the drifts by
  priority. Fits with `brace:design` (1.2), which would use it for the
  visual too.

- [ ] **Tidy a bloated `AGENTS.md`** (S, ⭐⭐) — a user capture from
  2026-10-10, scoped 2026-10-16; a minor (behaviour change), moved out
  of 1.1 on 2026-11-08, lands after `brace:design`. A `track` capability, not a new skill: it
  applies the existing `AGENTS.md` rules (`writing-tracking-files.md`) to a
  file that has grown, moving what does not belong (history, rationale,
  decisions) to `JOURNAL.md` / `DECISIONS.md` / `ARCHITECTURE.md` rather
  than deleting it. Two triggers: on request, and proposed once when the
  file crosses a size threshold (not re-proposed until it grows well past
  it again; the file is read every session, so every extra line costs
  everywhere). Tracked projects' `AGENTS.md` only: the global
  `~/.claude/CLAUDE.md` and `~/.claude/rules/` stay out of BRACE. To settle
  in the spec: the threshold, the proposal's wording, how the "already
  proposed" state is kept. First test case: this repo's own `AGENTS.md`
  (140 lines).

- [ ] **The BRACE agency** (L, ⭐⭐⭐) — surfaced 2026-10-26 (see
  `JOURNAL.md`). A shared agency method for the domains that make
  something to show or sell (`brand`, `design`, `market`), a mission file
  kept by `track`, handoffs between domains. `brand` runs as an agency
  since 2026-10-26 (`feat/brand`); the shared method, the handoffs and the
  other domains remain. No offer unprompted (decided 2026-10-26).

- [ ] **`market` skill (taking it to market)** (L, ⭐⭐⭐) — surfaced
  2026-10-26. Launch plan, launch page, content and calendar, pre-launch
  during development. Prepares everything; publishes only on an explicit
  yes, item by item, where a connector exists; never spends money.

- [ ] **Agency agents** (L, ⭐⭐⭐) — surfaced 2026-10-26. Real trades,
  hired as a domain needs them: `strategist` (reads the analyst's facts:
  positioning, the creative brief, brand reviews; replaces `auditor`),
  `art-director` (two or three visual routes), `designer` (the chosen
  route, declined), `copywriter` (names, taglines, copy),
  `creative-director` (internal review before the owner sees anything),
  `researcher` (prepares tests with real people and reads the answers;
  replaces `reader`). Built on `feat/brand` 2026-10-26: `strategist`,
  `copywriter`, `creative-director`. Left: `art-director`, `designer`
  (with the brand's face in 1.2), `researcher`. **2026-11-10:** `art-director`
  and `designer` built for 1.2; `researcher` left.

- [x] **Agents write only in their own folder** (M, ⭐⭐⭐) — built and
  tested for real on Claude Code 2026-10-26; Antigravity to check in the
  owner's trial. Surfaced
  2026-10-26, a fix for defect (1) of the brand session. A PreToolUse
  hook allows a BRACE agent (`agent_type` `brace:<agent>`) to write in
  `docs/brace/agents/<agent>/` only; elsewhere the normal prompt stays.
  Fallback where no such hook exists: the agent reports as text and the
  skill files it. Test it in a real background run first; check
  Antigravity.

- [x] **Rename the repo folder to `brace`** (S, ⭐) — surfaced 2026-10-26; done 2026-11-08 at the end of the rebrand trial.
  Move the Claude Code memory folder with it, update the path in the
  Antigravity settings; `project:` becomes `brace`. With every tool closed.

- [ ] **Take in the client's brand work, in full** (M, ⭐⭐⭐) — surfaced
  2026-11-06 in the rebrand trial; a light version ships in 1.1 (the
  inventory, `- existing:` lines, the scope proposed from it). Left for
  1.2: merging the client's documents finely into ours, and actually
  using their visual elements (logo, palette, type) in the visual phase.

- [ ] **Measure tokens and quota at the next trial** (S, ⭐⭐) — surfaced
  2026-11-08. Note the weekly percentage of `/usage` before and after a
  mission, no other session open, to say "about X % of a week on such a
  plan"; recalibrate the proposal's token range (15 to 40 M read today)
  and the "about a quarter of an hour" of team work.

- [ ] **Token frugality as a BRACE selling point** (S, ⭐⭐) — surfaced
  2026-11-08. A line on the front page saying BRACE keeps its token use
  low by design, written with the 1.1 release texts (a public text: the
  editorial guide applies).

- [ ] **One brand over several tracked projects** (L, ⭐⭐) — surfaced
  2026-11-08. A company brand spanning several repositories; goes with
  brand architecture (sub-brands, sub-projects). Out of 1.1: the agency
  works in the open project and says so.

## Completed

- [x] **`brace:brand` skill (the substance)** (2026-11-08, shipped in 1.1.0) — split out of the
  design item on 2026-10-16 (see `DECISIONS.md`); ships as BRACE 1.1,
  before `brace:design` (order swapped 2026-10-17). First real case:
  BRACE's own foundations and strategy, already validated in the paused DA
  spec (2026-09-22). Only for projects that are brands (a product to launch, a
  personal brand). Owns `docs/brace/brand/`: `FOUNDATIONS`, `STRATEGY`,
  `VOICE`, its own `DECISIONS`, and the name. Takes the frozen content
  model of those files from the design item, plus the personal-brand
  profile (2026-09-21) and the research → strategy steps of the workflow
  (SYNTHESE § 1 steps 1-4). No visual in 1.1; the brand's face (logo,
  palette, type, assets) joins in 1.2 (revised 2026-10-19).
  Its own spec → plan cycle.

  **Settled 2026-10-17/18 for the spec:**
  - Starts on demand only (contract); `design` (1.2) will ask for it.
  - Two profiles, same files: product brand and personal brand (the
    personal one adds packaging, one numeric goal, channels and cadence,
    real name vs pseudonym).
  - Structure: one skill, a short `SKILL.md` plus a reference per stage
    (interview, strategy, voice, name, revision and rebrand, personal
    profile).
  - Competitive research goes to the `brace:analyst` agent (shipped in the
    plugin, see the agent rule in `DECISIONS.md`): a mission framed by
    subject (competitors, market, audience, name availability) and depth
    (quick or full, **asked each time**); runs in the background while the
    interview goes on; sourced table, written only after the user's check.
  - Voice: written after the strategy and before the name, starting with
    the voice-first exercise; public texts (README, release notes, site,
    bio) drifting from it are flagged with a rewrite; it evolves through
    accepted drifts and through a `FOUNDATIONS` / `STRATEGY` revision.
  - Revision of the strategy: on events (major release, change of target
    or ambition, an unknown competitor mentioned) and about every 6 months.
  - Rebranding is in 1.1 (a deep revision: problem sprint, repositioning
    first, soft continuity by default).
  - **Added 2026-10-19** after checking against agency practice (web) and
    the video corpus: real customers' voice (an "audience" mission for the
    analyst, plus an interview guide for 3-5 real people: past stories,
    the job the product is hired for); a test step before presenting
    (tagline, positioning, name with real target people); competitors'
    messaging and tone; proof points; brand architecture, only when the
    project has sub-brands or sub-projects; a touchpoints list (also read
    by the voice-drift hook); one indicator, reviewed at each revision.
  - Spec written 2026-10-19 (gitignored), awaiting the user's review.

- [x] **BRACE 1.0 — launch + multi-skill foundation** (2026-10-16, 1.0.0)
  (L, ⭐⭐⭐). Renamed BRACE: plugin `brace` (`brace:<skill>`), repo
  `doui445/brace`, `docs/brace/`, `~/.brace/`; one hook dispatcher per
  event, skills on demand, prefixed frontmatter keys; automatic move from
  project-tracker (0.14.0 bridge + migration in BRACE for good, imposed,
  zero breakage); official installs only. Spec and plan in the gitignored
  `docs/superpowers/`. Detail in `DECISIONS.md` (2026-10-05, 2026-10-14,
  2026-10-16).

- [x] **Dual-platform support: Google Antigravity (AGY)** (2026-10-04) — native
  Antigravity plugin support matching Claude Code. Symmetric architecture:
  `platforms/antigravity/` hooks (`session_start.sh`, `portfolio_regen.sh`,
  `reminders_sync_trigger.sh`), `install-antigravity.sh` installer,
  `~/.project-tracker/` unified configuration directory with bidirectional symlinks,
  `AGENTS.md` open-standard instructions pivot (`CLAUDE.md -> AGENTS.md`),
  platform-specific reference files, and test coverage across both platforms.

- [-] **Obsidian integration (optional)** (2026-09-19) — abandoned
  entirely, not even a README line. The user has never used Obsidian; the
  tracking files already open as a vault today with zero changes, so there
  is nothing to build. Wikilinks rejected (do not render as links on
  GitHub, and tie the format to one tool); a `.obsidian/` config template
  rejected (no demand). The one useful spin-off — a graph in the portfolio
  — is tracked separately under **Portfolio: a graph / overview views**.

- [-] **Skill audit: centralized "lessons learned" / common-mistakes
  section** (2026-09-19) — abandoned after discussion. A behavioural rule is
  more likely to be followed when it sits in the section where it applies;
  a central list would duplicate those rules, and the history of
  corrections is already searchable in `DECISIONS.md` / `ERRORS.md`. The
  v0.12.1 fix (session-start check deferred) was handled exactly that way:
  in the hook message and the relevant `SKILL.md` section.

- [x] **Skill audit: extract `## Sub-projects` into its own reference file**
  (2026-09-19) — the ~57-line subsystem moved verbatim (cross-references
  retargeted) to `references/subprojects.md`; `SKILL.md` keeps a short stub
  with the in-session attach trigger and a "read it before…" pointer
  (386 → 335 lines). No behaviour change.

- [x] **Skill audit: lighten the `SKILL.md` frontmatter description**
  (2026-09-19) — reduced to trigger conditions only (no enumeration of the
  nine file names, no workflow summary).

- [x] **Portfolio: a detail sub-page per project** (2026-09-17) — each
  card in `PORTFOLIO.html` now links to its own `portfolio/<project>.html`
  (one HTML file per project, no client-side routing), rendering
  `STATUS.md` state + next actions, current `ROADMAP.md` phase, recent
  `JOURNAL.md` activity, the latest `CHANGELOG.md` version, and a direct
  GitHub link (inline SVG mark). A dependency-free Markdown→HTML fragment
  renderer was added to `generate_portfolio.py` for this; `STRINGS` en/fr
  extended with the new labels. `portfolio_regen.sh` regenerates only the
  changed project's sub-page on a targeted `STATUS.md`-write run; a
  manual/config-triggered full run regenerates every sub-page and cleans up
  orphans. Rides v0.12.0.

- [x] **Skill: log every discussion, even ideas later abandoned** (2026-09-17)
  — new `## Continuous updates` paragraph in `SKILL.md`: a design/scoping
  discussion is itself a trackable event, logged independently of the
  "significant change" judgment, even with no decision reached or the idea
  later dropped. One `JOURNAL.md` entry per *concluded* topic (never
  mid-discussion), plus a `BACKLOG.md` item for anything actionable; done
  automatically, no permission asked first. Rides v0.12.0.

- [x] **Nested tracking: an umbrella project with lightly-tracked git
  sub-repos** (2026-09-16) — a tracked project can now chaperone
  sub-projects: `subprojects:`/`nested_model:` frontmatter, a `## Sub-projects`
  section with a fixed flat file set (README/CHANGELOG/DECISIONS/ERRORS
  always, plus optional ARCHITECTURE) and the new `SUBPROJECTS.md`, detection +
  attachment reusing the bootstrap 3-way choice plus a one-time migration
  check for already-tracked projects, dual-context loading and a
  per-sub-project git/freshness check matrix, and an anti-duplication
  principle. Spec + plan:
  `docs/superpowers/{specs,plans}/2026-09-16-nested-tracking*.md`. Not yet
  released — bundled into v0.12.0.

- [x] **Move `_dev-history/` to a gitignored `docs/superpowers/`** (2026-09-03)
  — `git mv` to the `superpowers` skill's default path, kept gitignored
  (French, working notes); research notes alongside in
  `docs/superpowers/research/`. `.gitignore` comment + `CLAUDE.md` § Phases
  simplified + `DECISIONS.md` entry (revises the 2026-08-30 custom-path
  choice).

- [x] **Plain-language pass on every question the skill asks** (0.11.0) — new
  `## Asking questions` principle (plain wording, per-option effect, a
  context-based **(recommended)** hint) + every bootstrap / first-run /
  phase / retranslation / un-exclude question reworded to match. `SKILL.md`,
  `references/backlog-phases.md`, `references/writing-tracking-files.md`.

- [x] **Excluded project: offer to un-exclude when the user asks to track it**
  (0.7.0) — when the user asks to track a `trackignore.txt`-excluded folder,
  Claude offers to remove the line + bootstrap (or, for an ignored ancestor,
  explains the whole-subtree trade-off). Bringing it up for anything else is
  unchanged.
- [x] **"Fresh eyes" readability pass on onboarding files** (0.6.0) — after a
  substantial write/rewrite of `README` / `CLAUDE.md` / `ARCHITECTURE.md` /
  `GLOSSARY.md`, a subagent (inline fallback) reviews it against the file's
  reader definition; advisory, never a gate; runs at bootstrap and on later
  rewrites. See `DECISIONS.md` (2026-08-30 — Fresh-eyes readability pass).
- [x] **`GLOSSARY.md`: lazy creation + enrichment loop** (0.5.0) — dropped
  the bootstrap question; the file is created on first need via a proactive
  first-session check plus in-session triggers (user asks a term's meaning,
  or a term recurs undefined). New `glossary` frontmatter key. See
  `DECISIONS.md` (2026-08-30 — GLOSSARY.md lazily created).
- [x] **User-selectable output language (English / French)** (0.4.0) —
  `~/.claude/project-tracker/language.txt` (machine default) + `language:`
  overrides in `STATUS.md` frontmatter (per project) and `portfolio.txt`
  (portfolio); reminders follow the global; chat follows the conversation.
  Per-language catalogue `references/i18n/{en,fr}.md` (+ key-parity guard);
  a separate Python `STRINGS` table (+ its own guard) localizes
  `PORTFOLIO.html`. Language change → proposed full retranslation with an
  autonomous subagent review loop. `/project-tracker:config` gains a
  "Change the language" action. Default and fallback: `en`. Spec +
  plan in `docs/superpowers/{specs,plans}/2026-08-30-output-language*`.
- [x] **Git release tags** (0.3.1) — retroactive `v0.1.0` / `v0.2.0` /
  `v0.3.0` added at the last commit of each version line; `v0.3.1` tagged on
  release. Tagging folded into the release routine.
- [x] **`SKILL.md` states that tracking files are committed** (0.3.1) — added
  to "The standard files", with the narrow sensitive-content exception. See
  `DECISIONS.md` (2026-08-30 — tracking files committed).

## How to use this backlog

Cycle: start a phase (pick coherent items, group them) → track progress
(`[~]`) → archive on closure (`[x]`, then move to a **Completed** section at
the bottom of this file). Phases are proposed, never automatic — see
`skills/track/references/backlog-phases.md`.
