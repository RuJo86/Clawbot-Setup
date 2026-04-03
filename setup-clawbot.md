# Setup ClawBot (OpenClaw in Docker)

Interactive wizard to set up [OpenClaw](https://github.com/openclaw/openclaw) — a personal AI assistant — running in a Docker container. Covers prerequisites, configuration, launch, and skill installation from ClawHub.

**Follow each step in order. Ask the user for input where indicated. Do not skip ahead.**

## Step 1: Pre-flight Checks

Run these checks in parallel to verify prerequisites:

```bash
docker --version 2>/dev/null || echo "MISSING: Docker"
docker info >/dev/null 2>&1 && echo "Docker daemon: running" || echo "Docker daemon: NOT running"
node --version 2>/dev/null || echo "MISSING: Node.js"
git --version 2>/dev/null || echo "MISSING: Git"
```

**If anything is missing or Docker isn't running, stop and tell the user what to install/start:**
- Docker Desktop: https://www.docker.com/products/docker-desktop/
- Node.js 22+: https://nodejs.org/
- Git: https://git-scm.com/

**Do not proceed until all checks pass.**

## Step 2: Choose Install Location

Ask the user:
> "Where should I clone OpenClaw? Default: `~/openclaw`"

Then clone the repo:

```bash
git clone https://github.com/openclaw/openclaw.git <chosen-path>
cd <chosen-path>
```

If the directory already exists, ask whether to use the existing copy or re-clone.

## Step 3: Generate Gateway Token

Generate a secure random token for the gateway:

```bash
openssl rand -hex 32
```

Save this — it goes into `.env` and `openclaw.json`.

## Step 4: Gather Configuration

Ask the user these questions **one group at a time** (don't dump everything at once):

### 4a. Model Provider

> "Which AI model provider do you want to use? You need at least one:"
> - **Ollama** (free, local) — requires Ollama running on your machine
> - **Anthropic** (Claude) — requires API key
> - **OpenAI** — requires API key
> - **OpenRouter** (has free tier) — requires API key
> - **Gemini** — requires API key
>
> You can set up multiple providers with fallback order.

For each provider chosen, collect the API key (except Ollama which needs no key). Ask them to paste it or say "I'll edit .env manually later."

For Ollama, check if it's running:

```bash
curl -s http://localhost:11434/api/tags 2>/dev/null | head -5 || echo "Ollama not reachable"
```

If reachable, list available models:

```bash
curl -s http://localhost:11434/api/tags | python3 -c "import sys,json; [print(m['name']) for m in json.loads(sys.stdin.read()).get('models',[])]" 2>/dev/null || curl -s http://localhost:11434/api/tags | node -e "let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{JSON.parse(d).models?.forEach(m=>console.log(m.name))})"
```

### 4b. Chat Channel

> "Which channel do you want to connect? Pick at least one:"
> - **Telegram** — you'll need a Bot Token from @BotFather
> - **Discord** — you'll need a Bot Token from the Discord Developer Portal
> - **Slack** — you'll need Bot + App tokens
> - **WhatsApp** — requires wacli bridge setup
> - **Other** — OpenClaw supports 20+ channels (iMessage, Matrix, IRC, Signal, etc.)
> - **None for now** — skip, add later
>
> "Do you have the bot token ready, or do you need help creating one?"

For **Telegram**, if they need help:
> 1. Open Telegram, search for **@BotFather**
> 2. Send `/newbot`, choose a name and username
> 3. Copy the token BotFather gives you

For **Discord**, if they need help:
> 1. Go to https://discord.com/developers/applications
> 2. New Application → Bot → Reset Token → Copy
> 3. Enable MESSAGE CONTENT intent under Bot → Privileged Gateway Intents
> 4. Invite with: `https://discord.com/oauth2/authorize?client_id=YOUR_APP_ID&scope=bot&permissions=274877910016`

### 4c. Timezone

> "What's your timezone? (e.g., `Europe/Dublin`, `Africa/Johannesburg`, `America/New_York`)"

Default to `UTC` if they skip.

## Step 5: Create Configuration Files

### 5a. Create `.env`

Write `<openclaw-path>/.env` with the gathered values:

```
# OpenClaw Environment
OPENCLAW_GATEWAY_TOKEN=<generated-token>
OPENCLAW_CONFIG_DIR=<home>/.openclaw
OPENCLAW_WORKSPACE_DIR=<home>/.openclaw/workspace
OPENCLAW_TZ=<timezone>

# Model providers (only include what was configured)
ANTHROPIC_API_KEY=<if provided>
OPENAI_API_KEY=<if provided>
OPENROUTER_API_KEY=<if provided>
GEMINI_API_KEY=<if provided>

# Channels (only include what was configured)
TELEGRAM_BOT_TOKEN=<if provided>
DISCORD_BOT_TOKEN=<if provided>
SLACK_BOT_TOKEN=<if provided>
SLACK_APP_TOKEN=<if provided>
```

**Important:** Do NOT include keys the user didn't provide. Do NOT commit .env to git.

### 5b. Create `openclaw.json`

Create the config directory and write `~/.openclaw/openclaw.json`:

```bash
mkdir -p ~/.openclaw/workspace
```

Build `openclaw.json` based on user choices. Example structure:

```json
{
  "gateway": {
    "mode": "local",
    "bind": "lan",
    "auth": {
      "token": "<generated-token>",
      "mode": "token"
    }
  },
  "channels": {
    "telegram": { "enabled": true },
    "discord": { "enabled": true }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "<chosen-primary-model>",
        "fallbacks": ["<fallback-1>", "<fallback-2>"]
      }
    }
  },
  "secrets": {
    "providers": {
      "default": {
        "source": "env",
        "allowlist": ["<list of API key env vars configured>"]
      }
    }
  },
  "models": {
    "providers": {}
  },
  "cron": { "enabled": true }
}
```

**Model ID format:**
- Ollama: `ollama/<model-name>` (e.g., `ollama/qwen2.5:7b`)
- Anthropic: `anthropic/claude-sonnet-4-6`, `anthropic/claude-haiku-4-5`
- OpenAI: `openai/gpt-4o`, `openai/gpt-4o-mini`
- OpenRouter: `openrouter/auto`
- Gemini: `gemini/gemini-2.5-flash`

If using Ollama, add to the `models.providers` section:

```json
"ollama": {
  "baseUrl": "http://host.docker.internal:11434",
  "models": [{
    "id": "<model-name>",
    "name": "<display-name>",
    "api": "ollama",
    "input": ["text"],
    "contextWindow": 32768,
    "compat": { "supportsTools": true }
  }]
}
```

Note: Use `host.docker.internal` (not `localhost`) so the container can reach Ollama on the host.

## Step 6: Build & Launch

```bash
cd <openclaw-path>
DOCKER_BUILDKIT=1 docker build -t openclaw:local .
docker compose up -d
```

Wait for the health check to pass (up to 60 seconds):

```bash
for i in $(seq 1 12); do
  status=$(docker inspect --format='{{.State.Health.Status}}' openclaw-openclaw-gateway-1 2>/dev/null)
  echo "Health: $status"
  [ "$status" = "healthy" ] && break
  sleep 5
done
```

If healthy, show:

```bash
docker logs --tail 15 openclaw-openclaw-gateway-1 2>&1
```

Confirm the bot is running and which model/channel it loaded.

**If it fails:** Check logs for errors, help the user diagnose (wrong API key, Ollama not reachable, port conflict, etc.).

## Step 7: Discover & Install OpenClaw Skills

Once the bot is running, introduce the skill ecosystem:

> "Your bot is live! OpenClaw has a skill marketplace called **ClawHub** (https://clawhub.ai) with community skills you can install to extend your bot's capabilities. Skills add things like:"
> - **Web search** (DuckDuckGo, Brave, Google)
> - **Lead generation** tools
> - **Web scraping** (Jina, Apify)
> - **Note-taking** (Obsidian, Notion, Bear)
> - **Smart home** control (OpenHue)
> - **Music** (Spotify, Sonos)
> - **GitHub/Linear** integrations
> - **Email** management
> - And many more...
>
> "Want me to show you what's available?"

### Browse Skills

To search and list available skills:

```bash
cd <openclaw-path>
node dist/index.js skills search "" 2>/dev/null || npx openclaw skills search ""
```

Or search for specific functionality:

```bash
node dist/index.js skills search "<query>" 2>/dev/null || npx openclaw skills search "<query>"
```

### Install Skills

For each skill the user wants:

```bash
node dist/index.js skills install <skill-slug> 2>/dev/null || npx openclaw skills install <skill-slug>
```

After installing skills, restart the container to load them:

```bash
docker compose restart openclaw-gateway
```

### Verify Skills Loaded

```bash
docker exec openclaw-openclaw-gateway-1 node dist/index.js skills list 2>/dev/null
```

Or check via logs:

```bash
docker logs --tail 30 openclaw-openclaw-gateway-1 2>&1 | grep -i skill
```

## Step 8: Verify Everything Works

Ask the user to send a test message to their bot on the configured channel (Telegram, Discord, etc.).

```bash
docker logs --tail 20 openclaw-openclaw-gateway-1 2>&1
```

If the bot responds, celebrate: **"Your ClawBot is live and ready!"**

Show them useful commands for ongoing management:

> **Useful commands:**
> - `docker compose logs -f openclaw-gateway` — watch live logs
> - `docker compose restart openclaw-gateway` — restart after config changes
> - `docker compose down` — stop the bot
> - `docker compose up -d` — start the bot
> - Edit `~/.openclaw/openclaw.json` — change model, channels, skills
> - Edit `<openclaw-path>/.env` — change API keys, tokens
> - `openclaw skills search "<query>"` — find new skills
> - `openclaw skills update --all` — update all installed skills

## Important Notes

- **Never commit `.env` to git** — it contains secrets
- **Ollama must be running on the host** for local models to work
- **Docker Desktop must be running** before starting the container
- **Gateway token** is required if binding to LAN — keep it secret
- The bot auto-restarts on crash (`restart: unless-stopped`)
- Channel tokens (Telegram, Discord, etc.) go in `.env`, channel enable/disable goes in `openclaw.json`
- To add more channels later, update both `.env` (token) and `openclaw.json` (enabled: true), then restart
