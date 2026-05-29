<div align="center">
  <img src="https://raw.githubusercontent.com/epinethrone/apricity/main/mempalace_dashboard/static/apricity-logo.png" alt="Apricity" width="120" />
  <h1>Apricity Wiki</h1>
  <p><strong>A local, zero-dependency web UI for your <a href="https://github.com/MemPalace/mempalace">MemPalace</a> personal-memory store.</strong></p>
</div>

Welcome! This wiki is the complete guide to **using** Apricity — what every panel does, how each feature works, and how to configure and secure it. Everything here is based on how the current code actually behaves.

## What Apricity is (and isn't)

Apricity is the **window onto your MemPalace**. MemPalace gives an AI assistant a structured, durable memory — organised into **wings → rooms → drawers** (memories) plus a **knowledge graph** of facts — all stored locally. Once you have hundreds of memories, you need a way to *see, search, and curate* them without dropping into SQL or living inside an MCP shell. That's Apricity.

It is **not** a memory system of its own. It reads and writes an *existing* MemPalace install on the same machine, through the official `mempalace` Python package. If MemPalace isn't installed, Apricity has nothing to show.

> **Vocabulary:** a **wing** is a top-level area (often a project), a **room** is an aspect within a wing (e.g. `decisions`, `backend`), and a **drawer** is a single memory. Apricity's UI calls drawers "memories."

## The five things you'll do most

| I want to… | Go to |
|---|---|
| Find a memory fast | [Browsing & Searching](Browsing-and-Searching) |
| Write or edit a memory | [Writing & Editing](Writing-and-Editing) |
| Delete something (and undo it) | [Deleting & Recovering](Deleting-and-Recovering) |
| Work with facts & links | [Knowledge Graph & Tunnels](Knowledge-Graph-and-Tunnels) |
| Know when memories change | [Notifications](Notifications) |

## A 60-second feel for the app

<div align="center">

![Search](https://raw.githubusercontent.com/epinethrone/apricity/main/assets/apricity-search-dark.svg#gh-dark-mode-only)
![Search](https://raw.githubusercontent.com/epinethrone/apricity/main/assets/apricity-search-light.svg#gh-light-mode-only)

![Inline editor](https://raw.githubusercontent.com/epinethrone/apricity/main/assets/apricity-editor-dark.svg#gh-dark-mode-only)
![Inline editor](https://raw.githubusercontent.com/epinethrone/apricity/main/assets/apricity-editor-light.svg#gh-light-mode-only)

</div>

## Core principles

- 🏠 **Local-first.** Binds to `127.0.0.1`. No telemetry, no cloud, no accounts beyond your own local login.
- 🪶 **Zero runtime dependencies.** A single standard-library Python server + plain HTML/CSS/JS. No `npm`, no Docker, no build step.
- 🛡️ **Safe by construction.** Every write goes through the official `mempalace` package; every delete and edit is snapshotted and recoverable; ETag concurrency control prevents lost edits.
- ⚡ **Fast.** Reads the SQLite/Chroma backends directly; a localStorage cache, gzip, and serve-time minification make reloads feel instant.

## New here? Start with these

1. **[Installation & First Run](Installation-and-First-Run)** — get it running and create your login.
2. **[Tour of the Interface](Tour-of-the-Interface)** — learn the three-pane layout in two minutes.
3. **[Keyboard Shortcuts](Keyboard-Shortcuts)** — the handful of keys that make it fast.
