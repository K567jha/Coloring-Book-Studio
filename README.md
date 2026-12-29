# Coloring Book Studio

A responsive React + Vite workspace for designing, coloring, organizing, and exporting printable coloring books.

## Run locally
```bash
npm install
npm run dev
```

## Features
- Project dashboard with browser-local autosave
- Starter illustration gallery and book creation flow
- Canvas coloring editor with brush, eraser, undo/redo, palette, and brush sizing
- Import your own PNG/JPG artwork
- Page management and print-size settings (US Letter, A4, square)
- Export individual pages as PNG and complete books as PDF
- Prompt helper for preparing illustration briefs

## Notes
Projects are stored in this browser using localStorage. The prompt helper creates prompts only; connecting an image-generation provider requires your own API/backend. No API key is embedded in this frontend.
