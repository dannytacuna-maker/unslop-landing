# unslop-landing

Cursor **agent skill** for turning vibecoded / AI-looking landing and marketing pages into designed product surfaces.

**Not project-specific.** Use it on any site. Project kits (e.g. RUTA cream/sea/gold) are optional locks *inside* the skill when that repo is the workspace.

## What it does

- Kevin K.–style craft checklist (type, spacing, clutter, images, motion)
- Sitewide continuity (section/page transitions, parallax, scroll motion, cursor, media, micro-interactions)
- Lean-code / performance unslop (delete dead weight, motion budget, smooth mobile)
- Ask short multiple-choice questions before inventing defaults

## Install for Cursor

Cursor loads personal skills from:

`~/.cursor/skills/unslop-landing/`

```bash
# first time
git clone https://github.com/dannytacuna-maker/unslop-landing.git ~/.cursor/skills/unslop-landing

# later machines / refresh
cd ~/.cursor/skills/unslop-landing && git pull
```

On Windows the usual path is:

`C:\Users\<you>\.cursor\skills\unslop-landing\`

## Can I edit it on GitHub?

**Yes.** Edit `SKILL.md` or `reference.md` in the GitHub web UI (or via PR).

Important: Cursor does **not** read GitHub live. After you change the skill on GitHub, **pull** into `~/.cursor/skills/unslop-landing/` so local agents pick it up.

Workflow that works well:

1. Edit on GitHub **or** edit locally under `~/.cursor/skills/unslop-landing/`
2. Commit + push so GitHub stays the source of truth
3. On every machine that runs Cursor: `git pull` in that skills folder

## Files

| File | Role |
|------|------|
| `SKILL.md` | Main instructions agents follow |
| `reference.md` | Scorecard + Codex stub |

## License

Use freely across your projects.
