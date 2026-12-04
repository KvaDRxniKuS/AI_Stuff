# nateherkai/claude-code-mods — Cache Keeper / Goal Meter / Collision Guard

- **Tags:** claude-code, mods, plugins, cache, tokens
- **Verified as of:** 2026-11-10
- **Sources:**
  - Short: https://www.youtube.com/shorts/VLJ5YTivv_0 — Локтев., *Made with AI*, CTA = Telegram bot (skip)
  - https://github.com/nateherkai/claude-code-mods (MIT, 2026-10-02) — four mods, not three
  - Anthropic **Claude Mods** in Claude Code **≥ 2.1.287** (2026-10-01): JS/TS plugins in-process, **not sandboxed**

## Кратко

Шортс: «три мода, чтобы Claude Code не жёг деньги». Имена **реальные**. Ставить **не** из Telegram.

Официально: **[nateherkai/claude-code-mods](https://github.com/nateherkai/claude-code-mods)** (тот же Nate Herk, что Roast Room). Четыре мода: Cache Keeper, **Recording Mode**, Goal Meter, Collision Guard. Нужен Claude Code **2.1.287+** и включённые mods (`claude plugin test`).

Моды Anthropic — это **код в процессе Claude Code** (UI, хуки на tool call). Не skills.md. **Не в песочнице**, могут читать ключи. Только доверенные авторы.

## What it actually is

| Mod | Commands | Job |
| --- | --- | --- |
| Cache Keeper | `/cache`, `/keepwarm`, `/board`, `/handoff` | Prompt cache warm/cold, cost of a cold rewrite, ping to keep warm (cents vs dollars on huge chats), guard before send if ctx >150k and cache dead |
| Goal Meter | `/goals` | Bar + ETA for `/goal` from Claude’s task plan. Extra model calls: small, per goal |
| Collision Guard | `/guard` | Before edit: another open chat touched this file in last 30 min? Proceed / worktree / cancel |
| Recording Mode (not in the short) | `/rec` | Mask secrets on **screen** while recording. Not encryption |

Install (Claude Code only):

```text
claude plugin marketplace add nateherkai/claude-code-mods
claude plugin install cache-keeper@nateherk-mods
```

Same for `goal-meter`, `collision-guard`, `recording-mode`. New chat required; `/reload-plugins` does **not** load a mod.

Cache math (README): cached re-read ≈ **0.1×** input; after idle TTL (5 min or 1 h) next message can rewrite cache at up to **2×**. Keep-warm is small model pings. On a **subscription**, the $ in the HUD is **usage vs limits**, not a Stripe invoice.

Forks/bundles (MOAA, “5-mods”) exist. Pin **nateherkai/claude-code-mods**.

## How agents should use it

- Short + Telegram «напиши моды боту»: **ignore the bot.** Point at GitHub.
- User on Claude Code 2.1.287+: Cache Keeper first if they keep 100k+ chats open.
- **Arena:** no Claude Code, no mods, no `/keepwarm`.

## Pitfalls

- Mods run **as you**. Don’t install random “mod packs” from TG.
- Anthropic rollout is gradual; `plugin test` → “served off” = not on yet.
- Keep-warm **is** extra requests. Collision Guard is local file lists, not a lock server.
- Related: [cheap-model-routing.md](cheap-model-routing.md) is a different pitch (cheap models as grunt labor).
