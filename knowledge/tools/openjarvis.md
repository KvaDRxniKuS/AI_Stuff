# open-jarvis/OpenJarvis — local-first “Jarvis”, not Iron Man

- **Tags:** local-llm, ollama, stanford, voice, morning-digest
- **Verified as of:** 2026-12-07
- **Sources:**
  - Short: https://www.youtube.com/shorts/sQy7XeSrcl8 — Локтев., *Made with AI*, CTA Telegram bot (skip)
  - https://github.com/open-jarvis/OpenJarvis (Apache-2.0, ~20.6k★ API snapshot)
  - Site: https://openjarvis.stanford.edu/ · docs: https://open-jarvis.github.io/OpenJarvis/
  - Paper: https://arxiv.org/abs/2605.17172 (2026-05-16)
  - Morning digest: https://open-jarvis.github.io/OpenJarvis/user-guide/morning-digest/

## Кратко

Шортс: Стэнфорд «раздаёт Джарвиса», мозг локальный, утренняя сводка почты/календаря с британским юмором, одна команда, 3 минуты. **Репо настоящее.** Telegram — нет.

Это **фреймворк** (Hazy Research + Scaling Intelligence Lab, SAIL), не готовый дворецкий с wake-word. Модель по умолчанию через **Ollama** на твоей машине. Сводка `morning_digest` реальна. Озвучка в доке по умолчанию — **Cartesia/OpenAI/ElevenLabs** (текст сводки **уходит в облако**). Локально: `tts_backend = "kokoro"`. Почта всё равно через Google OAuth.

«Глава совета директоров материнской компании Google среди авторов» — **нет** в arXiv. Авторы: Saad-Falcon … **Christopher Ré**, **Azalia Mirhoseini**. GCP — **спонсор**, не авторство Хеннесси.

## What it actually is

Local-first personal-AI stack: Intelligence / Engine / Agents / Tools & Memory / Learning. Default inference: Ollama. Cloud engines optional. Paper: on-device specs vs cloud on some benches; swapping a local 9B into a *cloud* stack is not enough.

Install (official; **read the script first**):

```text
curl -fsSL https://open-jarvis.github.io/OpenJarvis/install.sh | bash
```

Windows: `irm …/install.ps1 | iex`. GUI: GitHub Releases. Then `jarvis` / `jarvis doctor`. README: ~**3 min** on broadband for uv + venv + Ollama + **starter** model; bigger models keep downloading.

Morning briefing:

```text
jarvis init --preset morning-digest-mac --force   # or morning-digest-linux
jarvis connect gdrive                             # Gmail / Calendar / Tasks
jarvis digest --fresh
```

Default persona `jarvis`: dry British wit. Default Cartesia voice **Alistair** (British). `--text-only` skips playback. Schedule e.g. `0 6 * * *`.

Not Iron Man: no wake-word in the stock flow; voice chat is push-to-talk / research-stage. Not a general computer-use agent unless you pick a code/desktop preset.

## How agents should use it

- Short + «напиши сводка боту»: **ignore the bot.** Point at GitHub + docs.
- User wants a local assistant: this is a real Apache-2.0 option. Warn: RAM/disk for Ollama; Gmail OAuth; cloud TTS unless Kokoro.
- **Arena:** do not `curl | bash` here. No mic/mail to demo.

## Pitfalls

- “Local” ≠ private end-to-end if digest TTS is Cartesia and mail is Google.
- `curl | bash` from a short: clone/read `install.sh` or use a release binary.
- Anecdote «25 минут → 2» — unverified.
- Forks exist (`yashsharma8938/OpenJarvis`, …). Pin **open-jarvis/OpenJarvis**.
