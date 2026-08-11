# Rudder Astro design QA

## Visual truth and comparison evidence

- Source: `https://www.rudder-industries.com/`
- Desktop viewport: 1440 × 1000 CSS px
- Mobile viewport: 390 × 844 CSS px
- Desktop comparison sheet: `/Users/ghiffarr/.codex/visualizations/2026/08/11/019ff161-6e18-7f90-8d1b-41ac45e55798/rudder-qa/desktop-comparison-sheet-final.png`
- Mobile comparison sheet: `/Users/ghiffarr/.codex/visualizations/2026/08/11/019ff161-6e18-7f90-8d1b-41ac45e55798/rudder-qa/mobile-comparison-sheet.png`
- Focused final footer comparison: `/Users/ghiffarr/.codex/visualizations/2026/08/11/019ff161-6e18-7f90-8d1b-41ac45e55798/rudder-qa/desktop-footer-comparison-final.png`

Each comparison places the production source on the left and the local Astro
implementation on the right at the same viewport and scroll state. The paired
states cover the hero, history, customization, capabilities, proof/use cases,
and footer.

## Checks

| Area | Result | Evidence |
| --- | --- | --- |
| Typography | Passed | Local PP Neue Montreal and JetBrains Mono files render with matching weights, sizes, line heights, and wrapping. |
| Layout and spacing | Passed | Desktop page height is 9432 px on both source and local; mobile is 10238 px on both. |
| Responsive behavior | Passed | Source and local heights match at 1024 px (8966 px) and 768 px (9901 px); horizontal overflow is 0 px at all four tested widths. |
| Colors and effects | Passed | Backgrounds, overlays, borders, opacity, and CTA states match in paired captures. |
| Images and media | Passed | Visible image, font, and Rive references are local; the asset audit reports no missing local references. |
| Copy and links | Passed | Production copy and link targets are preserved, including the contact email and LinkedIn URL. |
| Interaction | Passed | The primary CTA transitions from blue/dark text to dark blue/white on hover; scroll-driven states, homepage links, and route rendering were checked. |
| Browser health | Passed | The homepage rendered without browser console errors during the visual pass. |

## Comparison history

1. The first local pass exposed the alternate Rive-led section state present in
   the supplied export. The editable Astro homepage now uses the production
   visibility state while the preserved export remains unchanged.
2. The last desktop comparison showed legacy footer overlay layers that the
   live site currently hides. Only the generated homepage state was aligned;
   the source image files and preserved HTML remain intact.
3. The final desktop and mobile side-by-side comparisons show no material visual
   differences.

## Verification commands

- `npm run audit:assets` — passed
- `npm run build` — passed; four static pages generated
- `npx astro dev status` — background server running at `http://localhost:4321/`

final result: passed
