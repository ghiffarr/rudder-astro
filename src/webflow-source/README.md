# Preserved Webflow source

The HTML documents in `original-pages/` are the preserved working snapshot from
[`ghiffarr/Rudder-v0`](https://github.com/ghiffarr/Rudder-v0). They remain
unchanged so the exported site can always be audited against its source.

Astro renders organized copies from `src/content/pages/`; it does not render
these monolithic source documents directly. Run `npm run organize:webflow`
only when `src/content/pages/` does not exist, or add `-- --force` when you
intentionally want to replace every editable fragment from this snapshot.
