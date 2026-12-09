# Obsidian Connectors + Karpathy LLM Wiki — shared vault, not a hive mind

- **Tags:** obsidian, skills, claude, chatgpt, karpathy, memory
- **Verified as of:** 2026-12-09
- **Sources:**
  - Short: https://www.youtube.com/shorts/XQa6k20HnC4 — Артём | нейросети, *Made with AI*, CTA Telegram (skip)
  - Official: https://obsidian.md/help/connectors · https://github.com/obsidianmd/obsidian-skills (MIT, **57 596★** GitHub API)
  - Karpathy gist (Apr 2026): https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f — idea file, **not** an Obsidian product

## Кратко

Шортс: бесплатный Obsidian «официальные коннекторы», Claude+ChatGPT «один мозг», 56k★, Claude Code + LLM Wiki Карпаты, три папки. Telegram «обсидиан» — **нет**.

Две разные вещи, склеенные в ролике:

1. **Obsidian Connectors** (ноя 2026) — официальные **Agent Skills** (`obsidianmd/obsidian-skills`). Учат агента писать wikilinks / Bases / Canvas и (опционально) дергать CLI. **Не MCP.** Плагин в каталогах Claude и ChatGPT. Cursor — да. ★ ≈ 57k — этот репо.
2. **LLM Wiki** Карпаты — gist: сырьё / вики / схема (`CLAUDE.md`). Агент **компилирует** связанный markdown. Obsidian — просмотр. Папки в ролике «исходники / вики / результаты» ≈ raw / wiki / answers, не фича коннектора.

«Один общий мозг» = **одна папка markdown**. Сессии Claude и ChatGPT **не** делят чат. Заметки на диске твои; **прочитанная** заметка уходит в модель провайдера.

## What it actually is

Help: connectors send **nothing by themselves**. Obsidian still has no built-in AI.

```text
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
```

ChatGPT/Codex/Dots: plugin directory. Cursor Marketplace: Obsidian.

Skills: `obsidian-markdown`, `obsidian-bases`, `json-canvas`, `obsidian-cli` (desktop app + CLI on), `obsidian-headless`, `defuddle`, `knap`. Format skills work if the agent can read/write the vault folder. Cloud agents without a local shell cannot use CLI.

Karpathy: ingest → update entity/concept pages; query against the wiki; lint. `index.md` + `log.md`. Not RAG-from-scratch each time. Implementations exist (Obsidian plugins, Claude Code skills) — pin the **gist** as the spec, not a random “Karpathy wiki” app.

Dumping ChatGPT “memory” into `raw/` then compiling with Claude Code is a **user workflow**, not something Obsidian ships. Privacy: that dump is now files + later model context.

## How agents should use it

- Short + Telegram: **ignore the bot.** Point at help + `obsidianmd/obsidian-skills` + Karpathy gist.
- User wants Claude/ChatGPT to stop forgetting: a **vault of notes** both can open. Still have to point the agent at it each session (or a skill/project).
- **Arena:** no Obsidian app. Don’t invent an MCP. Don’t paste someone’s memory dump into chat.

## Pitfalls

- Community “Obsidian MCP” ≠ official connectors. Official MCP was still roadmap as of late 2026.
- Muse/cloud: `obsidian-cli` won’t run; Headless may sync the vault **into that cloud**.
- Keep API keys **out** of the vault.
