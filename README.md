# Rudder Astro

Astro reconstruction of [rudder-industries.com](https://www.rudder-industries.com/),
based on the asset-complete
[`ghiffarr/Rudder-v0`](https://github.com/ghiffarr/Rudder-v0) Webflow export.

The source repository remains unchanged. This project separates preserved
source, editable page sections, shared rendering logic, and production assets in
the same style as the Max Space Astro project.

## Project structure

```text
src/
├── components/webflow/
│   └── WebflowPage.astro          # shared fragment renderer and clean links
├── content/pages/
│   ├── home/                      # one numbered file per homepage section
│   ├── style-guide/
│   ├── unauthorized/
│   └── not-found/
├── pages/                         # Astro route entry points
└── webflow-source/
    └── original-pages/            # preserved monolithic import snapshot

public/assets/webflow/
├── fonts/
├── images/
├── media/
├── scripts/
└── styles/
```

The numbered files in `src/content/pages/<page>/` are the primary editable
source. Their prefixes keep the original Webflow document order intact.

The source export includes an alternate Rive-led homepage section. During
organization, the editable homepage receives the production site's current
visibility state: that experimental track is hidden and the customization
section is shown. The preserved GitHub snapshot is never modified.

## Routes

- `/`
- `/style-guide`
- `/401`
- `/404`

## Development

```sh
npm install
npx astro dev --background
```

Manage the background server with:

```sh
npx astro dev status
npx astro dev logs
npx astro dev stop
```

## Verification

```sh
npm run audit:assets
npm run build
```

## Rebuilding section files

To generate the editable section files from the preserved Webflow snapshot:

```sh
npm run organize:webflow
```

Passing `-- --force` replaces every editable section with the preserved source.
Use it only when you intentionally want to discard section-level edits.

The latest source-to-implementation comparison is recorded in `design-qa.md`.
