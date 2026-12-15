# BRACE

**Finally on the same page.**

Monday morning. You paste in the same instructions as last week, and you are
not sure which of your notes is still true.

BRACE turns your AI agent into an assistant you can agree with: it reads your
project first, asks only what it can't know, writes down what you decide in
files you can read, and keeps all your projects on one page. A free plugin for
Claude Code, it also works with Antigravity.

Track follows your projects. Brand writes down your project's strategy and
voice and draws its look, after meetings where you validate each step.

It asks. It writes it down. You decide.

Formerly project-tracker.

**New in 1.2.** `brace:brand` gives your brand its look too: logo, colours,
type, and the files ready to use, in the same mission as the strategy and the
voice. It works with the design tools you already have, or in code. Everything
it delivers stays in a client space you open in your browser.

## Quick start

**Claude Code**

```
/plugin install brace --marketplace doui445/brace
```

(On Claude Code older than 2.1.275, run `/plugin marketplace add
doui445/brace` first, then `/plugin install brace`.)

**Antigravity**

```
agy plugin install https://github.com/doui445/brace
```

Restart, then tell it which folders to watch. Either run `/brace:config`, or
edit `~/.brace/scopes.txt` directly (one path per line, for example `~/code`).

Now open a session in any project under one of those folders. If it is new,
your agent first asks whether to track it (yes, no, or not now), then a handful
of questions: goal, stack, git. If it is already tracked, it picks up where the
files left off.

### Coming from project-tracker

Update the marketplace and the plugin once, since third-party marketplaces may
not update on their own: `claude plugin marketplace update`, then
`claude plugin update project-tracker` (or the same from `/plugin`). That last
project-tracker release installs BRACE, and BRACE moves your config to
`~/.brace/` and each project's `docs/project-tracker/` to `docs/brace/` the
first time you open it after a restart (you confirm the commit). Restart and
close your other sessions when asked. If BRACE could not be installed
automatically, you'll be told: run `/plugin install brace`. If you only use
Antigravity with an older manual install, reinstall once with the
command above. BRACE removes the old one.

## What you get

| File | Purpose |
|---|---|
| `README.md` *(project root)* | What, why, stack, how to install and run, links |
| `CLAUDE.md` *(project root)* | Instructions for your agent: conventions, build and test commands, pitfalls |
| `docs/brace/STATUS.md` | Snapshot of the current state and next actions. Rewritten every session |
| `docs/brace/ROADMAP.md` | Prioritised synthesis: what's done, the current focus, what's anticipated |
| `docs/brace/JOURNAL.md` | Dated log of what was done and why. Append-only |
| `docs/brace/CHANGELOG.md` | Keep a Changelog format |
| `docs/brace/DECISIONS.md` | Why each structural choice, alternatives rejected. Append-only |
| `docs/brace/ERRORS.md` | Bug → cause → fix, searchable. Append-only |
| `docs/brace/BACKLOG.md` | Raw reservoir of every envisaged idea. Append-only |

Plus, on top of the files:

- **A unified portfolio.** One `PORTFOLIO.html` aggregating every tracked
  project across all your scope roots, grouped by category, regenerated
  automatically whenever a `STATUS.md` changes.
- **Brand work** (`/brace:brand`). For a project that is a brand (a product
  to launch or a personal brand): purpose, positioning, voice and name, then
  the look (logo, colours, type), written in `docs/brace/brand/` with the
  files in `brand/`, and kept alive (reviews, rebrand, voice checks on public
  texts).
- **A research analyst.** It looks things up in the background (competitors,
  the market, what an audience says, whether a name is free) and puts a source
  on every line.
- **Optional GitHub automation.** Creates a private repo or grafts onto an
  existing one, on request. Never commits or pushes without confirmation.
- **Optional Apple Reminders sync** (macOS). Links a project to a Reminders
  list and keeps its next actions in sync both ways.
- **Your choice of English or French.** The tracking files and the portfolio
  are written in the language you pick, set once and changeable per portfolio
  or per project.
- **A readability pass.** After your agent substantially rewrites an onboarding
  file (`README`, `CLAUDE.md` and the like), a fresh-eyes review checks it still
  reads well for a newcomer.

## Requirements

- **An AI agent on your computer.** BRACE is a plugin for Claude Code, and it
  also works with Antigravity. Without an agent, it has nothing to run in. It is
  the only hard requirement.
