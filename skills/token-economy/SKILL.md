---
name: token-economy
description: Keep Claude Code usage limits (5-hour and weekly) in check when several long sessions run on one project, without lowering work quality. Use when the weekly quota climbs fast, before an important day that needs a reserve, or when you coordinate several sessions.
---

# Token economy for multi-session work

Every turn re-reads the whole context: the conversation, every tool and skill definition, every file read so far. A turn's cost grows with context length, and nothing else in a session costs as much. An idle session costs nothing.

## The levers, largest first

1. **Trim what every turn carries.** Plugins and connectors you do not use still put their tool and skill definitions into every turn of every session. Disable the ones a project does not need. Check `/context`: MCP tools, skills and server instructions often reach 50k tokens before the first message.
2. **Keep contexts short.** At the end of each step, have the session write a short resume note (state, next step, open decisions). Then run `/compact` or continue in a fresh session from that note. Do it at step ends, never mid-task.
3. **Match effort to the task.** Use medium for relays, status checks and registers. Use high for code. Use extra-high or max only for design, plans with real risk, and reviews.
4. **Wake sessions less.** Every message to a session costs it a full turn over its context. Batch messages, and report only at step ends or blockers. Replace frequent "anything to do?" check-ins with a status pane or a longer interval.
5. **Show state without the model.** A pane or status line that reads session state locally costs nothing to run. Use one instead of asking the model "where are we?".
6. **Size the reviews by risk.** Fresh-context reviewers and verifiers are worth their cost on code with real stakes. Use one reviewer for low-risk code.
7. **Reserve before a key day.** Watch the weekly percentage. Set a stop line (for example 93 %) above which only the critical session works until the reset. Keep side projects off the night before.
8. **Check the model's cost before switching.** A model with its own weekly cap can still count against the shared 5-hour and weekly limits. Switch only if it is cheaper at the same quality.

## What does not save

- Closing an idle session: it costs nothing while idle.
- Writing in English instead of your language: the gain is a few percent of the total, because code and tool output dominate. A misunderstood instruction costs more.

## Quick routine

- Before heavy work: check the 5-hour and weekly usage.
- At each step end: write a resume note, then compact.
- Weekly: review enabled plugins and connectors against what the project uses.
