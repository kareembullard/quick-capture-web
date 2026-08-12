# quick-capture-web

Live: [https://kareembullard.github.io/quick-capture-web/](https://kareembullard.github.io/quick-capture-web/)

Hotkey-style capture: pick a type, type an entry, save — zero navigation.

## What it is

A static, single-file web app version of [quick-capture](https://github.com/kareembullard/quick-capture) (the original tkinter + SQLite desktop app). This public version:

- Stores entries in your browser's `localStorage` instead of a shared SQLite database — data is private to your browser and device, and never leaves it
- Has generic entry types (Journal / Task / Idea / Note) instead of anything personal
- **Export/Import JSON** — the intended way to use this for anything you actually want to keep: back up your real entries or move them to another device without ever publishing them
- Makes no network calls

## Features

**Capture tab:** type dropdown, text box (supports `**bold**`, `*italic*`, `` `code` ``, with a live Preview toggle), optional tags, Save (or `Ctrl+Enter`).

**Recent tab:** last 100 entries, filterable by type and tag, full-text search, inline edit, delete individually or all at once, Export/Import JSON.

## Run locally

Just open `index.html` in a browser — no build step, no server required.

## Screenshot

_(placeholder)_
