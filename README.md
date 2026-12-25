# unslop-landing

Cursor **agent skill** for turning vibecoded / AI-looking landing and marketing pages into designed product surfaces.

**Not project-specific.** Use it on any site. Project kits (e.g. RUTA cream/sea/gold) are optional locks *inside* the skill when that repo is the workspace.

This is an unslop pass: keep the product and the established brand, then raise craft. It is not a from-scratch redesign skill.

## What it does

- Kevin K.–style craft checklist (type, spacing, clutter, images, motion)
- Sitewide continuity (section/page transitions, parallax, scroll motion, cursor, media, micro-interactions)
- Lean-code / performance unslop (delete dead weight, motion budget, smooth mobile)
- Ask short multiple-choice questions before inventing defaults
- Score the result Pass / Fail / N/A, including continuity and lean-code rows

## Install for Cursor

The skill folder must be named `unslop-landing` and contain `SKILL.md`.

Personal skills (Agents Window and local Cursor):

`~/.cursor/skills/unslop-landing/`

Both Agents Window and Terminal UI also read:

`~/.agents/skills/unslop-landing/`

```bash
# first time — pick the folder your Cursor surface reads
git clone https://github.com/dannytacuna-maker/unslop-landing.git ~/.cursor/skills/unslop-landing

# later machines / refresh
cd ~/.cursor/skills/unslop-landing && git pull
```

On Windows the usual path is:

`C:\Users\<you>\.cursor\skills\unslop-landing\`

For one project only, clone or copy the same folder to `.cursor/skills/unslop-landing/` in that repo.

## Can I edit it on GitHub?

**Yes.** Edit `SKILL.md`, `reference.md`, or the files in `examples/` in the GitHub web UI (or via PR).

Important: Cursor does **not** read GitHub live. After you change the skill on GitHub, **pull** into the local skills folder so agents pick it up.

Workflow that works well:

1. Edit on GitHub **or** edit locally under the installed skills folder
2. Commit + push so GitHub stays the source of truth
3. On every machine that runs Cursor: `git pull` in that skills folder

## Files

| File | Role |
|------|------|
| `SKILL.md` | Main instructions agents follow |
| `reference.md` | Scorecard, pass criteria, overlays, Codex stub |
| `examples/sample-audit.md` | How to write the opening audit |
| `examples/sample-questions.md` | Starting bank of multiple-choice questions |
| `examples/sample-report.md` | How to write the finished report |

## License

Use freely across your projects.
