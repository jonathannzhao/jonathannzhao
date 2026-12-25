<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <img src="banner-light.svg" alt="Jonathan Zhao">
</picture>

I make a hundred cheap models work like one team

I am building an operating system for them. One ledger holds every task, every message and every deliverable, and a second system decides what each worker is allowed to load, because the context you hand a model matters more than which model you hand it to.

Most of that is private. What is public here is tools I actually use.

### [Weasel for Rust（Rust 小狼毫）](https://github.com/jonathannzhao/weasel-for-rust)

An open-source Chinese input method (IME) for Windows 7 SP1 / 10 / 11 (x64) — a Rust rewrite of Rime's Weasel and librime.

* **69× faster native engine** (6.4 µs vs 440 µs per key; 131× with a 1.25M-entry user dictionary), bit-for-bit parity across 1.56M random keystrokes.
* **Local contextual neural word choice**: 20M-parameter INT8 language model running on CPU with 5-tier SIMD (AVX-VNNI / AVX-512 VNNI / AVX2 / SSE4.1), adaptive typo correction, seamless Chinese-English mixed typing, and fast offline learning from Word / PDF / Markdown / LaTeX / TXT — zero telemetry, every key under 10 ms.

**[Homepage](https://jonathannzhao.github.io/weasel-for-rust/)** · **[Repository](https://github.com/jonathannzhao/weasel-for-rust)** · **[Download](https://github.com/jonathannzhao/weasel-for-rust/releases/latest)**

[![Weasel for Rust demo](https://raw.githubusercontent.com/jonathannzhao/weasel-for-rust/main/docs/images/demo.gif)](https://jonathannzhao.github.io/weasel-for-rust/)

---

[jonathanzhao.site](https://jonathanzhao.site)
