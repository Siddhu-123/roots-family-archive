<a id="readme-top"></a>

<div align="center">

<h1>Roots · Family Archive</h1>

<p><b>A private, offline-first family tree and memory archive that lives entirely in your browser.</b><br/>
No accounts, no servers, no tracking. Records, photos, documents and voice recordings stay in your own IndexedDB storage.</p>

<p>
  <a href="https://siddhu-123.github.io/roots-family-archive/"><b>Live demo</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#backups">Backups</a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&amp;logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&amp;logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Status: active" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" />
</p>

</div>

<p align="center"><img src="docs/screenshots/tree.png" alt="Roots family tree view" width="900" /></p>

The demo opens with a **fictional sample family** (the Rao family, 12 members across 4 generations). Choose **Start my family** to replace it with your own archive. Everything you enter is stored in your own browser (IndexedDB). Status: complete.

## Highlights

- **Local-only by design.** Dexie / IndexedDB holds the whole archive; there is no backend, account or tracking.
- **Atomic saves with a stale-tab guard.** Each write runs in one Dexie transaction that checks the current revision and refuses to overwrite changes made in another tab.
- **Recovery built in.** Every save adds a snapshot and prunes the oldest so 30 are kept; a second tab reloads through `BroadcastChannel`.
- **Complete, validated backups.** The ZIP includes family.json plus every referenced photo, document and recording, checked before it replaces anything; a 500 MB expanded-size limit applies.
- **Tested and installable.** 36 Vitest unit tests plus a Playwright browser suite, and a `vite-plugin-pwa` app that works offline.

## Features

### Family tree and people

- **Interactive family tree** built with React Flow and dagre: whole-family, ancestors and descendants views, minimap, zoom, keyboard navigation and reduced-motion support.
- **Person editing and relationships** with parent, partner and sibling links, plus life events, places and family connections.
- **Made for Indian family structures**: name-only entry, native-script names (for example Telugu), gothram, maiden surname, ancestral village, nicknames and kinship terms, uncertain or approximate dates, and oral-history sources.

### Memories and interviews

- **Memories**: stories, photos, documents, traditions, family recipes and voice recordings, each shareable across several members.
- **Guided conversations**: interview prompts with saved drafts to help capture an elder's stories.
- **Timeline and member profiles** with life events, places and family connections.

### Archive portability

- **Local-only storage** (Dexie / IndexedDB): atomic saves, 30 automatic recovery snapshots, and protection against editing from a stale second tab.
- **Complete ZIP backup and restore** including every referenced photo, document and recording, validated before it replaces anything.
- **GEDCOM import and export** for moving genealogy records to and from other tools.
- **Installable PWA** that works offline, with a responsive layout down to 320 px and adjustable text size.

<table>
  <tr>
    <td align="center"><b>Memories</b><br/><img src="docs/screenshots/memories.png" alt="Memory list in Roots" width="420" /></td>
    <td align="center"><b>Members</b><br/><img src="docs/screenshots/members.png" alt="Family member list in Roots" width="420" /></td>
  </tr>
  <tr>
    <td align="center"><b>Timeline</b><br/><img src="docs/screenshots/timeline.png" alt="Family timeline in Roots" width="420" /></td>
    <td align="center"><b>Mobile tree</b><br/><img src="docs/screenshots/mobile-tree.png" alt="Family tree on a narrow screen" width="260" /></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
  A["React UI views"] --> B["useArchive commit"]
  B --> C["Dexie transaction"]
  C --> D["IndexedDB active, snapshots and attachments"]
  D --> E["BroadcastChannel reload in other tabs"]
  C --> F["Backup export"]
  F --> G["ZIP family.json plus media"]
  G --> H["Validated restore"]
  I["GEDCOM import or export"] --> B
