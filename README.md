# Aurora

**Modern lightweight self-hosted CalDAV + CardDAV web client.**

A beautiful, responsive, self-hosted web frontend that connects to **any** CalDAV/CardDAV server (Radicale, Baïkal, Nextcloud, DAViCal, etc.).

Leave Google Calendar/Contacts without Nextcloud bloat. Just a clean, fast UI for your existing lightweight backend.

![Aurora](https://via.placeholder.com/1200x600/1a1a2e/ffffff?text=Aurora+Calendar)

## Why Aurora?

- People want to leave Google Calendar/Contacts
- Nextcloud is too heavy just for calendars + contacts
- Lightweight backends (Radicale, Baïkal) work great for sync
- Almost no polished, modern web UI exists for viewing/editing

Aurora fills that gap: excellent UX, not a full suite.

## Features (planned / in progress)

- Month / Week / Day / Agenda views
- Drag-and-drop events
- Full recurring event support (RRULE)
- Multi-calendar colors & visibility
- Contacts management (CardDAV)
- Offline-capable PWA
- Dark mode + themes
- Mobile responsive
- Easy Docker deploy
- Works with any standards-compliant CalDAV/CardDAV server

## Quick Start (Docker)

```bash
docker compose up -d
```

Then open `http://localhost:3000` and connect to your CalDAV server.

## Tech Stack

- React + TypeScript + Vite
- tsdav (CalDAV/CardDAV client)
- date-fns + ical.js
- Tailwind CSS
- PWA support

## Development

```bash
git clone https://github.com/HimanshuRag/aurora.git
cd aurora
pnpm install
pnpm dev
```

## Contributing

Contributions welcome! This is a community-driven project to fill a real self-hosting gap.

## License

MIT
