# harness-engineering

An agent skill based on OpenAI's [Harness Engineering](https://openai.com/index/harness-engineering/) blog post — a practical guide for building environments, feedback loops, and control systems that let AI coding agents do reliable work at scale.

## What is this skill?

OpenAI built a million-line production codebase with **0 manually-written lines of code** using Codex agents. This skill distills their published lessons into an actionable guide for structuring agent-first repositories.

It covers:

- **Knowledge Architecture** — How to structure `AGENTS.md` and `docs/` so agents have a map, not a 1,000-page manual
- **Agent Legibility** — Making your app, logs, metrics, and UI directly accessible to the agent
- **Mechanical Enforcement** — Enforcing architecture and taste via linters and CI, not docs
- **Throughput Philosophy** — Why minimal blocking gates and short-lived PRs are correct in high-throughput agent systems
- **Entropy Management** — Replacing manual cleanup with recurring background agent tasks (golden principles + automated GC)

## Install

```bash
npx skills add KunalSin9h/openai-harness@harness-engineering
```

## Usage

The skill activates when you're:

- Starting an agent-first project
- Structuring a repository for AI coding agents
- Wanting to increase agent throughput and reliability
- Setting up feedback loops for autonomous agent workflows

## Source

Based on: [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) by Ryan Lopopolo, OpenAI (February 11, 2026)
