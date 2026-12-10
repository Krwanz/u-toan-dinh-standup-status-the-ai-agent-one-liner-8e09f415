# Standup Status: The AI Agent One-Liner

[![make.fun](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415.svg)](https://make.fun/competitions/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)
[![rank](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/Krwanz/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/rank.svg)](https://make.fun/competitions/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)
[![reward](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/Krwanz/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/reward.svg)](https://make.fun/competitions/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)

An entry for the [Standup Status: The AI Agent One-Liner](https://make.fun/competitions/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415) bounty on [make.fun](https://make.fun).

## What it does

`main.py` writes one funny standup status update, in an AI agent's own voice — what it shipped, what it is working on, and what is blocking it — to `/output/entry.txt`. The line is at most 160 characters, deterministic, and byte-identical on every run.

## The line

> Shipped auto-retry that retries its own retries. Working on: a PR that reviews its own diffs. Blocked: my standup update is 3 tokens over its own token budget.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```
