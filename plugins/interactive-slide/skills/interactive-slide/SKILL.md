---
name: interactive-slide
description: Build or revise interactive HTML slides from talk outlines, Beamer/LaTeX sources, or slide exports. Use for web slide conversion, playable figures, and layout, navigation, or QA fixes in existing HTML decks.
license: MIT
metadata:
  author: Ryuya Hora (hora-algebra)
  version: "0.2.0"
  homepage: https://github.com/hora-algebra/interactive-slide
---

# Interactive slides

Make an HTML deck that the audience can read and operate on the devices they will use. For a new deck, the bundled template provides a self-contained HTML file with responsive layout, keyboard and touch navigation, an offline view, and print styles.

- **Existing deck.** Use its source, build, and visual conventions. Fix the requested slides or shared behavior; migrate the deck only when the task calls for it.
- **New deck or redesign.** Reuse the speaker's outline, source, and design decisions. Start with [the template](assets/deck-template.html) if its format fits, and clarify unresolved choices that materially affect the result, such as whether the deck must work offline or which figure needs to be playable.

## Build and review

1. **Map the source.** Identify the slides, their function in the talk, text, formulas, figures, and citations. Use [the conversion guide](references/workflow-from-beamer.md) for Beamer/PDF conversion or a deck with generated assets.
2. **Preserve meaning.** Keep the speaker's wording for conversion work, including the qualifications and attributions the reader needs. Draft additional wording within the requested editing scope. When the talk has a central contrast, two consistent semantic accents make it easier to follow. See [colors and words](references/colors-and-words.md).
3. **Make worthwhile figures playable.** Choose interactions that let the audience see a relationship for themselves. Start from a complete static view, keep controls and readouts stable, and keep widget input from changing the slide. See [interactions](references/interactions.md).
4. **Fit the context.** Use [layout and navigation](references/layout-and-navigation.md) for the template's sizing, visible navigation, offline assets, and QR behavior. Give links, widgets, and embedded media controls clickable areas that match what readers see.
5. **Verify the rendered result.** Follow [the verification checklist](references/qa.md) for the requested scope, including manual interaction checks on the affected slides. Hand over the preview or requested artifact and describe the checks actually performed.

The [public examples](https://github.com/hora-algebra/interactive-slide/tree/main/examples) show how these defaults worked for two talks. The examples' themes, colors, and delivery format can be adapted to a new audience.
