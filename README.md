# ToolNest

A lightweight, responsive collection of free browser-based tools.

## Included tools
- QR Code Generator (uses qrcodejs from a CDN)
- Image Compressor (browser canvas)
- Word Counter
- Password Generator
- Unit Converter
- Percentage Calculator
- JSON Formatter
- Text Case Converter

## Run locally
Open `index.html` in a modern browser. For best results, use a local static server or deploy to a static host. QR generation requires an internet connection to load its small QR library from cdnjs.

## Deploy to Cloudflare Pages using GitHub
1. Create a GitHub account and a new public repository named `toolnest`.
2. Upload `index.html`, `style.css`, and `app.js` to the repository root.
3. In Cloudflare, open Workers & Pages → Create → Pages → Connect to Git.
4. Select the `toolnest` repository.
5. Framework preset: None. Build command: leave blank. Build output directory: `/` (or `.` if the dashboard requests it).
6. Deploy. Cloudflare will provide a `*.pages.dev` address.

## Notes
- The site does not require a backend or collect visitor text/images.
- Theme and recently-used tools are stored in the visitor's browser using localStorage.
- Before public launch, add a real contact address, privacy policy, terms, and any required disclosures. Do not use the placeholder contact address in the footer as a real mailbox.
- ToolNest is a working project name; check name and domain availability before investing in branding.
