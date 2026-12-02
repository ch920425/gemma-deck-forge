# Gemma Deck Forge

Public-facing app that turns an idea into a Figma Slides deck via visible agentic stages (context gather → brief → angle → 10-slide outline → Figma Desktop Bridge build → export/review/fix QA loop).

Keep every change safe to clone, inspect, and run without private context, hardcoded local paths, fake progress, or credential-shaped test strings.

## Setup & Commands

```bash
npm install && cp .env.example .env
npm run setup:check
npm run dev -- --port 5174
npm run install:guide
npm run lint && npm test && npm run build
# Release / opt-in gates:
npm run security:scan && npm run test:coverage && npm audit --json
npm run test:e2e   # opt-in
npm run test:live  # opt-in (requires CEREBRAS_API_KEY + active Figma Desktop Bridge)
```

Live model env: `CEREBRAS_API_KEY`, `CEREBRAS_MODEL=gemma-4-31b`. Optional context adapters: `KNOWLEDGE_SUPABASE_WORKDIR`, `KNOWLEDGE_SUPABASE_DB_URL`, `LOCAL_NOTES_PATH`.

## Code Map

- `src/App.tsx` — workflow UI and SSE rendering.
- `src/server/` — `apiPlugin.ts` (API routes), `cerebras.ts` (client + redaction), `contextSwarm.ts`, `textSwarms.ts`, `knowledge.ts`, `feedbackStore.ts`, `deck.ts`, `figmaBridge.ts` (local WS bridge).
- `src/shared/` — `figma.ts` (build/QA script gen), `prompts.ts`, `outlineStyles.ts`, `schema.ts`.
- `bin/gemma-deck-forge.mjs` — setup/security CLI (must report configured status only, never print secret values).
- `skills/` — reusable agent/operator procedures.

## Security Rules

- Never commit `.env`, API keys, tokens, private host paths, or account-specific KB identifiers.
- Keep context adapters generic via env vars; use constructed dummy strings in tests.
- Redact provider errors before surfacing to browser or logs. Run `npm run security:scan` before public-release commits.
