# Vibe OS — STACK

> Overrides on parent substrate `STACK.md`. Inherits everything not explicitly overridden.

## Inherits from parent

`frankxai/Starlight-Intelligence-System/STACK.md` v1.0.0 — the recommended sovereign stack (L0-L6: Claude-primary, Notion+Git+Supabase memory, MCP harness, Vercel/Supabase infra, etc.). Default unless overridden below.

## Vibe OS-specific overrides

### L1 — Models
- **Default kept:** Claude Opus 4.7 for framework design, Sonnet 4.6 for ritual catalog ops.
- **Add:** Local Llama 3.x for biometric reasoning where data must stay air-gapped (interpreting sleep logs, supplement responses).

### L2 — Memory
- **Default kept:** Notion Command Center for intent authority, Git for durable state, Supabase Postgres for runtime.
- **Add:** Local SQLite at `~/.vibe-os/personal.db` for biometric data — never synced to Supabase, never committed to Git, never sent to Notion. Personal data sovereignty over convenience.

### L3 — Agent harness
- **Default kept:** Claude Code for framework work, Anthropic Agent SDK for any deployed `/vibe-state` runtime.
- **Add:** Vibe OS's three vertical voices (architect, ritual-keeper, state-verifier) load alongside the substrate's five canonical voices. See `AGENTS.md`.

### L4 — Infrastructure
- **Override:** No frontend/web infrastructure for v0.5. Vibe OS ships as text artifacts (catalogs, sequences, command outputs). Web surface deferred until first artifact validates demand.

### L5 — Distribution
- **Override:** Distribution via FrankX channels (frankx.ai blog, FrankX newsletter) until Vibe OS earns its own channel. No standalone newsletter, no separate social presence at v0.5.

### L6 — Attestation + audit
- **Default kept:** `/sip-attest` on every shipped artifact.
- **Add:** Hz canon validation (when integration ships) on any Vibe OS artifact that uses Arcanea Hz patterns.

## Tools specific to Vibe OS practice (not infra)

- **Sleep tracking:** Oura Ring, Whoop, or Fitbit (adopter choice). Vibe OS commands accept any export format.
- **Cold exposure:** Tub, plunge, lake, ocean — Vibe OS does not gate by equipment.
- **Breathwork:** No app dependency. Adopters can use Wim Hof Method app or count rounds manually.
- **Meditation:** Dispenza meditations as the default reference; Vibe OS does not bundle them.

## Refresh cadence

Vibe OS stack reviewed quarterly. Biometric tooling evolves fastest; meditation/breathwork tooling rarely changes.

---

**Built on SIP** · Vibe OS STACK v0.5 · MIT
