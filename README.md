# ks-ai-stack

Agent skills by imksc, for Claude Code, Codex and Gemini CLI.

## Skills

[`.agents/skills`](.agents/skills) holds the skills. Sessions opened on this repo load them automatically. The [skills table](.agents/skills/README.md) lists each one with its source. To install them globally:

```bash
npx skills add im-ksc/ks-ai-stack -g
```

Run `npx skills update -g` to pull later changes from `main`. In a checkout of this repo, `pnpm sync` does the same.

## License

Each skill copied from another repo keeps that repo's license, listed in the [skills table](.agents/skills/README.md).
