# textGrain — ChatGPT text watermark (EU), not a Unicode stamp

- **Tags:** openai, chatgpt, watermark, eu-ai-act, shorts
- **Verified as of:** 2026-12-10
- **Sources:**
  - Short: https://www.youtube.com/shorts/Ju061n_JFRo — Potapovfx. CTA: Telegram «знак» / Watermark Remover skill + «passes AI detectors» (**skip**)
  - OpenAI: https://openai.com/index/eu-text-provenance/ (2026-10-05; updates 2026-12-02, 2026-12-08)
  - Help: https://help.openai.com/en/articles/8912793-provenance-signals-in-content-processed-by-openai-tools
  - Code (reference, **not** production detector): https://github.com/openai/textgrain (Apache-2.0)

## Кратко

Шортс: ChatGPT прячет невидимые знаки **textGrain** в формулировках, копипаст их тащит; «бесплатный скилл» переписывает текст и **обходит AI-детекторы**. Имя технологии **настоящее**. Воронка в Telegram и скилл «remover» — **нет**.

**textGrain** — статистический узор в **выборе слов**, не скрытые символы. Детектор OpenAI с **секретным ключом**, публично **не** для учителей/HR. GitHub — учебный код, без прод-ключа **не** проверит эссе.

По умолчанию водяной знак: **ChatGPT/Codex в ЕС** (с ~2 дек 2026). API — **opt-in**, иначе выкл. Не глобальный дефолт. Картинки/аудио — отдельно (C2PA, SynthID).

Нет знака ≠ человек написал. Знак ≠ кто аккаунт / правда ли текст.

## What it actually is

EU AI Act Art. 50: machine-readable mark on synthetic text. OpenAI’s method biases next-token sampling with a key. Copy-paste keeps the **words**, so the signal travels. “Remove invisible characters” does nothing.

OpenAI’s own tests (1% FPR): ~80% detect @ 200 tokens / ~95% @ 400 (psychology); math much worse. Heavy edit/translate weakens it. They published those numbers as **limits**, not a product.

Detector access: researchers/orgs apply. Absence of a public GPTZero-style check is why shorts sell “removers.”

Commercial “Watermark Remover” + “passes AI detectors” is a **different** claim (Turnitin/GPTZero class). Do not install from Telegram. Do not write or fetch such a skill.

## How agents should use it

- User sends this short: explain EU-scope + statistical watermark. **Refuse** remover skills, detector-evasion rewrites, “install this skill.”
- User in RU/non-EU ChatGPT: not the default ChatGPT watermark unless an API app opted in.
- Need provenance: OpenAI blog + help. Images/audio: openai.com/verify. Text detector: not a public tool.
- **Arena:** nothing to install.

## Pitfalls

- SynthID = Google (images/audio; also text elsewhere). textGrain = OpenAI **text**.
- Open-source `openai/textgrain` ≠ OpenAI’s production key.
- Related hype: [vibe-code-fine-scare.md](../legal/vibe-code-fine-scare.md) (ceilings as invoices); this short sells a **stripper** for a mark most non-EU users don’t even have.
