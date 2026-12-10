# interactive-slide

Two [Agent Skills](https://agentskills.io) for Codex and Claude Code. Use one for the stage of work you are in.

- [`talk-prep`](plugins/interactive-slide/skills/talk-prep/SKILL.md) helps a speaker decide the purpose, audience, takeaway, and timed outline of a talk.
- [`interactive-slide`](plugins/interactive-slide/skills/interactive-slide/SKILL.md) turns source material into an interactive HTML deck or revises an existing web deck. The bundled template supports touch, keyboard navigation, and offline sharing.

[Install and try the skills](START-HERE.md) · [日本語](#日本語)

## Live examples

| Deck | What to try |
|---|---|
| [圏論は(どう)役に立つのか](https://hora-algebra.github.io/interactive-slide/examples/category-theory-night-2026/) | Slide the 15-puzzle, place tiles on the infection board, or turn a cube. |
| [文字列から現代数学へ](https://hora-algebra.github.io/interactive-slide/examples/math-cafe-2026/) | Change n, rotate words, and see three views change together. |

Both examples were converted from the speaker's Beamer slides and notes. [Sources and media credits](examples/README.md)

## Install

**Claude Code**

    claude plugin marketplace add hora-algebra/interactive-slide
    claude plugin install interactive-slide@interactive-slide

**Codex**

    codex plugin marketplace add hora-algebra/interactive-slide --ref main
    codex plugin add interactive-slide@interactive-slide

The [quickstart](START-HERE.md) includes example requests, setup for other agents, and optional tooling for formulas, QR codes, and browser checks.

## License

The skills, scripts, template, and original example material are [MIT licensed](LICENSE). [Third-party media](examples/README.md) retain their own licenses.

## 日本語

発表の設計には `talk-prep` を、資料を操作できるHTMLにしたり、既存のHTMLスライドを直したりするには `interactive-slide` を使います。1つのプラグインに両方が入っています。[導入と依頼例](START-HERE.md#日本語)
