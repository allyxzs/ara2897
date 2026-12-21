# Contributing to ARA 2897 · Archivist

Thank you for improving this Traditions-family, local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** works offline from `index.html`; no account, server, analytics or tracking; data stays on-device unless exported.
- **Trilingual parity (i18n):** every string, prompt and document section in English, Português (pt-BR) and Español with equivalent meaning.
- **Archival integrity:** provenance, original order, chain of custody, rights and restrictions; protect personal data and culturally sensitive records.
- **Accessibility:** semantic HTML, keyboard navigation, visible focus and contrast.

## Workflow
1. Fork and branch.
2. Edit `index.html`; update `docs/guide.md`, `examples/scenarios.md`, all READMEs and `CHANGELOG.md` when behaviour changes.
3. Run:

   ```bash
   node tests/run.mjs
   ```

   All checks, including EN/PT/ES i18n parity, must pass.
4. Test locally in EN, PT and ES, including offline use and exports.
5. Commit with a clear imperative message; open a pull request noting translation updates.

## Content
Cite sources, record provenance and uncertainty, credit donors and communities, and follow archival and heritage protocols.

## Issues
Include browser, language, reproduction steps, expected vs actual behaviour, and sources for corrections.
