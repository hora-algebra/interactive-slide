# Interactions

Use interaction when it helps the audience discover something a static figure cannot show as well. Let them vary an input, compare two representations, or perform a step. Show the consequence that matters to the argument. For a game or an invariant, show the state and the quantity being tracked.

- **Complete static view.** A person watching without touching the deck should already see a correct, useful initial figure. Use an explicit reveal only when the teaching sequence calls for it.
- **Stable layout.** Reserve room for the largest readout and keep buttons in the same place. For a parameter or simulation, offer a reset and useful presets when the state is otherwise difficult to reproduce.
- **Input and navigation.** Prefer native controls with accessible names, visible focus, and usable touch targets. Provide a keyboard and touch path for an interaction that otherwise depends on dragging. Put the `data-widget` attribute on the root when using the template so input inside the widget does not turn the slide.
- **Timing.** Pause timers, videos, or animations when the slide is hidden. With the template, use the `deck:change` event. Honor reduced-motion preferences and provide a static state.
- **Media and SVG.** Keep playable video on the slide when inline playback is feasible. If a provider requires a network connection, distinguish that from what works offline and provide a usable fallback. Give SVGs a `viewBox` and check figure labels against lines and fills after coordinate changes.

## Inline video

For a local video, use a native video element with `controls`, `playsinline`, and an optional poster. Size it to the visible player and include captions when available. Keep the player inside the slide so keyboard or touch use of its controls is guarded from page turns. Provide a separate media link if playback needs a fallback. When using a custom launch button, size it to the preview artwork and keep controls available if the browser blocks playback. The template pauses local media when it leaves a slide; use the embed provider's supported player controls for remote embeds that need the same behavior.
