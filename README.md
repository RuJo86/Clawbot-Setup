# /setup-clawbot — OpenClaw Docker Setup Wizard

A Claude Code slash command that walks you through setting up [OpenClaw](https://github.com/openclaw/openclaw) (ClawBot) in a Docker container, step by step.

## What It Does

1. **Checks prerequisites** — Docker, Node.js, Git
2. **Clones OpenClaw** to a directory of your choice
3. **Configures your AI model** — Ollama (free/local), Anthropic, OpenAI, OpenRouter, Gemini
4. **Connects a chat channel** — Telegram, Discord, Slack, WhatsApp, and 20+ others
5. **Generates config files** — `.env` and `openclaw.json`
6. **Builds and launches** the Docker container
7. **Discovers and installs skills** from ClawHub (web search, lead gen, integrations, etc.)
8. **Verifies** your bot is live and responding

## Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- [Node.js](https://nodejs.org/) 22+ installed
- [Git](https://git-scm.com/) installed
- [Claude Code](https://claude.ai/code) CLI installed
- At least one AI model provider (Ollama for free local, or an API key for Anthropic/OpenAI/etc.)
- A chat channel bot token (e.g., Telegram via @BotFather, Discord via Developer Portal)

## Installation

Copy `setup-clawbot.md` into your Claude Code commands directory:

```
~/.claude/commands/setup-clawbot.md
```

On Windows (Git Bash): `C:/Users/<you>/.claude/commands/setup-clawbot.md`

## Usage

In Claude Code, type:

```
/setup-clawbot
```

The wizard will guide you through everything interactively.

## What is OpenClaw?

OpenClaw is a self-hosted personal AI assistant that connects to your existing chat apps (Telegram, Discord, Slack, WhatsApp, iMessage, and more). It runs on your own hardware, supports multiple AI models (including free local models via Ollama), and can be extended with community skills from [ClawHub](https://clawhub.ai).

## Safety

- Never commits `.env` or secrets to git
- Generates secure random gateway tokens
- All API keys stay local on your machine
- Docker container runs with `init` and health checks
