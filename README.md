# Pitch Agent

A CLI agent that generates CapitalG-style investment research packets for growth-stage companies. Powered by the [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python).

**One company name in, one structured Markdown pitch packet out.**

## What It Does

Given a company name, the agent autonomously:
1. Searches the web for company info, press, funding, and competitors
2. Builds a bottoms-up TAM with labeled assumptions
3. Evaluates fit against CapitalG's four investment themes (Infrastructure, Vertical AI, Physical AI, Frontier Tech)
4. Compiles business quality metrics (ARR, NRR, Rule of 40, etc.)
5. Constructs a competitive landscape matrix
6. Writes bull/bear/base scenarios with specific evidence
7. Outputs a pitch-ready Markdown file to `./output/`

## Setup

```bash
# Install dependencies (requires uv)
uv sync

# Set your API key (if not already authenticated via `claude` CLI)
export ANTHROPIC_API_KEY="your-key"
```

## Usage

```bash
# Run with a company name
uv run python agent.py "Braintrust"
uv run python agent.py "OpenRouter"
uv run python agent.py "Physical Intelligence"

# Interactive mode (prompts for company name)
uv run python agent.py
```

Output is written to `./output/{company}_{timestamp}/pitch.md`.

## Configuration

Key parameters in `agent.py`:
- `max_turns`: Maximum agent turns (default: 50). Raise to 75 if research truncates.
- `permission_mode`: Set to `"acceptEdits"` for unattended file writes.
- `allowed_tools`: WebSearch, WebFetch, Read, Edit, Write, Bash, Glob, Grep.
