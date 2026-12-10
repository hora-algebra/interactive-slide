# Verification

Match the check to the change. Inspect the affected slide at its intended sizes for a local edit. Check the whole deck after changing shared layout, navigation, or media behavior.

## Automated checks for the template

Start a local server in one terminal.

    python3 -m http.server 8000 --bind 127.0.0.1 --directory site

In a second terminal, run the plugin's helper from the project directory where Playwright is installed. Replace the script path with the path to this skill's script. Install Playwright and Chromium when needed.

    npm install --save-dev playwright
    npx playwright install chromium
    DECK_URL=http://127.0.0.1:8000/ node /path/to/qa-deck.cjs --shots qa/shots --report qa/report.json

The helper checks mobile, desktop, projector, ultrawide, and dark desktop sizes. It reports errors, external requests, overflow, content coverage, SVG label collisions, and navigation stability. It tests keyboard and hash navigation and the template's previous/next buttons. A sparse slide can be appropriate; use the content coverage figures to guide a visual check.

The helper expects the template's slide selectors and numeric hashes. For a different deck engine, use its tests or verify the same behaviors directly. The helper blocks off-origin requests to test offline delivery. For a deck with intentional online embeds, test the actual online behavior and the fallback separately.

## Check by eye and by interaction

- **Readability.** Inspect headings, formulas, figures, and captions at the intended screen sizes. Check dark mode and print when relevant.
- **Controls.** Operate each changed widget with the relevant input methods, including keyboard and touch. Check the default state, reset, stable readouts, and what stops when you leave the slide.
- **Hit areas.** Click the visible image, caption, or button and then the surrounding empty space. Only the visible target should activate a link or page turn. Check the focus outline and keyboard activation. Repeat at desktop and phone widths across the affected slides after a shared layout change.
- **Links and media.** Open the intended destination and test embedded playback. When a QR code is present, read the rendered code and compare its destination with the audience URL.
- **Content.** Compare any changed claims with the source. Keep necessary assumptions, citations, and third-party credits.

Hand over the artifact or preview, with the checks performed and any material gaps such as an untested projector or media fallback.
