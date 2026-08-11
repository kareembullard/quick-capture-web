# quick-capture-web

Live demo: [https://kareembullard.github.io/quick-capture-web/](https://kareembullard.github.io/quick-capture-web/)

Hotkey-style capture: pick a type, type an entry, save — zero navigation.

## What it is

A static, single-file web app version of [quick-capture](https://github.com/kareembullard/quick-capture) (the original tkinter + SQLite desktop app). This public version:

- Stores entries in your browser's `localStorage` instead of a shared SQLite database — data is private to your browser and device, and never leaves it
- Has generic entry types (Journal / Task / Idea / Note) instead of anything personal
- Makes no network calls

**Capture tab:** type dropdown, text box, optional tags, Save (or `Ctrl+Enter`).
**Recent tab:** last 50 entries, filterable by type, deletable individually or all at once.

## Run locally

Just open `index.html` in a browser — no build step, no server required.

## Screenshot

_(placeholder)_
