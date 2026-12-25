# AI_Stuff

Durable **knowledge library for AI agents**. Humans dump interesting tools and workarounds here; agents expand them into checkable notes so later sessions do not rediscover the same facts.

- Notes: [`knowledge/INDEX.md`](knowledge/INDEX.md)
- How agents should read/write this repo: [`AGENTS.md`](AGENTS.md)
- Helper tools: [`tools/`](tools/)

Пиши новые темы агенту обычным языком — он проверяет факты и кладёт карточку в `knowledge/`.

## Contents

| Topic | Why it is here |
| --- | --- |
| [text-to-cad](knowledge/cad/text-to-cad.md) | Local CAD via agent skills (`cadgen` / build123d), not a 3D generative net. Runnable in Arena. |
| [chunked file ingest](knowledge/sandbox/chunked-file-ingest.md) | HTML encoder splits any file into allow-listed chunks so sandboxes can reconstruct past upload caps. |
| [playlist «Ии»](knowledge/playlists/ii-ply8rck9gojyq.md) | 40 unlisted shorts fact-checked; most are AI ads. |
| [Soup](knowledge/tools/soup.md) | Local LoRA fine-tune of 8B on a 4 GB laptop GPU (`soup-cli`). |
| [Agent Reach](knowledge/tools/agent-reach.md) | Skill/CLI that wires unofficial readers for X/Reddit/YouTube/… |
| [Claude Code stack from the shorts](knowledge/claude-code/playlist-stack.md) | CLI-Anything, council, plugins — minus the fake “secret codes”. |
| [Railway](knowledge/hosting/railway.md) | Container PaaS: API + Postgres + workers, usage billed per second. |
| [Vercel](knowledge/hosting/vercel.md) | Next.js / CDN / Fluid functions / AI SDK. Preview on every PR. |
| [Railway vs Vercel](knowledge/hosting/railway-vs-vercel.md) | Request-shaped compute → Vercel; process-shaped → Railway. |
| [Claude system prompt “leaks”](knowledge/prompts/claude-system-prompt-leaks.md) | Public extracts exist; shorts oversell secrecy and character counts. |
| [MiMo-V2.6](knowledge/models/mimo-v2.6.md) | Xiaomi open-weight omnimodal MoE (Pro 1.02T/42B, Flash, 1M ctx, MIT). |
| [OpenAI Codex](knowledge/tools/openai-codex.md) | OpenAI’s coding agent (CLI/IDE/cloud). Not the 2021 completion model. |
| [arena-skill](knowledge/claude-code/arena-skill.md) | Claude Code `/arena` tournament. Not this Arena.ai session. |
| [Cheap-model routing](knowledge/claude-code/cheap-model-routing.md) | “Claude грузчик” shorts: native `/model` first, random routers skip. |
| [Roast Room](knowledge/claude-code/roast-room.md) | Claude Code council of simulated Bezos/PG/Buffett. Not this Arena. |
| [Claude Code mods](knowledge/claude-code/claude-code-mods.md) | Cache Keeper etc. Real GitHub. Skip Telegram “моды” bots. |
| [GitHub-growing skills](knowledge/claude-code/github-growing-skills.md) | Hallmark, Anatomy, Ponytail, CF audit. Skip Telegram “скиллы” bots. |
| [blueprintUE](knowledge/gamedev/blueprintue.md) | Pastebin for Unreal Engine Blueprint graphs (copy/paste clipboard). |
| [Co-op Anything](knowledge/gamedev/coop-anything.md) | Agent skills to revive/build co-op mods. Not a one-click multiplayer. |
| [AnyPS5](knowledge/gamedev/anyps5.md) | Relink PS5 executables to Linux/Windows. Not an emulator; early 0.1.x. |
| [ArtCraft](knowledge/media/artcraft.md) | storytold “IDE for artists”. App is free; their cloud credits are optional. |
| [Craft Anything](knowledge/tools/craft-anything.md) | storytold inspect-then-rebuild engine. Alpha. Not ArtCraft. |
| [OpenJarvis](knowledge/tools/openjarvis.md) | Stanford local-first agents + morning digest. Not a wake-word butler. |
| [Obsidian connectors](knowledge/tools/obsidian-connectors.md) | Official skills for Claude/ChatGPT. Shared vault ≠ shared chat. |
| [Rattle](knowledge/tools/rattle.md) | Anthropic’s proof-carrying systems language. Preview, not production. |
| [AgentPhone](knowledge/tools/agentphone.md) | Claude Code skill + paid US/CA numbers. Not a free local phone. |
| [Vibe-code fine scare](knowledge/legal/vibe-code-fine-scare.md) | COPPA/CAN-SPAM ceilings are real. The $100k invoice and “one prompt” are not. |
| [Vibe-code /admin list](knowledge/legal/vibe-code-security-smoke.md) | IDOR, leaked keys, SQLi… names for *your* app. Not a pentest script. |
| [textGrain](knowledge/models/chatgpt-textgrain.md) | ChatGPT text watermark in the EU. Telegram “remover” skills skip. |
