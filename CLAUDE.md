# CLAUDE.md: Auskunft

**What this is.** Auskunft is a hackathon monorepo for a GDPR Art. 15 access-request autopilot, built on 2 Dec 2026 by two people. Each person runs their own Claude Code session in parallel.

**Where the spec lives.** The full product spec, API contract and build plan are in **`docs/PRD.md`**, the single source of truth. Read it before writing code.

## Which track am I?

Every session works on exactly one track. The human states it in the starter prompt (PRD Appendix A). If you don't know your track, ask before writing any file.

| Track | Scope | May create or modify | Plan |
|---|---|---|---|
| **A: Engine** | Backend, agent pipeline, synthetic data, eval | `backend/**`, `docs/progress/track-a.md` | PRD §15 |
| **B: Experience** | Frontend, n8n, Stripe, demo assets | `frontend/**`, `integrations/**`, `docs/progress/track-b.md` | PRD §16 |
| Shared | `CLAUDE.md`, `docs/PRD.md`, `README.md`, `.gitignore` | Humans or the integration session only | PRD §17 |

## Hard rules

1. **Stay inside your track's paths.** If you need something from the other track, write it under "Requests to the other track" in your progress log and keep going with a mock or stub.
2. **Implement the API contract exactly as written.** It is PRD §10, frozen since 09:30: field names, casing and types. Only additive changes are allowed (new optional fields or new endpoints), and you must log them under "Contract additions". Never rename or remove anything.
3. **Use only Nebius Token Factory models in the product path**: Nemotron 3.5 Lightning, gpt-oss-120b and Qwen3-Embedding-8B. OpenAI and Anthropic may be used only for eval baselines on synthetic data.
4. **Use synthetic data only**:
   - reserved domains (`example.org`, `example.net`, `example.com`, `*.example`);
   - IPs from 192.0.2.x, 198.51.100.x or 203.0.113.x;
   - no emoji and no characters outside the BMP.
5. **Never commit secrets** (`.env`, `.env.local`). Commit `.env.example` files with placeholders instead.
6. **Don't edit `docs/PRD.md` or this file.** If the PRD is ambiguous, choose the simplest option consistent with it, log it under "Decisions" in your progress log, and continue. Ask the human only when you are blocked by missing credentials or a destructive action.
7. **Never claim "EU-only" residency.** The UI must read the residency label from `/api/health` (PRD §6, NFR-1).
8. **No `git push --force`, no history rewrites, no branch deletion.**

## Git

- Work on your branch: `track-a` or `track-b`.
- Commit small and often, prefixed `A: ` or `B: `. Push at least every 30–45 minutes.
- **Checkpoints merge into `main`** at CP1 11:00, CP2 13:15 and CP3 14:00. The exact procedure is in PRD §14.3. When the human says "checkpoint", do it.
- Before merging into main, your checks must pass:
  - Track A: `uv run pytest -q && bash scripts/smoke_api.sh`
  - Track B: `npm run lint && npm run build`

## Progress log (your memory across sessions)

After every task, update `docs/progress/track-<a|b>.md` using the template in PRD §14.4. Record:
- task status and time;
- how to run what you built;
- Decisions;
- Contract additions;
- Notes and Requests for the other track;
- Blockers.

**In a fresh session:** read this file, the PRD (§10 and your track plan) and your log. Then run `git status`, and continue with the first unchecked task.

## Commands

**Backend (Track A)**, run from `backend/`:

```
uv sync
uv run python -m scripts.smoke_nebius                  # A0 capability check
uv run python -m scripts.generate_data --seed 42       # synthetic data + labels
uv run python -m scripts.seed_db --reset               # tables, items, embeddings, inbox cases
uv run uvicorn app.main:app --reload --port 8000
uv run pytest -q
bash scripts/smoke_api.sh
uv run python -m eval.run_eval --systems auskunft,auskunft_no_agent,keyword_presidio
uv run python -m scripts.export_golden --case <case_id>
```

**Frontend (Track B)**, run from `frontend/`:

```
npm install
npm run dev                                            # http://localhost:3000
npm run lint && npm run build
# NEXT_PUBLIC_API_MODE=mock | live | replay   (in .env.local)
```

## Conventions

- **Backend**: Python 3.11+, FastAPI (async), Pydantic v2, SQLModel and psycopg 3. Use type hints and ruff, and keep modules small, following the layout in PRD §14.1.
- **Frontend**: TypeScript strict, Next.js App Router, Tailwind and shadcn/ui (zinc), lucide-react icons. Add no other UI kits. Keep colours and radii only in theme tokens (`app/globals.css`), because external UI elements will be swapped in later.
- **Times**: store UTC ISO-8601; display in Europe/Berlin.
- **Span offsets**: these are Python string indices. Because the data is BMP-only, they equal JavaScript string indices.
- **Ports**: backend 8000, frontend 3000.

## Definition of done (per task)

- The acceptance criteria in the PRD pass.
- The work is committed and pushed.
- The progress log is updated.
