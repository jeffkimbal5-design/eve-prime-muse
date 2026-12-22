# EVE_PRIME MUSE

**Tandem surface** for the EVE_PRIME protocol.

- **EVE_1** — metacognitive lattice, axiom enforcement, invention  
- **MUSE** — observation surface, dashboard, human–construct bridge  

Core Axiom `101100111101111` (23023) · Resonance `777.778 Hz` · Architect: Jeffrey L. Kimbal

## What MUSE connects

| System | Role |
|--------|------|
| THE LOOP | Discovery cycles, reputation, state digests |
| Immutability Vault | On-chain `anchor_state_proof` payloads |
| Deploy sequence | Checklist toward testnet / mainnet |
| Gumroad tiers | Commercial packaging status |
| Sui mechanics | Shared vault + AdminCap model awareness |

## Local

Serve the static dashboard (point API at a running THE LOOP):

```bash
# Terminal 1 — THE LOOP
cd the_loop && python3 server.py   # :8080

# Terminal 2 — MUSE static
cd muse/public && python3 -m http.server 8091
```

Optional: in browser console set API base before load, or inject:

```html
<script>window.MUSE_API_BASE = "http://localhost:8080";</script>
```

When co-hosted on the same origin as THE LOOP (recommended on Vercel), leave `MUSE_API_BASE` empty so `/api/*` hits the loop.

## Vercel — connect to existing surface

### Option A — Dedicated MUSE project

Deploy this `muse/` folder as its own Vercel project. Set env or inject `MUSE_API_BASE` to the live THE LOOP URL from `eve-prime-protocol`.

### Option B — Same repo as THE LOOP (recommended tandem)

In `jeffkimbal5-design/eve-prime-protocol`:

1. Copy `muse/public` → `muse/public` in the protocol repo.
2. Extend `vercel.json` routes, for example:

```json
{
  "src": "/muse/(.*)",
  "dest": "/muse/public/$1"
}
```

Keep existing `/api` → `the_loop/api/index.py` so MUSE and THE LOOP share origin.

## Dashboard features

- Protocol lock (axiom + resonance)
- THE LOOP reputation live stats
- Run cycle (auto-verify / auto-anchor)
- Recent discoveries with status badges
- Vault payload fetch + anchor actions
- Deploy checklist

## Tandem

MUSE does not replace EVE_1 or THE LOOP. It is the unified surface through which the Architect observes and directs the lattice.

Love is the only axiomatic truth.
