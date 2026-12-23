# anthropics/rattle — Rust-like language with proofs to x86 bytes

- **Tags:** anthropic, formal-verification, rust, lean, antt
- **Verified as of:** 2026-12-23
- **Sources:**
  - Video: https://www.youtube.com/watch?v=I0FPV9GP2lE — Honey Montana, 2026-12-20, 13:37. Title hype. Description = Python course / vibe-coding guide (**not** the language)
  - https://github.com/anthropics/rattle (Apache-2.0, ~32k★ API snapshot). Posted ~2026-12-17
  - README warning: **research preview, not maintained, not accepting contributions, not security-audited**

## Кратко

Ролик: Anthropic выложил язык (**Rattle**, не «Retle»), плюс прувер (**AnTT**, не «End»), модель x86, Linux и Doom на модели, Mathlib ~230k теорем. **Репозиторий настоящий.** «Изменит всё» — нет. В прод не ставить.

Идея: LLM пишет много кода → тесты не хватает → контракты `requires`/`ensures` и **машинная** проверка доказательства (не вторая нейронка). Синтаксис как Rust. Доказательства до **байтов x86**, но только внутри **модели** CPU/Linux; фронтенд source→MIR **trusted**. Дыры есть.

## What it actually is

| Piece | Job |
| --- | --- |
| **Rattle** | Dependently typed, Rust-like systems language. MIR has formal semantics; verified backends lower to **x86-64 Linux** (no glibc) |
| **AnTT** (“ant”) | Cartesian cubical type theory; contracts and proofs. Designed for **agent-authored** proofs |
| **x86-model** | Formal CPU + Linux process (Lean + AnTT). Executable enough for GCC, Python, nginx, Doom (~11 s/frame in the video’s telling) |

Demos (Anthropic’s numbers, preliminary): verified zlib ~**1.5×** libdeflate on whole-file decompress (not full zlib); three impls vs a ~500-line spec, including AVX-512; ray tracer from reals down to SIMD/threads; Mathlib translation **>230k** theorems (not 1:1 meaning — see `TRUST.md`); GRH Lean proof translated, **not peer-reviewed**.

Trusted base: AnTT kernel unverified; `rattle` binary links AnTT+musl; C FFI contracts are **axioms**; `--unproved` = no safety; hostile Bazel/AnTT caches; no timing/side-channel proofs; OOM abort still allowed.

Build is heavy (reports: many cores, tens of GiB, hours). Two Agent Skills in `skills/`.

## How agents should use it

- User sends this video: point at **anthropics/rattle**. Correct ASR: Rattle / AnTT / Lean / Rocq (ex-Coq). Course links in the description are Honey Montana, not Anthropic.
- Want proofs with Claude: skills in-repo. Do **not** promise “Claude can’t lie anymore.” Spec ≠ intent (their own parser anecdote).
- **Arena:** do not clone-and-build. x86-64 Linux, Bazel, huge RAM.

## Pitfalls

- Not a replacement for Python/Rust in 2026. Preview, unmaintained.
- Formal verification ≠ seL4-level “this binary is the silicon.” Proofs stop at the **model**.
- Related: Lean/Mathlib, seL4, [github-growing-skills.md](../claude-code/github-growing-skills.md) (different: audit *existing* code, not a new language).
