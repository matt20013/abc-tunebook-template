# 0002. Render tunes in the browser with abcjs from a CDN

- **Status:** Accepted, recorded retrospectively
- **Decided:** February 2026
- **Reasoning:** Inferred

## Context

The site should show and play tunes, not only offer downloads.

## Decision

`public/index.html` fetches `repertoire.abc` and uses abcjs 6.2.2, loaded from public CDNs, to draw the notation and play it. The compiled PDF and MP3s are offered as downloads.

## Consequences

- The page needs no build step and always matches the ABC file.
- Notation in the browser looks different from the PDF, which abcm2ps produces with its own font and layout.
- The page depends on two CDNs, cdnjs and jsDelivr.
- **Only the first tune in the file is shown.** The other tunes are available in the PDF and the MP3 list. The editor already has a tune selector that could be reused.