```

The UI writes through a single `useArchive` commit queue. A Dexie transaction checks the stored revision, saves a recovery snapshot, prunes to 30, and writes the archive and its attachments together. A `BroadcastChannel` message makes other tabs reload the latest record. Backup export gathers the referenced media into a ZIP, and restore validates the ZIP before previewing and replacing the archive. GEDCOM import and export use `read-gedcom`; GEDCOM carries records only, not media.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Family tree views and layout | ✅ Done | React Flow + dagre, minimap, keyboard nav |
| Person editing and relationships | ✅ Done | Indian naming fields, approximate dates |
| Memories and media | ✅ Done | Photos, documents, recipes, voice recordings |
| Interview prompts | ✅ Done | Saved drafts per conversation |
| Timeline and profiles | ✅ Done | Life events and places |
| IndexedDB persistence | ✅ Done | Atomic saves, stale-tab guard |
| Recovery snapshots | ✅ Done | 30 kept, oldest pruned |
| ZIP backup and restore | ✅ Done | Validated, previewed before replacing |
| GEDCOM import / export | ✅ Done | Media not included |
| PWA and offline support | ✅ Done | `vite-plugin-pwa` |
| Unit and browser test suites | ✅ Done | Vitest (36 tests) and Playwright |
| Multi-device sync | ⏳ Planned | Not supported today; archive is local by design |

## Quick start

Requires Node.js 22.12 or later.

1. Clone and run the dev server:

```bash
git clone https://github.com/Siddhu-123/roots-family-archive.git
cd roots-family-archive
npm ci
npm run dev
```

2. Open the address Vite prints (default `http://127.0.0.1:4173`). Use the same browser and address each time: a different hostname or port is a separate storage area.

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Dev server on 127.0.0.1 |
| `npm run build` | Type-check and produce `dist/` (set `BASE_PATH=/sub/path/` to deploy under a sub-path) |
| `npm test` | Unit tests (Vitest, 36 tests) |
| `npm run test:ui` | Browser suite (Playwright; starts its own dev server on port 4183) |
| `npm run preview` | Serve the production build locally |
| `node scripts/capture-screenshots.mjs` | Regenerate the README screenshots from the sample data |

For production and offline checks, build, run `npm run preview -- --port 4184 --strictPort`, then in another terminal:

```bash
ROOTS_UI_BASE_URL=http://127.0.0.1:4184 ROOTS_UI_PRODUCTION=1 npm run test:ui
```

The browser suite uses local Chrome on macOS when available, otherwise Playwright Chromium (`npx playwright install chromium`). Microphone tests use a simulated input.

## Backups

Because data lives only in your browser, back it up:

- In **Backups**, choose **Export complete ZIP**. It contains all records and every photo, document and recording. Store a copy outside the browser.
- Restore from the same screen. Roots validates the ZIP (MIME allow-list, 50 MB per file, relationship checks), previews it, and saves a recovery snapshot before replacing anything.
- **GEDCOM** covers genealogy records only and does not include media. Use the ZIP to move or restore the whole archive.

<details>
<summary><b>Project structure</b></summary>

```
src/
  App.tsx, main.tsx        app shell
  TreeView.tsx             React Flow tree and layout
  PeopleView.tsx, Profile.tsx, PersonEditor.tsx, Relationships.tsx
  Memories.tsx, Interview.tsx, Timeline.tsx
  BackupsView.tsx, backup.ts, gedcom.ts, interop.ts
  Settings.tsx, ui.tsx, styles.css    settings, shared UI primitives, styles
  model.ts, storage.tsx    data model, dates, IndexedDB persistence
  seed.ts                  fictional Rao family sample
tests/                     Vitest unit tests and Playwright specs
scripts/                   screenshot capture
docs/screenshots/          README images
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| UI | React 19, TypeScript, Vite 8 |
| Tree | `@xyflow/react` + `@dagrejs/dagre` |
| Storage | Dexie / IndexedDB |
| Forms | react-hook-form + Zod |
| UI primitives | Radix UI dialogs and menus |
| Archives | `fflate` for ZIP, `read-gedcom` for GEDCOM |
| Offline | `vite-plugin-pwa` |
| Tests | Vitest and Playwright |

## Known limitations

- Data lives in one browser's storage. Clearing site data loses it unless you saved a ZIP backup.
- No sync, accounts or multi-device sharing.
- GEDCOM round-trips are lossy for parent/sibling link details (dates, places, status are exported only as notes).
- Tested in Chrome only; Safari, Firefox and real microphone hardware are untested.

## Credits

Third-party libraries are listed in [THIRD_PARTY.md](THIRD_PARTY.md).

## License

[MIT](LICENSE) © 2026 B S Siddhartha

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
