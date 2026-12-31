# MedMind Lab

Personal medical research, knowledge base, creative studio, and PWA workspace built as a zero-cost static web app (`index.html`, `manifest.json`, `sw.js`, `icon.svg`).

> **Disclaimer:** Personal learning and research-organization prototype. Not for clinical records, patient care, or medical-grade security.

## Workspace Modules (v4)

1. **Command Center (`home`)**: Quick-Capture Scratchpad (with one-click send to Journal or Research), Daily Task & Rotation Tracker, and exam/evidence links.
2. **Dashboard (`dashboard`)**: Entry counts across modules plus Journal category and Research pipeline stage breakdowns.
3. **Medical Knowledge Base (`journal`)**: Anonymized clinical notes, organ-system tags, category filtering, and a curated resource directory.
4. **Research & Academic Hub (`research` & `literature`)**: 5-stage Kanban summary (`Idea` → `Literature Review` → `Data Collection` → `Drafting` → `Submitted`), PICO/PECO builder, PubMed search/links, linked literature counts, and CSV export.
5. **Creative Studio (`creative`)**: Essays, medical humanities, side projects, and external portfolio links.
6. **Profile & CV (`profile`)**: Editable bio, education/leadership timeline, `mailto:` collaboration link, and print/PDF CV export.
7. **Backup (`backup`)**: Storage meter, JSON export/restore, and CSV export.

## Data & Privacy Notes

- Entries are stored locally in the browser under `medmind_v4` (with automatic migration from `medmind_v3` when present).
- The optional PIN lock is a **client-side privacy screen only**, not server-side authentication or encrypted clinical storage.
- Download JSON backups regularly before clearing browser data or testing major changes.

## PWA Installation & Updates

- **iPad / iPhone (Safari):** Share → **Add to Home Screen**.
- **Android (Chrome):** Menu → **Install app** or **Add to Home screen**.
- **Updates:** Service worker uses network-first handling for HTML; bump `CACHE_NAME` in `sw.js` when making major caching changes.
