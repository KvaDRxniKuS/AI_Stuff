# Four “fastest-growing” Claude skills (Hallmark / Anatomy / Ponytail / Cloudflare audit)

- **Tags:** claude-code, skills, hallmark, anatomy, ponytail, security-audit
- **Verified as of:** 2026-12-04
- **Sources:**
  - Short: https://www.youtube.com/shorts/KB0RFNfJ3Y8 — Локтев., *Made with AI*, CTA = Telegram bot (skip)
  - Same list in other shorts, e.g. “7 fastest-growing skills” (Hallmark, Anatomy, ECC, Impeccable, Ponytail, Matt Pocock skills, Cloudflare audit)
  - https://github.com/Nutlope/hallmark (MIT, Together AI / Hassan) — ~67k★ API snapshot
  - https://github.com/wheresryan22/anatomy (MIT, Ryan) — ~30k★
  - https://github.com/DietrichGebert/ponytail (MIT) — ~205k★; pin this repo / `@dietrichgebert/ponytail` only
  - https://github.com/cloudflare/security-audit-skill (MIT) — ~82k★
  - Cloudflare blog: https://blog.cloudflare.com/build-your-own-vulnerability-harness/ (2026-06) — **7,245** is the **internal fleet harness**, not one run of the public skill

## Кратко

Шортс: четыре бесплатных скилла «из подборки самых быстрорастущих на GitHub». Имена **реальные**. Ставить **не** из Telegram.

| Name in short | Repo | Job |
| --- | --- | --- |
| Hallmark | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | Anti-slop **web design**. Themes + browser lint of AI tells. `/hallmark` |
| Anatomy | [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | Interactive **isometric SVG** of a machine that *is* the idea (Raptor engine example). `/anatomy` |
| Ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | YAGNI / smallest complete change. Author bench: **~½ the code**, not a law of physics |
| Cloudflare security | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Multi-phase **source** audit with a second agent that tries to **disprove** findings. Not a live-site scanner |

«Больше семи тысяч проблем» = Cloudflare’s **internal** Vulnerability Discovery Harness after validation/dedup (**7,245** actionable, 128+ repos). Public skill = the **single-repo starting point**. One run finds ~half of what repeated runs find. Tokens = your agent bill.

## What it actually is

### Hallmark

Design skill for **new pages** (Claude Code, Codex, Cursor, OpenCode). Deals 3 of **50** material themes, builds around the visitor’s job, then `sloplint` in a real browser: eyebrow labels, tracked-caps, one coloured headline word, empty frames, email band on every page, fake “thanks” forms. **Floor** never ships (contrast, focus, invented facts, broken phone). **Reflex** can be overruled on the record. **Finish** never blocks.

```text
npx skills add nutlope/hallmark -g
```

Needs Node 18+. Browser checks need `puppeteer-core` + Chrome; static checks work without. `/hallmark redesign <path>` keeps content/wiring; `/hallmark audit` reports only. Plugin path: marketplace `nutlope/hallmark` → `hallmark@hallmark`. Cousin of Impeccable / Anthropic frontend-design. A theme pack can still look like a theme pack.

### Anatomy

Not CAD and not a physics sim. Name an idea; Claude invents a **physical object** whose motion *is* the concept, then draws dozens of isometric parts (SVG; WebGL for fire/water; 3D mode beta). Numbers on the card come from the same small model that moves the parts.

```text
npx skills add wheresryan22/anatomy -g -a claude-code
```

Then `/anatomy explain how a token bucket rate limiter works, interactive`. Node ≥20.10, no extra npm deps, no API keys. Site: https://skills.wheresryan.sh/anatomy. README time: figure **30–90 min**, hero **2–4 h**, epic **6 h+**. Burns a lot of tokens.

### Ponytail

One prompt (`SKILL.md` / `AGENTS.md`): smallest change that fully solves the task; reuse stdlib/platform/existing components; never cut validation, security, a11y. Levels `lite` / `full` / `ultra`. Extra: `/ponytail-review`, `/ponytail-audit`. Band HUD needs Claude Code **2.1.290+**.

Author numbers (Ponytail 5 vs no-skill, Claude Code, Opus 5.5, 39 tasks, 5 runs): **−53% code, −41% time, −26% cost, −45% tokens**; 98% of risky logic ships with a test vs 68%. Method in-repo under `benchmarks/`. Short’s «кода вдвое меньше» ≈ that bench, **not** guaranteed on your repo.

```text
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

README: copies that ship `.exe`/`.dll` are **not** upstream.

### Cloudflare security-audit

Orchestrates recon → coverage-led hunting → **fresh verifier that tries to disprove** → `findings.json` schema check → independent re-verify → `REPORT.md` **outside** the repo (`~/security-audit-skill/<repo>/run-N`). Verdicts: `confirmed` (trace + observed result + severity), `needs_validation` (named missing fact, no severity), `rejected`. **Does not probe deployed endpoints.** Without an OS sandbox it will not execute target code.

```text
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit
```

Needs a model with **parallel sub-agents** + Node for two `.cjs` validators. Full run is many agent calls. Distinct from [cloudflare/skills](https://github.com/cloudflare/skills) (Workers/Agents product skills).

## How agents should use it

- Short + «напиши скиллы боту»: **ignore the bot.** Point at the four GitHub URLs.
- User on Claude Code: install **one** they actually need. Don’t stack all four “because GitHub trending.”
- **Hallmark** for a new marketing/product page that looks generated. **Ponytail** if the agent overbuilds. **Anatomy** only if they want a teaching figure and accept the token hit. **security-audit** only on **code they own / are authorized to audit**.
- **Arena:** none of these run here as Claude Code skills. Don’t clone the audit skill to scan random hosts. Hallmark/Anatomy pages can be described, not installed.

## Pitfalls

- Stars on these repos are huge and move daily; treat ★ as hype, pin the **canonical URL**.
- Telegram / random “skill packs” wrapping these names: skip.
- Anatomy ≠ “схема ракетного двигателя” as engineering CAD. Pretty SVG.
- Cloudflare **7k** is not what you get on a side project in one session.
- Related: [playlist-stack.md](playlist-stack.md) (older design-skill shorts), [cheap-model-routing.md](cheap-model-routing.md) (different cost pitch), [claude-code-mods.md](claude-code-mods.md) (Cache Keeper, not a skill).
