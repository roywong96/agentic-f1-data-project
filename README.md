# Agentic F1

A learning project: a chief of staff agent that answers questions about F1 races by delegating to specialist agents, using [OpenF1](https://openf1.org/) data.

```
You ⇄ chief-of-staff ──▶ pace-analyst ──▶ OpenF1
```

**Status:** Stage 1. One chief and one analyst, defined in Markdown and run by Claude Code.

## Run it

Needs [Claude Code](https://code.claude.com/docs), `curl` and `python3`. OpenF1's historical data (2023 onwards) needs no key.

```bash
claude --agent chief-of-staff
```

Then ask: *What was Norris's fastest lap in the 2025 Australian Grand Prix?*

## What's here

| Path | What it is |
|---|---|
| `.claude/agents/` | One Markdown file per agent: its tools and its instructions |
| `evals/` | Test questions with known answers |
| `CLAUDE.md` | The plan and progress |

## How I set up Git

```bash
# Create the GitHub repo and link it to this folder (once)
gh repo create agentic-f1-data-project --private --source=. --remote=origin

# Save your work
git add .
git status    # check the list before committing
git commit -m "Add chief of staff and pace analyst agents"

# Upload it (first push only; after that, just: git push)
git push -u origin main
```
