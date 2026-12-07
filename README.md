# token-economy

A Claude Code skill to keep the 5-hour and weekly usage limits in check when several long sessions work on one project, without lowering the quality of the work.

## Install

Copy `skills/token-economy/` into `~/.claude/skills/` (all projects) or into `.claude/skills/` of one project:

```sh
git clone https://github.com/Medbouz1/claude-token-economy
cp -r claude-token-economy/skills/token-economy ~/.claude/skills/
```

Claude Code then offers it when usage climbs, before a day that needs a reserve, or when you coordinate several sessions.

## What it covers

The largest levers first: trimming unused plugins and connectors, short contexts with resume notes and `/compact`, effort matched to the task, fewer cross-session wake-ups, a local status pane instead of status questions, reviews sized by risk, a reserve before key days, and checking a model's real cost before switching.

## License

MIT
