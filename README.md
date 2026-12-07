<p align="center"><img src="assets/banner.svg" alt="token-economy: make your Claude Code usage limits last the week" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-22C55E"></a>
  <img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-A855F7">
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-none-60A5FA">
</p>

**Running out of Claude Code quota by Wednesday?** Usually not because of the work itself. Every turn re-reads the whole context: every tool, every skill, the whole conversation. With several long sessions on one project, that overhead dominates.

`token-economy` is a single-file skill. It tells Claude which levers to pull, largest first, so your 5-hour and weekly limits last without cutting corners on quality.

## Where the tokens go

<p align="center"><img src="assets/per-turn.svg" alt="What every turn re-reads: about 90k tokens of tools and skills before your first word, then a conversation that keeps growing" width="90%"></p>

The figures above come from a real session: tools and skills cost about **90k tokens on every turn**, before a single word of the conversation. Add a long conversation and each "quick check" becomes expensive.

## The eight levers

<p align="center"><img src="assets/levers.svg" alt="The eight levers, largest first" width="90%"></p>

## What it looks like

<p align="center"><img src="assets/demo.svg" alt="An example session: Claude sets a reserve, lists unused plugins, compacts sessions at step ends, slows check-ins" width="90%"></p>

*Illustration of the skill's routine. Names and numbers are examples.*

## Install (30 seconds)

```sh
git clone https://github.com/Medbouz1/claude-token-economy
cp -r claude-token-economy/skills/token-economy ~/.claude/skills/
```

Or copy it into one project only: `.claude/skills/token-economy/`.

Then just work. Claude reaches for it when usage climbs, before a day that needs a reserve, or when you coordinate several sessions. You can also ask directly: *"use token-economy, weekly is at 80%"*.

## What does not help

| Myth | Reality |
| --- | --- |
| Close idle sessions | An idle session costs nothing |
| Switch to English | A few percent at most: code and tool output dominate |
| Use the biggest model's separate cap | It can still count against the shared 5-hour and weekly limits |

## FAQ

**Does it lower quality?** No. It never removes reviews where the stakes are real, and keeps max effort for design and risky plans. It cuts repeated overhead, not thinking.

**Does it need anything installed?** No. It is one Markdown file.

**Does it work with one session?** Yes. Levers 1 to 3 help any long session.

## Contributing

Found a lever that saved you quota? Open an issue or a pull request, with a before/after `/context` or usage reading if you have one.

## License

MIT
