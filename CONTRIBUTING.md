# Contributing

Thanks for taking the time to contribute. This repository is a living document of patterns drawn from production Rails SaaS work. Disagreement, additions, and corrections are welcome.

## How to contribute

### Issues
Open an issue if:
- A recommendation is wrong or outdated given current Rails / Postgres / AWS versions.
- You have shipped a production Rails SaaS and have a counter-pattern with real-world reasoning behind it.
- A diagram is unclear or a code example will not run.
- You want a section added that is currently missing.

Include:
- Context (team size, product type, scale).
- What you tried and what happened.
- A concrete suggestion if you have one.

### Pull requests
- One topic per PR. Multi-topic PRs get split.
- Update related diagrams if you change a pattern they illustrate.
- Keep the voice consistent with the existing prose — direct, opinionated, written by an operator.
- New patterns need a "why" and a "when not to use this" paragraph.

### Diagrams
All diagrams are Mermaid inside markdown. No exported PNGs.

### Code examples
Code examples should be runnable in spirit — not copy-paste-runnable, but accurate to how the pattern actually works in production. No pseudocode where real code would be clearer.

## Style

- Imperative voice ("Use X" not "You should use X").
- Tables for comparisons, not bullet lists.
- Numbers and tradeoffs over adjectives. "30% slower" beats "noticeably slower."
- No emojis in prose. Badges are fine.

## License

By contributing you agree your work is released under the MIT License (see `LICENSE`).
