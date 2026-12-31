# AGENTS.md

The owner's personal agent skills. The repo has one owner and no other contributors. Keep changes small and in the style of what's already here.

## Layout

- `.agents/skills/<name>/`: agent skills, one per folder. Codex and Gemini CLI read this path. `.claude/skills` is a symlink to it for Claude Code, so never replace it with a real folder.
- `package.json`: only holds `pnpm sync`, which updates the owner's global skills from `main`. Don't add dependencies.

## Skills

The repo is the source of truth for the owner's skills. Edit them in `.agents/skills/`, never in `~/.agents/skills`, which `npx skills update -g` overwrites from `main`.

- Most skills are forks of upstream repos and many have local edits. Don't run `npx skills add` or `npx skills update` inside this repo: that would pull upstream over the edits. Merge upstream changes by hand.
- When you add or remove a skill, update the table in `.agents/skills/README.md`, including its source and license. Keep any upstream `LICENSE` file in the skill's folder.
