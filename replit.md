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
- **AI**: OpenAI via Replit AI Integrations proxy (no user key needed)

## Applications

### Trend Hunter AI (`artifacts/trend-hunter`)
A dark-themed, neon analytics-style niche research and viral content intelligence tool for social media creators.

**Pages:**
- `/` — Dashboard (Mission Control) — trending niches, viral stats, platform breakdown
- `/niches` — Niche Explorer — search/browse/validate niches with AI scoring
- `/viral` — Viral Radar — trending content feed with "Steal This Idea" breakdowns
- `/creators` — Creator Spy — search, bookmark, and analyze creator competitors
- `/projects` — Research Projects — organize saved niches, creators, and ideas into folders
- `/alerts` — Trend Alerts — keyword monitoring with spike notifications
- `/generate` — AI Studio — generate scripts, hooks, hashtags, thumbnail prompts
- `/ai-chat` — AI Research Assistant — conversational AI powered by GPT (SSE streaming)

**Tech:**
- React + Vite, Wouter routing, TanStack Query
- Recharts for visualizations
- Framer Motion for animations
- Dark theme with neon cyan/purple/green accents

### API Server (`artifacts/api-server`)
Express 5 backend serving all API endpoints under `/api`.

**Route modules:**
- `routes/niches.ts` — CRUD + AI-powered niche validation
- `routes/creators.ts` — Bookmark/search/analyze creators
- `routes/viral.ts` — Viral content feed and stats
- `routes/projects.ts` — Research project folders
- `routes/alerts.ts` — Trend alert management
- `routes/ai.ts` — AI content generation (scripts, hooks, hashtags, analysis)
- `routes/openai.ts` — Conversational AI with SSE streaming

## Database Schema

- `niches` — saved niches with viral scores and competition levels
- `creators` — bookmarked social media creators
- `viral_content` — tracked viral posts with "steal this idea" data
- `projects` — research project folders
- `saved_ideas` — ideas saved to projects
- `alerts` — trend monitoring alerts
- `conversations` + `messages` — AI chat history

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## AI Integration

Uses Replit AI Integrations for OpenAI access (no user API key needed). Charges billed to Replit credits.
- `AI_INTEGRATIONS_OPENAI_BASE_URL` and `AI_INTEGRATIONS_OPENAI_API_KEY` are auto-provisioned.
- Server: `lib/integrations-openai-ai-server`
- React hooks: `lib/integrations-openai-ai-react`

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
