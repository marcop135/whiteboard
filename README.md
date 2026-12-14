<a href="https://whiteboard.marcopontili.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/brand/readme-dark.png">
    <img alt="whiteboard: an Excalidraw whiteboard with LaTeX, Markdown and PDF export" src=".github/brand/readme-light.png">
  </picture>
</a>

# Whiteboard

A whiteboard for sketches, formulas, notes, and quick flowcharts. Draw, drop in LaTeX or Markdown, export when done. No account, no upload, works offline. Built on [Excalidraw](https://github.com/excalidraw/excalidraw).

**Live app: [whiteboard.marcopontili.com](https://whiteboard.marcopontili.com/)**

## Example: Illustrate the Pythagorean theorem

1. Draw a right triangle on the [Excalidraw canvas](https://plus.excalidraw.com/how-to-start). Label the two sides that meet at the right angle **a** and **b**, and the opposite side **c**.
2. Choose **Insert > LaTeX**, type `a^2 + b^2 = c^2`, then select **Insert**. Move the equation next to the triangle.
3. Choose **Export > PDF** to save the drawing and equation together.

<p align="center">
  <img alt="Desktop: labeled examples of a hand-drawn triangle, LaTeX formula, Markdown note and Mermaid flowchart" src="docs/readme/desktop-light.png#gh-light-mode-only" width="100%">
  <img alt="Desktop: labeled examples of a hand-drawn triangle, LaTeX formula, Markdown note and Mermaid flowchart" src="docs/readme/desktop-dark.png#gh-dark-mode-only" width="100%">
</p>

<p align="center">Desktop: sketch, LaTeX, Markdown and Mermaid on one board</p>

<p align="center">
  <img alt="Mobile: labeled sketch, LaTeX, Markdown and Mermaid examples between the drawing tools and bottom action bar" src="docs/readme/mobile-light.png#gh-light-mode-only" width="390">
  <img alt="Mobile: labeled sketch, LaTeX, Markdown and Mermaid examples between the drawing tools and bottom action bar" src="docs/readme/mobile-dark.png#gh-dark-mode-only" width="390">
</p>

<p align="center">Mobile: drawing tools above, Insert and Export below</p>

## Features

- **Drawing:** Use shapes, arrows, freehand strokes and text.
- **Insert:** Add LaTeX formulas, Markdown notes or Mermaid diagrams. Double-click a formula or note to edit its source.
- **Export:** Save as PDF, PNG, JPEG, SVG or `.excalidraw`, or copy the scene to the clipboard.
- **Named boards:** Changes save automatically in the browser. Whiteboard warns you when storage fills up.
- **Toolbar:** Switch between light, dark and system themes. On phones, Insert, Export, theme and help sit in the bottom bar.
- **Installable app** that opens `.excalidraw` files and accepts shared images and scenes.
- **Agent bridge**: Claude Code, Codex, Grok Build, and Cursor can use [`draw-scene`](docs/agent-surface.md) with a browser connection to draw and export scenes through `window.draw`.

## Privacy

Boards stay in the browser's IndexedDB; nothing is uploaded. Page views are counted with self-hosted, cookieless Matomo that honours Do Not Track; no cookies, no banner. Details: [whiteboard.marcopontili.com/privacy](https://whiteboard.marcopontili.com/privacy).

## Security

KaTeX runs in strict mode with `trust: false`, Markdown goes through DOMPurify, and fonts and assets are self-hosted. Report vulnerabilities as described in [SECURITY.md](./SECURITY.md).

## Built with

| Layer | Stack |
| --- | --- |
| Frontend | React 19, TypeScript, Excalidraw, KaTeX, marked, DOMPurify, jsPDF |
| Framework and build | Vite, vite-plugin-pwa (Workbox) |
| Backend | None: a static single-page app, boards in IndexedDB |
| Server | Apache behind Cloudflare, deployed from GitHub Actions |

## Development

```bash
git clone https://github.com/marcop135/whiteboard.git
cd whiteboard
npm ci
npm run dev        # http://localhost:5173
```

More commands: [docs/commands.md](docs/commands.md).

## Contributing

Read [CONTRIBUTING.md](./CONTRIBUTING.md), then [report a bug](https://github.com/marcop135/whiteboard/issues/new?template=01-bug-report.yml) or [request a feature](https://github.com/marcop135/whiteboard/issues/new?template=02-feature-request.yml).

## Author

[Marco Pontili](https://marcopontili.com)

## License

[MIT](./LICENSE)
