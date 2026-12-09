# LinkNest

A fast, visual bookmark manager for the web. Save links, images, PDFs and prompts,
organize them with folders, tags and instant search, and read articles
distraction free. Local first, works fully offline, with optional cloud sync
across devices.

**Live:** https://linknest-inky.vercel.app

![LinkNest](docs/app-preview.png)

> **Source is private.** This repository is the product and engineering
> documentation. Everything described below is in the shipped build.

## Features

- **Visual bookmarks.** Every link becomes a card with an auto-fetched preview image, title, description and favicon. Sites without an OG image get a generated text preview.
- **More than links.** Images and PDFs, with rendered first-page thumbnails, plus text prompts organized by category.
- **Organize.** Nested folders, an eight colour tag system, and a per-folder Links / Images / PDFs filter.
- **Three layouts.** Masonry, list and gallery, with animated transitions.
- **Instant search.** A ⌘K command palette over titles, domains, tags and captured article text.
- **Drag and drop.** Reorder cards, reorder and nest folders, drop bookmarks into folders. Spring-based motion, full keyboard support.
- **Reading workflow.** Inbox, Reading, Finished and Archived states, plus a Reader Mode that captures a clean offline copy of any article with notes and highlights.
- **Smart collections.** Saved rule-based views that populate themselves.
- **Find related.** Semantic search and duplicate detection, using on-device embeddings.
- **Import and export.** Netscape bookmarks HTML, so browser exports work, plus a portable JSON format.
- **PWA.** Installable and offline capable, responsive on desktop and mobile.
- **Browser extension.** One-click save from any tab.
- Light and dark themes.

Optional, and off unless configured: cloud sync across devices via Supabase with
Google sign-in, and AI assists for suggested tags and article summaries.

## Stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Zustand ·
Dexie (IndexedDB) · Framer Motion · Radix UI · Supabase · Vitest

## How it works

Local first. Every read and write hits IndexedDB immediately, so the UI never
waits on the network. When signed in, writes also sync to Supabase, last write
wins by `updatedAt` and enforced server side, pulling on load and over realtime.
Captured articles, previews and embeddings are computed and cached locally.

Row-Level Security protects each user's rows, so the Supabase anon key is safe
to ship to the client. The Anthropic key used by the AI assists stays server
side and is never exposed.

## Engineering notes

The private repository carries the decisions behind this, including twelve
architecture decision records:

| ADR | Topic |
| --- | --- |
| 001 | State management |
| 002 | Animation system |
| 003 | Folder architecture |
| 004 | Storage strategy |
| 005 | Design principles |
| 006 | Drag and drop architecture |
| 007 | Command palette architecture |
| 008 | Layout modes |
| 009 | Cloud sync architecture |
| 010 | AI features |
| 011 | Smart collections |
| 012 | Semantic search |

Alongside a product spec, a domain glossary, a design system document and a roadmap.

---

© 2026 Krish Singh. All rights reserved. Open an issue if you would like to reuse it.

Built by [Krish Singh](https://www.linkedin.com/in/krish-appcreations). B.Tech, IIT Patna.
