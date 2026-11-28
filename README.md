# Institutional Reform Action Atlas v2.0 — INC META PROJECT
Foster + Navi / Planetary Restoration Archive. Country-agnostic institutional cooperation workbench.

## Start
Extract the ZIP. Open `index.html` in a modern browser; the catalog, search, deterministic prompt generation, handoff validation and arithmetic tools are embedded. No remote scripts or live model are necessary. `reference.html` is the complete static reading edition, including all 1,500 canonical prompts, and works without JavaScript. `ALL_1500_PROMPTS.md` and `FOLLOWUP_RECIPES.md` are copyable text alternatives. The six unmodified supplied files are in `sources/`.

### Workflow
1. Onboarding: choose a role and review authorization/safeguards. Checklists are local convenience metadata, never evidence.
2. Challenge catalog: filter or search by issue, institution, ID or metric; expand a record and stage to copy an exact source prompt. Search from the top bar or use `#catalog/GIR-134` deep links.
3. Prompt studio: select record, stage and follow-up recipe. Optional context remains in the session, not storage. Generate full or compact prompt, or a JSON model context pack. Copy into a research environment only after removing sensitive details. AI outputs remain drafts.
4. Fusion lab: select 2–8 records or load a portfolio; generate a proposed orchestration or handoff matrix. Source links are exploratory, not verified causal edges.
5. Guides/examples/crosswalks: review concepts and hypothetical cases. Use the actual canonical source fields instead of assuming a summarized example is exact.
6. Evidence handoff: generate, import, validate or export GIR v1. Validation implements the keywords present in the supplied schema; semantic warnings are partial checks, not authorization. No automatic storage of handoff or user-entered context.
7. Metrics: descriptive arithmetic and review checklist; no fabricated observations or implied field efficacy.
8. Settings: export workspace JSON before switching browsers or clearing data. Import replaces the current review state after confirmation. No cross-device sync. Avoid simultaneous editing in different tabs: last completed local save wins; no merge protocol.

## Hosted/PWA deployment
Serve the extracted folder from an isolated HTTPS origin or path (localhost is suitable for development). From the bundle directory: `python -m http.server 8000`, then open `http://localhost:8000/index.html`. Service worker caches only the explicitly enumerated bundled files, never third-party resources. Initial online visit required for installation; if installation fails, embedded core still works once loaded. For an update, bump the cache name in `sw.js`, regenerate build output, and deploy together. The new worker waits for old tabs to close. Close all atlas tabs and reopen after an update. Service workers do not work on `file://`. A single SVG manifest icon is included; native installability varies by browser and platform. Do not rely on offline external references or live AI. No hosting or publication was performed.

## File tree
- `index.html` — self-contained interactive workbench (embedded CSS, JS, data)
- `reference.html` — full static compendium
- `ALL_1500_PROMPTS.md`, `FOLLOWUP_RECIPES.md`, `MASTER_ORCHESTRATOR.md` — text archives and extended orchestration chains
- `sources/` — six canonical files, unchanged
- `manifest.webmanifest`, `icon.svg`, `sw.js` — optional hosted offline pack
- `build/template.html`, `build/app.js`, `build/content.py`, `build/build.py` — maintainable source
- `build/test_app.py`, `build/test_embedded.py` — hosted and embedded browser smoke tests
- `VERIFICATION.md`, `SHA256SUMS.txt` — QA and integrity inventory

Rebuild with Python 3 and `jsonschema`: `python build/build.py`. Tests use Python Playwright and Chromium. See verification report for actually exercised paths. SHA-256 inventory checks byte integrity, not authorship or certification. When rebuilding, refresh hashes and bump the service-worker cache version if publishing.

## Source and design boundaries
All 300 challenges and 1,500 stage prompts retain the original GIR 1.0.0 source. Reconstructed role chains and 40 follow-up recipes extend them, not replace them. The role tracks, guides, case data, portfolios and implementation cadence are proposed or simulated, not actual evidence. Earlier interrupted transcripts were not recovered verbatim. Country-specific mandates, consent, sources, costs, metrics and efficacy must be verified. Source references are candidate advisers, not confirmed participants. No covert monitoring, coercion, unsafe work, operational military assistance or unauthorized disclosure. Qualified review is mandatory for consequential actions. No blanket standards-compliance or field-success claim.

Conceptual inspiration: [Feature Fusion Foundry](https://regenerative-architect.github.io/feature_fusion_foundry/) (reviewed), [AI Features Atlas](https://regenerative-architect.github.io/ai_features_atlas/) (inaccessible during this build); no external code copied. Original attribution Foster + Navi / Planetary Restoration Archive. No new distribution license assumed. Source links retain their own terms. See original README and verification in `sources/`.
