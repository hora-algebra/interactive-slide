# Start here

[日本語](#日本語)

Try a deck before installing the plugin. [Category Theory Night](https://hora-algebra.github.io/interactive-slide/examples/category-theory-night-2026/) contains a playable 15-puzzle.

## Claude Code

    claude plugin marketplace add hora-algebra/interactive-slide
    claude plugin install interactive-slide@interactive-slide

In a new session, use either skill.

    /interactive-slide:talk-prep Help me outline a 15-minute talk using these notes.
    /interactive-slide:interactive-slide Convert main.tex into an interactive HTML deck.

Update with `claude plugin update interactive-slide@interactive-slide`.

## Codex

    codex plugin marketplace add hora-algebra/interactive-slide --ref main
    codex plugin add interactive-slide@interactive-slide

In a new task, select `$talk-prep` to plan a talk or `$interactive-slide` to build or revise an HTML deck.

## Other agents

Install the needed folder under [skills](plugins/interactive-slide/skills) using your agent's skill loader, or point the agent at its `SKILL.md`.

## Optional tooling

Run the build and verification helpers from the project directory where their dependencies are installed. Use a currently supported Node.js LTS release.

    npm install mathjax-full@3   # TeX conversion helper, uses the MathJax 3 API
    npm install --save-dev playwright
    npx playwright install chromium

For the optional QR helper, install `segno` in your Python environment. See the skill's [verification guide](plugins/interactive-slide/skills/interactive-slide/references/qa.md) for the browser checks.

## 日本語

[圏論NIGHTのスライド](https://hora-algebra.github.io/interactive-slide/examples/category-theory-night-2026/)では、ブラウザで15パズルを操作できます。自分の発表で使う場合は、[Codex](#codex) または [Claude Code](#claude-code) の手順で導入してから、次のように依頼します。

> talk-prep を使って、このメモをもとに、15分の発表で聴衆に伝えることと構成を整理してください。

> interactive-slide を使って、main.tex を操作できるHTMLスライドにしてください。
