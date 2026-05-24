# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### YTMP3 YouTube Playlist Downloader (`artifacts/ytmp3`)
- **Type**: react-vite, single page app
- **Preview path**: `/`
- **Purpose**: YouTube playlist/video to MP3/MP4 converter
- **Frontend**: React + Vite + Tailwind (purple-to-blue gradient theme)
  - Components: Header, Converter (main tool), Features, HowItWorks, FAQ, Footer
  - Uses hooks from `@workspace/api-client-react` for all API calls
  - Polls conversion status every 2 seconds during active jobs

### API Server (`artifacts/api-server`)
- **Type**: Express 5 API
- **Preview path**: `/api`
- **Routes**:
  - `GET /api/convert/capabilities` — checks yt-dlp and ffmpeg availability
  - `POST /api/playlist/info` — fetches YouTube playlist metadata via yt-dlp
  - `POST /api/convert/start` — starts a conversion job (async)
  - `GET /api/convert/status/:jobId` — polls job status
  - `GET /api/convert/download/:jobId/:fileId` — downloads a converted file
  - `GET /api/convert/download-zip/:jobId` — downloads all files as ZIP
- **Key libs**:
  - `artifacts/api-server/src/lib/ytdlp.ts` — yt-dlp and ffmpeg wrappers
  - `artifacts/api-server/src/lib/jobManager.ts` — in-memory job queue with async processing
- **yt-dlp path**: `/nix/store/39bpsx6xv7qrcnnbv65zmh8sabqdyl49-yt-dlp-2024.12.23/bin/yt-dlp`
- **ffmpeg path**: `/nix/store/s41bqqrym7dlk8m3nk74fx26kgrx0kv8-replit-runtime-path/bin/ffmpeg`
- Jobs auto-cleanup after 1 hour
- No database needed (in-memory job tracking)
