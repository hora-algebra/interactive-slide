# Layout and navigation

## Fit and legibility

The template uses a stage unit (`--u0`) based on the largest 16:9 stage that fits the viewport. It scales content with a per-slide factor (`--fit`) on desktop, while phone layouts retain text-size floors and can scroll vertically. Size related slide elements with the same scale. If the content is still cramped, simplify the layout or split the slide. Keep widget sizes stable when their state changes.

Use semantic markup and set the document language. Preserve a readable font stack for the deck's language. Inspect headings, figures, equations, and captions at the screen sizes the audience will use, including short viewport heights if the talk is projected.

## Navigation and links

Keep the current position visible and provide visible controls for page turns. The template places the section, slide dots, and page count beside labeled previous/next buttons. The dots can scroll on narrow screens. Arrow keys, Page Up/Down, Home/End, Space, and horizontal swipe provide additional navigation. Numeric and named hash links open the intended slide. Keep clicks, keys, and swipes in slide controls from turning the page unintentionally.

Size a media link to its visible image or caption. Grid or flex stretching and `object-fit: contain` letterboxing can make a much larger rectangle clickable. Use a wrapper that hugs the artwork, or link its caption when the artwork sits in a fixed rectangle. Check the visible target, its surrounding space, and the keyboard focus outline.

## Files, QR, and alternate views

For a truly self-contained file, inline styles, scripts, fonts or system-font fallbacks, rendered formulas, and permitted media. A site with adjacent local assets can also work offline if the directory is delivered together. When an embed requires connectivity, verify the fallback and describe that dependency.

If a QR code is useful, generate it from the final audience URL with [the helper](../scripts/qr-svg.py), keep it high contrast with its quiet zone, and decode or scan the rendered image before sharing. Check light and dark palettes, reduced motion, and print when the delivery calls for them.
