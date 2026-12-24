# QR Stamp

Turn a boring QR code into a cute postage stamp.

**Live demo:** https://qrstamp-uditwastaken.vercel.app

## What it does
Paste a link, pick sample art or upload your own picture, and the QR code is drawn as dots over the image inside a perforated postage-stamp frame. Style it, then download it.

## Features
- Link or text input with chunky, medium, or fine dot detail
- Sample art (sunset, daisy, cherries) or your own uploaded picture
- Zoom, brightness, contrast, colour pop, and positioning controls
- Dot shapes: dots, squares, diamonds, sparkles
- Ink and paper colour choices, scan-safety control
- Stamp, card, or clean frame with caption and price tag
- Export as PNG or SVG, copy to clipboard, or print a PDF stamp sheet
- Undo, redo, and a "Surprise me" shuffle
- Everything runs in the browser. Your picture never leaves the page.

## Tech stack
- Single-file HTML, CSS, and vanilla JavaScript
- Canvas for rendering the stamp
- qrcode-generator and jsPDF from CDN
- Hosted on Vercel

## Run locally
No build step needed.

```bash
git clone https://github.com/uditshroti69/qrstamp.git
cd qrstamp
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser. You can also just open `index.html` directly.

## Usage
1. Paste your link in the Link tab.
2. Pick art or upload a picture in the Art tab.
3. Style the dots and stamp frame.
4. Save PNG, SVG, or a printable PDF sheet. Test-scan one stamp before printing a full sheet.

## Project structure
- `index.html` - the whole app: markup, styles, and logic
- `favicon.svg`, `favicon.ico` - site icons

## Build your own version
Fork the repo, edit `index.html`, and deploy the folder to any static host such as Vercel, Netlify, or GitHub Pages. Change the sample art, colours, and captions in the script section to make it yours.

## Contributing
Issues and pull requests are welcome. Keep changes simple and test that exported stamps still scan.

## License
No license file yet. Ask the author before reusing the code commercially.

Made by [Udit Shroti](https://uditshroti.in)
