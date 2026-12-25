# QR Stamp

Turn any link into a printable QR stamp. Paste a link, pick sample art or upload a picture, and the QR code is drawn as dots over the image inside a perforated postage-stamp frame.

**Live:** https://qrstamp-uditwastaken.vercel.app

## Features

- Link or text input with a live QR stamp preview
- Sample art styles, or drop / paste your own picture
- Dot shape, ink, paper, caption and price controls
- Dot detail levels (chunky, medium, fine) and export sizes (1x, 2x, 4x)
- Save as PNG or SVG, copy to clipboard, or print a stamp sheet (PDF)
- Undo / redo and a "Surprise me" randomizer
- Everything runs in the browser. Your picture never leaves the page.

## Tech stack

- Next.js 14 (App Router)
- React 18 + TypeScript
- Tailwind CSS
- qrcode-generator and jsPDF (loaded from CDN)

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Build

```bash
npm run build
npm start
```

## Project structure

```text
app/            Layout, page and global styles
components/     React components (AppShell boots the app)
lib/            App markup and client logic
public/         Static assets (favicon)
```

## Deploy

Hosted on Vercel, connected to this GitHub repository. Every push to `main` deploys automatically.

Made by [Udit Shroti](https://uditshroti.in).
