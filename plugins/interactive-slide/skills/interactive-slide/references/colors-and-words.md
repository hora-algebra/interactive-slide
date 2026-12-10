# Colors and words

## Map color to meaning

A talk organized around a contrast can assign one accent to each side and keep that mapping across text, formulas, figures, and widgets. Keep the template's other colors quiet so the accents keep their meaning. Give unrelated concepts distinct labels, shapes, or positions. Preserve an existing deck's color choices when they already serve its structure.

- Name custom tokens for the concepts they encode. Keep the same assignment in light and dark modes.
- Map source formula colors to those tokens at build time using [the TeX helper](../scripts/tex2svg.mjs); for example, map a TeX color name such as `Operation` to `var(--operation)`.
- Use labels or another visible cue alongside color, especially when the distinction matters. [The pair checker](../scripts/cvd-check.py) compares two accents in simulated color vision and checks their contrast against the two papers. Inspect actual text and controls for readable contrast at their rendered sizes.

## Keep the source traceable

- When converting a talk, carry over its wording, mathematical claims, and supporting evidence. Reduce repetition and relocate genuinely spoken-only material within the requested scope. Preserve hypotheses, qualifications, attribution, and credits that the slide needs.
- Use precise slide titles that describe each slide's role in its section. Keep a title when it already does that job. Use parallel titles and a shared layout for parallel examples, and reuse the same figure, labels, and colors when the same object returns. Verify the underlying correspondence before making distinct objects look equivalent.
- Link attributions to the authoritative source and preserve media credits. Record editorial decisions in the working source or review notes so the presentation stays focused on what the audience needs.