- **Python 3**: standard library only, no dependencies (bundled, used by the
  portfolio generator).
- **The `gh` CLI**: only for the optional GitHub repo automation.
- **macOS and the `apple-reminders` MCP server**: only for the optional
  Reminders sync.
- **The `superpowers` plugin**: only if you want roadmap-phase plans written
  via its `writing-plans` skill. Without it, phases use a lightweight
  `PHASE_N_SPEC.md` instead.

## Privacy

**What leaves your machine.** BRACE sends nothing itself. What your agent reads goes to the model provider, as with any agent. What goes to GitHub or to your Reminders is your call. Everything BRACE writes is in your project, in files you can read, fix or delete.

## Install

Use the commands from **Quick start**, then restart. The plugin bundles the
skill and its hooks (`SessionStart` and `PostToolUse`). No manual
`settings.json` edit.

Third-party marketplaces don't auto-update by default. To pick up a new
version in Claude Code: `/plugin marketplace update brace` then
`/plugin update brace` (or set `FORCE_AUTOUPDATE_PLUGINS=1`).

## Configuration

Up to five files in `~/.brace/`. The plugin creates
`scopes.txt` and `trackignore.txt`. `portfolio.txt`, `language.txt` and
`prefs.txt` each appear the first time the matching question is asked. In all
of them, `~` and `$VAR` are expanded and `#` comments are ignored.

- **`scopes.txt`**: one path per line. Everything under these roots gets
  auto-detection.
- **`trackignore.txt`**: one path per line, to skip. An entry equal to a scope
  root ignores only that exact folder, not the projects inside it.
- **`portfolio.txt`**: the folder where `PORTFOLIO.html` is written. An
  optional `title:` line sets its heading (default, locale-dependent: "My
  projects" or "Mes projets"), and an optional `language:` line (`en` or `fr`)
  overrides the output language for the portfolio only.
- **`language.txt`**: the machine-global output language for the tracking
  files and portfolio: `en` or `fr`, default `en`, asked once at first
  bootstrap.
- **`prefs.txt`**: machine preferences. Today only `console_view:`. Since
  the skill rewrites several files per session, it offers once to fold Claude
  Code's transcript to the condensed "chat" view (everywhere, only in tracked
  projects, or not at all).

`/brace:config` views and changes all of this
in plain language.

## Details

- **Works without git.** Pick "no git" at setup (`uses_git: false`) and
  everything still works. Staleness is detected from file timestamps instead
  of `git log`.
- **Retrofit.** A project that already has ad-hoc tracking files (an existing
  `CLAUDE.md` / `JOURNAL.md`, `.pages` docs, a home-grown `BACKLOG.md`) is
  adopted by reusing what's there.
- **Concurrent sessions.** Before rewriting `STATUS.md`, it checks for an
  out-of-session change (via `git`, or the file's mtime) and asks rather than
  overwriting. The append-only files are only ever appended to.
- **Optional files.** `ARCHITECTURE.md` is offered at setup for a complex
  project. `GLOSSARY.md` is created later, the first time the project's own
  jargon calls for it. Your agent proposes it when it spots a domain
  vocabulary, or adds a term when you ask what one means.
- **Excluded folders.** A folder in `trackignore.txt` is left alone. But if
  you ask to track it, your agent offers to un-exclude it and set it up.
- **`STATUS.md` frontmatter.** The one structured block. The portfolio reads
  `project`, `status`, `last_updated`, `stack`, `repo` and `category` from it:

  ```yaml
  ---
  project: my-app          # always the folder name
  status: active           # active | paused | blocked | archived
  uses_git: true
  repo: https://github.com/you/my-app
  stack: [Python, FastAPI]
  last_updated: 2026-08-30
  next_milestone: "Ship the import flow"
  reminders_list: "My app"   # or "non"
  category: "Work"           # or "non"
  backlog_model: "adopté"
  phase_model: "superpowers" # or "leger"; absent until a phase is proposed
  language: fr               # en | fr ; absent = inherit language.txt
  glossary: "non"            # "non" = proactive glossary scan declined
  ---
  ```

The full behaviour specification lives in
[`skills/track/SKILL.md`](skills/track/SKILL.md).

## About the name

Barely Remarkable, Admittedly Capable Engine. Braces hold a block together,
the way BRACE holds your project's context.

## License

MIT. See [`LICENSE`](LICENSE).
