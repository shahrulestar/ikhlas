# IKHLAS App UI — AI Agent Skill

A **Markdown-only** skill package for AI coding agents working on the **IKHLAS App UI** design system. It teaches agents how to implement IKHLAS screens consistently across **Flutter (mobile)** and **Next.js (web)** using shared design tokens, component specs, and platform guides.

---

## What this repo is

This repository is the **canonical, version-controlled copy** of the `ikhlas-app-ui` agent skill — a **100% Markdown package** (`SKILL.md` + reference `.md` files). No scripts, no runtime, no dependencies.

Works with **Cursor**, **Claude Code**, or any agent that can read Markdown instructions and reference files.

| File / folder | Purpose |
|---------------|---------|
| [SKILL.md](SKILL.md) | Main agent instructions — load this first |
| [design.md](design.md) | Brand principles, UX rules, do/don't |
| [playbook.md](playbook.md) | Task recipes: implement screens, audit UI, token refresh |
| [references/](references/) | Tokens, colors, typography, platform guides, components |
| [examples/](examples/) | Before/after design export → code samples |

No app codebase is required. See [Installation](#installation) for copy-paste setup for Claude Code, Cursor, Codex and other agents, or a prompt your agent can run for you.

---

## Documentation index

### Core guides

| Doc | Description |
|-----|-------------|
| [SKILL.md](SKILL.md) | Entry point — when to load, quick start, component lookup |
| [design.md](design.md) | Brand identity, visual language, accessibility |
| [playbook.md](playbook.md) | Implement screens, UI audit checklist, token resolution |

### Design tokens

| Doc | Description |
|-----|-------------|
| [references/tokens.md](references/tokens.md) | Master token index (Flutter + Next.js) |
| [references/colors.md](references/colors.md) | Full color palette with hex and semantic names |
| [references/typography.md](references/typography.md) | DM Sans type scale (H1–Caption) |
| [references/spacing.md](references/spacing.md) | 4px grid (`space2`–`space80`) |
| [references/radius-shadows.md](references/radius-shadows.md) | Radius scale (12px default), no shadows |
| [references/motion.md](references/motion.md) | Motion defaults and overlay behaviour |
| [references/layout.md](references/layout.md) | Screen anatomy, screen recipes, web grid, asset sizes |
| [references/illustrations.md](references/illustrations.md) | Flat scene illustration style, palette, motifs, and prompt so new category art stays consistent |
| [references/legacy-migration.md](references/legacy-migration.md) | Legacy → IDS map and open items with defaults |

### Platform guides

| Platform | Stack | Reference |
|----------|-------|-----------|
| Mobile app | Flutter | [references/flutter.md](references/flutter.md) |
| Web | Next.js + Tailwind v4 | [references/nextjs.md](references/nextjs.md) |

### Components

| Component | Reference |
|-----------|-----------|
| button, button_link | [references/components/buttons.md](references/components/buttons.md) |
| action_card, user_greeting_card | [references/components/cards.md](references/components/cards.md) |
| product card, banner slider, USP grid, info chip, event card | [references/components/product-card.md](references/components/product-card.md) |
| navbar, bottom bar menu, icon + label, web header, logo | [references/components/navigation.md](references/components/navigation.md) |
| tabs, badges | [references/components/tabs.md](references/components/tabs.md) |
| text field and form controls | [references/components/text-field.md](references/components/text-field.md) |
| notice | [references/components/feedback.md](references/components/feedback.md) |
| bottom sheet, dialog, toast, snackbar, spinner | [references/components/overlays.md](references/components/overlays.md) |
| events calendar | [references/components/calendar.md](references/components/calendar.md) |
| skeleton UI | [references/components/skeleton-ui.md](references/components/skeleton-ui.md) |
| activity_detail sections | [references/components/activity-detail.md](references/components/activity-detail.md) |

### Patterns

| Pattern | Reference |
|---------|-----------|
| Screen states & edge cases | [references/patterns/states.md](references/patterns/states.md) |
| Lists, settings groups, separators | [references/patterns/lists.md](references/patterns/lists.md) |
| Forms | [references/patterns/forms.md](references/patterns/forms.md) |
| Empty states | [references/patterns/empty-states.md](references/patterns/empty-states.md) |
| Umrah Manage My Booking | [references/patterns/umrah-manage-booking.md](references/patterns/umrah-manage-booking.md) |

### Examples

| Doc | Description |
|-----|-------------|
| [examples/implementations.md](examples/implementations.md) | Before/after token mapping for common components |

---

## Installation

The skill is plain Markdown on the `main` branch. Pick **one** of the options below — every block is ready to copy and paste. HTTPS is used so no SSH key is needed.

> After installing, **start a new agent session** so the skill is picked up.

### Quick pick

| You use | Jump to |
|---------|---------|
| Not sure / want the agent to do it | [Option A — paste a prompt](#option-a--paste-a-prompt-into-your-agent) |
| Claude Code | [Claude Code](#claude-code) |
| Cursor | [Cursor](#cursor) |
| OpenAI Codex CLI | [Codex CLI](#codex-cli) |
| Several agents on one machine | [All agents at once](#all-agents-at-once) |
| Gemini CLI, Copilot, Windsurf, others | [Agents without skill folders](#agents-without-skill-folders) |
| Whole team, inside an app repo | [Project install (submodule)](#project-install-git-submodule) |
| No git | [Manual download](#manual-download-no-git) |

---

### Option A — paste a prompt into your agent

Copy this into Claude Code, Cursor, Codex or any agent that can run terminal commands. It installs the skill for that agent and checks it.

```text
Install the IKHLAS App UI agent skill for me.

1. Work out which agent you are and use its personal skills folder:
   - Claude Code: ~/.claude/skills/
   - Cursor: ~/.cursor/skills/   (never ~/.cursor/skills-cursor/)
   - Codex CLI: ~/.codex/skills/
   - Anything else: ask me where skills live, or use ~/.agents/skills/
2. If <skills folder>/ikhlas-app-ui already exists, run `git -C <that path> pull`.
   Otherwise run:
   git clone https://github.com/shahrulestar/ikhlas.git <skills folder>/ikhlas-app-ui
3. Confirm <skills folder>/ikhlas-app-ui/SKILL.md and references/tokens.md exist.
4. Tell me the install path and remind me to start a new session.
Do not edit any files in the cloned skill.
```

---

### Claude Code

Personal (all projects):

```bash
mkdir -p ~/.claude/skills && git clone https://github.com/shahrulestar/ikhlas.git ~/.claude/skills/ikhlas-app-ui
```

Project only (run from your app repo root, then commit `.claude/skills/`):

```bash
mkdir -p .claude/skills && git clone https://github.com/shahrulestar/ikhlas.git .claude/skills/ikhlas-app-ui
```

### Cursor

Personal (all projects):

```bash
mkdir -p ~/.cursor/skills && git clone https://github.com/shahrulestar/ikhlas.git ~/.cursor/skills/ikhlas-app-ui
```

Project only (run from your app repo root):

```bash
mkdir -p .cursor/skills && git clone https://github.com/shahrulestar/ikhlas.git .cursor/skills/ikhlas-app-ui
```

Do **not** install to `~/.cursor/skills-cursor/` — that folder is reserved for Cursor's built-in skills.

### Codex CLI

```bash
mkdir -p ~/.codex/skills && git clone https://github.com/shahrulestar/ikhlas.git ~/.codex/skills/ikhlas-app-ui
```

If your Codex version does not list the skill, add the pointer from [Agents without skill folders](#agents-without-skill-folders) to `AGENTS.md`.

### All agents at once

Clones once to `~/.agents/skills/ikhlas-app-ui` and symlinks it into Claude Code, Cursor and Codex, so a single `git pull` updates all three:

```bash
mkdir -p ~/.agents/skills ~/.claude/skills ~/.cursor/skills ~/.codex/skills
git clone https://github.com/shahrulestar/ikhlas.git ~/.agents/skills/ikhlas-app-ui
for d in ~/.claude/skills ~/.cursor/skills ~/.codex/skills; do ln -sfn ~/.agents/skills/ikhlas-app-ui "$d/ikhlas-app-ui"; done
```

### Agents without skill folders

For Gemini CLI, GitHub Copilot, Windsurf, Cline, Aider or any agent that reads a project instructions file, clone the skill into your app repo:

```bash
git clone https://github.com/shahrulestar/ikhlas.git .agents/skills/ikhlas-app-ui
```

Then paste this pointer into that agent's instructions file:

| Agent | Instructions file |
|-------|-------------------|
| Gemini CLI | `GEMINI.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Windsurf | `.windsurf/rules/ikhlas.md` |
| Codex, Cline, Aider, others | `AGENTS.md` |

```markdown
## IKHLAS App UI
For any IKHLAS / IKH / IDS screen, component, token or illustration work, first read
`.agents/skills/ikhlas-app-ui/SKILL.md` and follow it. Load files from
`.agents/skills/ikhlas-app-ui/references/` only as SKILL.md directs.
```

No file access at all (chat-only tools)? Attach `SKILL.md` at the start of the session and add reference files as needed, e.g. `references/layout.md` and `references/components/buttons.md`.

### Project install (git submodule)

Keeps the skill pinned inside your app repo for the whole team. From the app repo root — swap `.claude` for `.cursor` or `.agents` to match your agent:

```bash
git submodule add https://github.com/shahrulestar/ikhlas.git .claude/skills/ikhlas-app-ui
```

Teammates, after cloning the app repo:

```bash
git submodule update --init --recursive
```

### Manual download (no git)

1. Download the ZIP: https://github.com/shahrulestar/ikhlas/archive/refs/heads/main.zip
2. Extract it and rename the folder `ikhlas-main` → `ikhlas-app-ui`
3. Move it into your agent's skills folder (e.g. `~/.claude/skills/` or `~/.cursor/skills/`)
4. Confirm `SKILL.md` sits at the folder root and `references/` is intact
5. Start a new agent session

Or from the terminal (Claude Code path shown — change it for your agent):

```bash
mkdir -p ~/.claude/skills && curl -L https://github.com/shahrulestar/ikhlas/archive/refs/heads/main.tar.gz | tar -xz -C ~/.claude/skills && mv ~/.claude/skills/ikhlas-main ~/.claude/skills/ikhlas-app-ui
```

---

### Verify install

```bash
ls ~/.claude/skills/ikhlas-app-ui/SKILL.md ~/.claude/skills/ikhlas-app-ui/references/tokens.md
```

(Change `~/.claude` to `~/.cursor`, `~/.codex` or your install path.) Then, in a **new** session, paste:

```text
Use the ikhlas-app-ui skill. Summarise the IKHLAS primary button spec (color, radius, height, typography) and name the reference file you read it from.
```

A correct answer cites `references/components/buttons.md`, Primary Teal `#007F7C` and the 12px radius.

### Update

```bash
git -C ~/.claude/skills/ikhlas-app-ui pull
```

Update every agent folder that holds a real clone:

```bash
for d in ~/.agents/skills ~/.claude/skills ~/.cursor/skills ~/.codex/skills; do [ -d "$d/ikhlas-app-ui/.git" ] && git -C "$d/ikhlas-app-ui" pull; done
```

Submodule installs, from the app repo root:

```bash
git submodule update --remote .claude/skills/ikhlas-app-ui
```

If you cloned from an old remote URL:

```bash
git -C ~/.claude/skills/ikhlas-app-ui remote set-url origin https://github.com/shahrulestar/ikhlas.git
```

### Uninstall

```bash
rm -rf ~/.claude/skills/ikhlas-app-ui ~/.cursor/skills/ikhlas-app-ui ~/.codex/skills/ikhlas-app-ui ~/.agents/skills/ikhlas-app-ui
```

### Local development (symlink your working copy)

```bash
ln -sfn "$(pwd)" ~/.claude/skills/ikhlas-app-ui
```

Run it from your local clone of this repo; repeat with `~/.cursor/skills` or `~/.codex/skills` as needed.

### Prototypes (optional)

HTML zakat prototypes are **not** part of the skill install. They live on the separate `prototypes` branch:

```bash
git clone -b prototypes https://github.com/shahrulestar/ikhlas.git ikhlas-prototypes
```

```bash
cd ikhlas-prototypes/prototypes && python3 -m http.server 8765
```

Use prototypes for visual reference only — implement screens from `references/` and `playbook.md`.

---

## How to invoke

**Name the skill explicitly** in your prompt — do not assume auto-discovery:

```text
Use the ikhlas-app-ui skill to implement this action_card in Flutter
```

```text
Use ikhlas-app-ui to build this IKHLAS web header in Next.js
```

**Trigger terms:** IKHLAS, IKH, IDS, Ikhlas App, ikhlas.com web, IKHLAS App UI Styles.

---

## Design system at a glance

Both platforms share the same semantic tokens. Layout differs (390px mobile vs ~1024px web content column).

### Brand colors

| Token | Hex | Usage |
|-------|-----|-------|
| Primary Teal | `#007F7C` | Filled primary CTA, links, active tabs |
| Darker Teal | `#006260` | Pressed CTA |
| Secondary Teal | `#00B2A9` | Home navbar, prayer header (not a CTA) |
| Teal Surface | `#F0F9F9` | action_card background |
| Dark Gold | `#D97F00` | Warning notice, secondary link |
| Black | `#212124` | Headings, active bottom nav label |
| Grey 700 | `#616161` | Secondary body |
| Grey 600 / Grey Dark | `#75767A` | Inactive bottom nav, muted text |
| Grey 300 | `#E0E0E0` | Disabled button |
| Grey 200 | `#EAEAEA` | Card borders, separators |
| Grey Light | `#D9DBE0` | Text field border, web header separator |
| Grey 50 | `#F9F9F9` | Scaffold / card background |
| Red | `#DC3224` | Errors, destructive actions |
| Green | `#067E41` | Success |

Full palette: [references/colors.md](references/colors.md)

### Spacing (4px grid)

`space2`, `space4`, `space8`, `space12`, `space16`, `space24`, `space32`, `space40`, `space48`, `space60`, `space64`, `space80`

**No `space10`.** Map 10px to `space8` (tighter) or `space12` (more breathing room).

Full table: [references/spacing.md](references/spacing.md)

### Typography

**DM Sans** only (Regular 400, Medium 500).

| Style | Size | Usage |
|-------|------|-------|
| H1 | 32 / 42 | Prayer clock, hero numbers |
| H2 | 24 / 32 | Page titles, prices |
| H3 | 20 / 28 | Section titles, greetings |
| H4 | 18 / 25 | Content headings |
| Body | 16 / 24 | Primary body |
| Sub Body | 14 / 21 | Secondary body |
| Caption | 12 / 18 | Captions, notices, nav labels |

Full scale: [references/typography.md](references/typography.md)

### Radius

| Token | Value | Usage |
|-------|-------|-------|
| radius-sm | 4px | Text fields, steppers, thumbnails |
| radius-md | 12px | Buttons, cards, notices, dialogs, sheets (IKHLAS-3640) |
| radius-pill | 24px | Info chips |

### Layout

16px screen margin · 40px between sections · 60px before "End of the section" · navbar 92 · bottom nav 50 + 34. See [references/layout.md](references/layout.md).

### Legacy rule

Older screens use Secondary Teal CTAs, 4px radius and borderless notices. Always implement the IDS component — see [references/legacy-migration.md](references/legacy-migration.md).

---

## Flutter quick start

```dart
padding: EdgeInsets.all(IkhlasSpacing.space16)
color: IkhlasColors.primaryTeal
style: IkhlasTypography.h3
```

See [references/flutter.md](references/flutter.md) for `ThemeExtension` setup and widget patterns.

---

## Next.js quick start

```tsx
<div className="rounded-[var(--ikh-radius-md)] bg-[var(--ikh-teal-surface)] p-[var(--ikh-space-16)]">
  <p className="text-base font-medium text-[var(--ikh-black)]">Title</p>
  <p className="text-sm text-[var(--ikh-grey-800)]">Subtitle</p>
</div>
```

See [references/nextjs.md](references/nextjs.md) for CSS vars, Tailwind v4 `@theme`, and DM Sans loading.

---

## Agent workflows

| Task | Guide |
|------|-------|
| Implement a screen | [playbook.md](playbook.md) |
| UI consistency audit | [playbook.md](playbook.md) |
| Refresh tokens | [playbook.md](playbook.md) |
| Brand / UX rules | [design.md](design.md) |

---

## Repository structure

```
ikhlas/
├── README.md                 ← You are here
├── SKILL.md                  ← Main agent entry point
├── design.md                 ← Brand principles, do/don't, accessibility
├── playbook.md               ← Implement screen, UI audit, token refresh
├── examples/
│   └── implementations.md    ← Before/after design → code samples
└── references/
    ├── tokens.md             ← Master token index (Flutter + Next.js)
    ├── colors.md             ← Full color palette, notice sets, deprecated values
    ├── typography.md         ← DM Sans type scale + Arabic Text
    ├── spacing.md            ← 4px grid (space2–space80) + semantic spacing
    ├── radius-shadows.md     ← Radius scale, no shadows
    ├── layout.md             ← Screen anatomy, screen recipes, web grid
    ├── motion.md             ← Motion defaults, overlay behaviour
    ├── legacy-migration.md   ← Legacy → IDS map, open items
    ├── flutter.md            ← ThemeExtension, spacing, widgets
    ├── nextjs.md             ← CSS vars, Tailwind v4 @theme, fonts
    ├── components/
    │   ├── buttons.md
    │   ├── cards.md
    │   ├── product-card.md
    │   ├── navigation.md
    │   ├── tabs.md
    │   ├── text-field.md
    │   ├── feedback.md
    │   ├── overlays.md
    │   ├── calendar.md
    │   ├── activity-detail.md
    │   └── skeleton-ui.md
    └── patterns/
        ├── states.md
        ├── lists.md
        ├── forms.md
        ├── empty-states.md
        └── umrah-manage-booking.md
```

---

## Contributing

Token values and component specs in this repo should stay in sync with the live design system. If you find drift, open an issue or PR with the corrected token values and reference the semantic name from the design system. Do not commit design-tool URLs, file keys, node IDs or component keys — refer to components and screens by name.

---

## Links

- **GitHub:** https://github.com/shahrulestar/ikhlas
- **IKHLAS:** https://ikhlas.com
