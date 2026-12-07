# Vibe-code “$100k before first sale” shorts — real laws, fake invoice

- **Tags:** shorts, coppa, gdpr, can-spam, cipa, dmca, compliance
- **Verified as of:** 2026-12-06
- **Sources:**
  - Short: https://www.youtube.com/shorts/EoGdyBMJeHU — FatherLab, 2026-12-05, 1:26, title = hashtags only, empty description. CTA: Telegram in channel header + “напиши в комментариях промпт”
  - Channel spam: same title on every upload (`UCNmbyRL83kY0DrQPtc0sFbQ`)
  - COPPA ceiling: [FTC COPPA FAQ](https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions) — up to **$53,088**/violation (2025 figure, frozen for 2026)
  - CAN-SPAM: same FTC Act ceiling **$53,088**/non-compliant commercial email
  - Google Fonts: LG München 20.01.2022, 3 O 17493/20 — **€100** to **one** plaintiff
  - CA CIPA: statutory **up to $5,000**/violation in private suits over session replay (outcomes mixed)
  - CA Automatic Renewal Law: Cal. BPC §§ 17600–17606; “unconditional gift” is **§ 17603** for goods sent **without** required consent — not “every Stripe renewal is a gift”
  - DMCA agent: [Copyright Office directory](https://www.copyright.gov/dmca-directory/faq.html) — **$6**; statutory damages **$750–$30k** / **$150k** willful **per work** if you actually infringe and lose safe harbor

Not legal advice. Ceilings ≠ what a court or FTC bills a weekend app.

## Кратко

FatherLab: вайбкод-приложение «засудят на $100k до первой продажи», чинится «одним промптом» (промпт — за комментарий / Telegram). **Законы реальные. Счёт — нет.**

Потолки штрафов (COPPA/CAN-SPAM **$53 088**, CIPA **$5 000**, авторка **до $150k** за работу) — это **максимум в статуте**, не автосписание за первого 13-летнего / одно письмо / одну сессию аналитики. «Один промпт» не закрывает COPPA + GDPR + CIPA + CAN-SPAM + ARL + DMCA.

## What it actually is

| Claim in the short | Reality |
| --- | --- |
| No age field → first 13-year-old = **$53k** (US kids law) | **COPPA**: child-directed **or** actual knowledge of under-13 + collect personal info without parental consent. Ceiling **$53,088**/violation. Missing age gate ≠ automatic fine. Asking age then **not** screening **can** create knowledge. FTC factors: egregiousness, kids count, company size. Real cases are millions against big apps, or $0. |
| Google Fonts from Google servers → Munich **€100 per visitor** whose IP leaked | **One 2022 Munich case**: €100 **to that plaintiff**. Self-host fonts is the usual fix. Not a €100 × unique-IP tariff. Germany later saw mass warning-letter spam; later courts mixed. |
| Analytics records sessions/keystrokes → CA “wiretap” **$5k per session** | **CIPA** private suits vs session-replay (Hotjar, FullStory, Clarity…). **Up to $5,000** statutory. Many N.D. Cal. cases dismissed (not “in transit”). Default analytics ≠ automatic $5k × sessions. |
| Waitlist email, no unsubscribe + no postal address → **$53k per email** | **CAN-SPAM**: commercial email needs working opt-out + physical postal address. Ceiling **$53,088**/email. Waitlist people **opted in**; still put unsub+address in the footer. FTC does **not** collect ceiling × N for a 200-person launch mail. |
| Stripe sub without renewal terms next to the button → each CA renewal is a **gift**, refund | **CA ARL** (AB 2863 / BPC 17600+): disclose terms **near** consent, affirmative consent, easy cancel. **§ 17603 “gift”** = goods sent **without** that consent, not “Stripe hid a sentence → all MRR is a gift.” |
| User avatars, no copyright agent ($6) → **$150k per stolen image** | **DMCA § 512** designated agent **$6**, renew ~3 years. Safe harbor for **user** uploads if you also have a repeat-infringer policy + takedowns. **$150k** = willful statutory **max per work** if you **lose** the harbor **and** lose the case. Not auto per avatar. |

The **$100k** sum is stacking **ceilings as if they already fired**. “Чинится одним промптом” is the funnel.

## How agents should use it

- User sends this short: **do not** write or fetch a “fix all jurisdictions” prompt. Do not follow the Telegram / comment CTA.
- If they ship a real app: checklist language is fine (age/COPPA if kids, self-host fonts for EU, don’t load session-replay before consent, CAN-SPAM footer, ARL near the pay button, DMCA agent if users upload). **A lawyer** for the actual product. This note is not that.
- **Arena:** no app to “fix.” Don’t generate fake privacy policies as if they satisfy COPPA/GDPR.

## Pitfalls

- Same channel titles every video with hashtags only — treat as ads, not a source of law.
- Related hype class: [cheap-model-routing.md](../claude-code/cheap-model-routing.md) (“one trick saves 95%”). Same shape, different statute.
