# rig

The lane's resident service: it keeps a heartbeat every minute, serves a status board readable in under a minute, and turns the night's run log into a morning digest. Pages are rendered on the server (Hono + JSX, no client-side JavaScript) for slow readers, so nothing animates, truncates, or only makes sense live. Start with the [vision](docs/vision.md) and the [style guide](docs/styleguide.md); decisions live in [docs/adr/](docs/adr/).

## Quickstart

Requires Node 22+ and pnpm.

```sh
cp .env.example .env   # set LANE_ID and LANE_MARKER; PORT defaults to 8787
pnpm install
pnpm dev               # http://localhost:8787
```

Checks:

```sh
pnpm test              # vitest
pnpm typecheck         # tsc --noEmit
```

`pnpm start` runs the same server without the file watcher. Once it is up:

- `GET /` — the status board, linking to each night's digest
- `GET /health` — `{"ok": true, "lane": …}`
- `GET /digest/:night` — the morning digest page for a night (e.g. `/digest/2026-10-28`)
- `GET /api/digest/:night` — the same digest as JSON

## Layout

| Path | What lives there |
| --- | --- |
| [src/server.ts](src/server.ts) | Entry point; serves on `PORT` (default 8787) |
| [src/app.tsx](src/app.tsx) | Routes: status board, `/health`, digest page and API |
| [src/heartbeat.ts](src/heartbeat.ts), [src/status.ts](src/status.ts), [src/lane.ts](src/lane.ts), [src/config.ts](src/config.ts) | The minute heartbeat, board state, lane identity, and configuration |
| [src/digest/](src/digest/) | Reading a night's run log into a digest (`reader.ts`, `types.ts`) |
| [src/views/](src/views/) | Server-rendered pages: layout, status board, and digest |
| [test/](test/) | Vitest suites for the digest reader/routes/pages and the status board |
| [runs/](runs/) | Example night run logs, tracked as read-only fixtures — don't edit them |
| [docs/](docs/) | [Vision](docs/vision.md), [style guide](docs/styleguide.md), [ADRs](docs/adr/), and finished [plans](docs/plans/done/) |
| [.agents/skills/](.agents/skills/) | Shared agent skills, one folder each with a `SKILL.md` |
| [.github/workflows/digest-preview.yml](.github/workflows/digest-preview.yml) | Manually-triggered workflow that renders a short-lived digest preview |

Working on this with an agent: start at [AGENTS.md](AGENTS.md) ([CLAUDE.md](CLAUDE.md) just includes it). Never commit `.env`, tokens, or previews — `.env.example` is the tracked template.

## License

MIT — see [LICENSE](LICENSE).
