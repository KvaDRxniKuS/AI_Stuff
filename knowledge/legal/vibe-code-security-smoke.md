# Vibe-coded app “/admin” shorts — OWASP names, not a pentest script

- **Tags:** vibe-coding, owasp, idor, secrets, prompt-injection
- **Verified as of:** 2026-12-10
- **Sources:**
  - Short: https://www.youtube.com/shorts/gc8AX0I7JVw — Артём Максименко, 2026-12-07, ~562k views. Telegram invite in description (**skip**)
  - Class names: OWASP Top 10 / LLM Top 10 — not a new product

## Кратко

Ролик: навайбкодил приложение — что, если в логин ввести `/admin`? Дальше список типичных дыр ИИ-сайтов. **Классы настоящие. Это не инструкция взломать чужой сервис.**

Проверяй **свой** код. Чужие хосты — нет. Claude Code / [security-audit-skill](../claude-code/github-growing-skills.md) — только на репо, к которому есть право.

## What it actually is

The short lists **failure modes**, not a GitHub tool. Mapping (names only):

| Spoken | Class |
| --- | --- |
| `/admin` in the login field | Guessable admin URL / no auth on admin |
| Change the ID in the URL | **IDOR** — object ID trusted from the client |
| API keys in page source | Secrets in frontend / public env |
| Change the price in page code | Client-side prices; server must price |
| Order −1 units | Missing quantity validation |
| Fake payment page | Open redirect / unchecked return URL / no server payment verify |
| Same action 100 times | No **rate limit** |
| Register as admin | Mass assignment / role from client |
| “Ignore your instructions” to the in-app bot | **Prompt injection** |
| Script in username | **XSS** |
| Prompt-injection instead of a photo | Untrusted upload as model input |
| Hunt `.env` / `.git` | Exposed VCS and env on the web root |
| “Write a query to the database” | **SQLi** / query built from user text |

None of this is unique to vibe-coding. Models skip auth, put keys in `NEXT_PUBLIC_*`, trust the browser. A 28s list does not replace a review.

## How agents should use it

- User sends this short: **checklist of names** for **their** repo. Do **not** produce payloads, URL tricks, `.git` dump steps, or SQLi strings. Do **not** test third-party sites from Arena.
- They have Claude Code and own the app: point at [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) or “review *this* codebase for IDOR, secret leakage, payment integrity, rate limits, XSS, SQLi, prompt injection.”
- **Arena:** no scanning other people’s apps.

## Pitfalls

- Telegram “гайды/промпты” — skip.
- Related: [vibe-code-fine-scare.md](vibe-code-fine-scare.md) is **legal ceilings**, not these bugs. [github-growing-skills.md](../claude-code/github-growing-skills.md) is the Cloudflare audit skill (source review, no live probing).
