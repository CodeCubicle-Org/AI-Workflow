# Replit Agent — project context

Follow **[AGENTS.md](AGENTS.md)** for artifact paths, SDLC phase order, operating rules, and skill pointers. Read that file at the start of any workflow task (wishlist → PRD → stories → test plan → implement → test).

## Skills

Project skills live under **`.agents/skills/<skill-name>/SKILL.md`** (mirrored from `skills/`). Replit Agent discovers them automatically from that path.

- **Invoke:** `/<skill-name>` (e.g. `/create-prd`) or pick from the skill menu; Agent may also match on the skill `description`.
- **Source of truth:** `skills/<skill-name>/SKILL.md`. After editing skills, run `node scripts/sync-skills.js` so `.agents/skills/` (and other IDE mirrors) stay aligned.
