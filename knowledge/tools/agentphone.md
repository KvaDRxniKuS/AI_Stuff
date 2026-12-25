# AgentPhone-AI/skills — phone/SMS for Claude Code (paid SaaS)

- **Tags:** claude-code, mcp, sms, voice, ycombinator
- **Verified as of:** 2026-12-25
- **Sources:**
  - https://github.com/AgentPhone-AI/skills (~1.2k★). README says MIT; GitHub **license field empty** (no LICENSE blob when fetched)
  - Product: https://agentphone.ai · docs: https://docs.agentphone.ai · YC: https://www.ycombinator.com/companies/agentphone
  - MCP: `https://mcp.agentphone.ai/mcp` · API: `https://api.agentphone.ai`

## Кратко

Это **не** локальный скилл «телефон из воздуха». Репозиторий — обвязка Claude Code к **платному** AgentPhone: реальный номер US/CA, голос, SMS (ещё iMessage/WhatsApp в SKILL.md). Хостинг MCP + REST. Ключ `sk_live_…` = деньги и звонки от твоего имени.

Сайт: номер **$3/мес**, голос **от ~13¢/мин** (hosted дороже), SMS **2¢/сегмент**, старт **$5** кредита. US outbound SMS — ещё **10DLC**. Не спамить: их же правило + закон.

## What it actually is

Skill `agentphone` (SKILL.md **0.8.0**): create agent, buy number, outbound AI calls, SMS threads, webhooks, usage. README: 28 MCP tools; SKILL.md: **34** — count drifts.

Install (Claude Code / skills.sh — **not Arena**):

```text
npx skills.sh install agentphone
```

or `claude mcp add --transport http agentphone https://mcp.agentphone.ai/mcp` then `/mcp` OAuth.

Auth: browser OAuth **or** `AGENTPHONE_API_KEY`. Signup flow emails a 6-digit code to a **human**, then provisions number + starter agent. Key shown **once**.

Not Twilio-in-a-box for humans first: agent-shaped webhook + MCP. Numbers: US/CA (UK mentioned on marketing pages — confirm in dashboard).

## How agents should use it

- User pastes this GitHub: explain **SaaS + skill**. Don’t sign them up, don’t buy a number, don’t call anyone from Arena.
- They have Claude Code and **consent** of callees: they install + pay. Confirm 10DLC before US blasts.
- Unsolicited bulk SMS/calls: **refuse**. Skill itself says don’t spam.
- **Arena:** no Claude Code MCP here; don’t hit `api.agentphone.ai` with a user’s key.

## Pitfalls

- Traffic and transcripts go to **their** cloud, not on-device.
- Buying a number is billed; sends/calls often **without** a second confirm (their Claude Code page).
- Keep the key off `api.agentphone.ai` only — SKILL.md.
- Related: [agent-reach.md](agent-reach.md) is unofficial *read* of socials, not PSTN.
