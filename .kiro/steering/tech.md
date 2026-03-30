# Tech Stack

## Core
- Vanilla HTML/CSS/JavaScript — no build tools, no frameworks, no dependencies
- Single file: `index.html` contains all markup, styles, and scripts inline

## External Resources
- Google Fonts: Cormorant Garamond (serif, headings) + DM Sans (sans-serif, body)
- Google Apps Script: backend endpoint that receives POST requests and writes to Google Sheets

## Backend Integration
- Order data is POSTed as JSON to `SHEET_URL` (a Google Apps Script web app URL)
- Uses `fetch` with `mode: 'no-cors'` and `Content-Type: text/plain` header
- The `SHEET_URL` constant in the script must be replaced with the deployed Apps Script URL
- In dev mode (URL not set), orders are logged to `console.table` with a simulated delay

## No Build System
There is no package manager, bundler, or build step. Open `index.html` directly in a browser or serve with any static file server.

## Common Commands
```bash
# Serve locally (any of these work)
npx serve .
python -m http.server 8080
```
