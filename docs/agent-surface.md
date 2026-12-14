# Agent surface

Claude Code, Codex, Grok Build, and Cursor share [draw-scene](../public/.well-known/agent-skills/draw-scene/SKILL.md) through `.agents/skills/` and `.claude/skills/`. Connect the client to a browser with Playwriter before running the skill.

## Control contract

After the app mounts, the page exposes `window.draw` (the name predates the move to whiteboard and stays as the API):

| Method | Behavior |
| --- | --- |
| `getScene()` | Current scene as `.excalidraw` JSON (`serializeAsJSON`) |
| `setScene(json)` | Validate (`type: "excalidraw"`, `elements` array, max 20 MB), restore via `loadFromBlob`, replace the canvas, fit to content |
| `exportImage("png" \| "svg")` | PNG data URL or SVG markup; throws on an empty canvas |

Implementation: [`src/lib/agentBridge.ts`](../src/lib/agentBridge.ts), registered from [`App.tsx`](../src/App.tsx). The hamburger menu links "For agents" to `/for-agents.html`.

## Discovery URLs

| URL | Role |
| --- | --- |
| `/llms.txt` | When-to-use + control overview |
| `/auth.md` | No auth / no hosted MCP |
| `/for-agents.html` | Portal |
| `/openapi.json` | OpenAPI for static surfaces only |
| `/.well-known/api-catalog` | RFC 9727 linkset |
| `/.well-known/ard.json` | ARD catalog (twin: `ai-catalog.json`; entries carry both `type` and `mediaType`) |
| `/.well-known/agent-skills/index.json` | Skills index -> `draw-scene/SKILL.md` (self-hosted) |
| `/.well-known/security.txt` | Security contact (RFC 9116) |

## Constraints

- `robots.txt` keeps `Disallow: /` and every AI-crawler block; only the files above are `Allow`-listed, with `Content-Signal: ai-train=yes, search=yes, ai-input=yes` for those Allow-listed files. Every response carries a `Link` header to `/llms.txt` and `/.well-known/api-catalog`.
- The service worker's `navigateFallbackDenylist` keeps these paths from being answered with the app shell.

`npm run verify:agent-readiness` checks `dist/` and the bridge source; pass a base URL to check a running server.
