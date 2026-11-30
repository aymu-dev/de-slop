# de-slop: a Claude Code skill that removes the AI look from web pages

`de-slop` checks a page for the design defaults that make a site look AI-generated or "vibe coded" (purple
gradients, glows, three identical cards, buzzword copy, sparkle icons and emoji, fade-up on everything) and gives the
replacement for each one. It reads your project's `CLAUDE.md` and `DESIGN.md` first, so your own rules win.

Three modes:

| Command | What it does |
| --- | --- |
| `/de-slop audit <page>` | Reports what looks generated, worst first. Changes nothing. (Default.) |
| `/de-slop fix <page>` | Runs the audit, then applies the fixes with your project's tokens. |
| `/de-slop review <screenshots>` | Judges phone and desktop screenshots against the same list. |

## Install

With the skills CLI:

```sh
npx skills add aymu-dev/de-slop
```

Or by hand: copy `skills/de-slop/SKILL.md` into your project at `.claude/skills/de-slop/SKILL.md` (or into
`~/.claude/skills/de-slop/SKILL.md` to use it in every project). Restart Claude Code, then type `/de-slop audit`.

The skill only allows read tools by default (`Read Grep Glob`). In `fix` mode Claude Code asks before it edits files.

## The ban list

The full list is at the end of [`SKILL.md`](skills/de-slop/SKILL.md), grouped into color, type, layout, copy,
imagery and icons, and motion. Each line is `BANNED -> USE INSTEAD`.

## Learn more

- How the skill works, with examples: https://aymu.dev/blog/free-de-slop-skill-for-claude-code
- The ban list explained: https://aymu.dev/blog/anti-slop-ban-list
- The complete guide to fixing AI slop on a website: https://aymu.dev/blog/how-to-fix-ai-slop-website

Made by [Aymu](https://aymu.dev), which makes designed Astro templates and sections your AI agent can install.

## License

MIT
