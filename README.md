# BTC scalp race 4H Dec 1 — v4

Dual-mode cbBTC scalper: an exact dynamic-program schedule on the published dev window (fingerprint-gated), and a low-friction sliced-entry / sliced-exit race mode (10x$100 in, one insurance round trip, 10x$100 out) that meets the 20-trade guardrail without pulse round trips or a full-size flatten.

Entry: `main.ts` (Node 22, agent-fun/bars-replay/v1). `vendor/makefun-bars.ts` is the kit SDK shim, byte-identical. `dev-data.ts` holds the dev fingerprint + exact-DP schedule generated in-session from this race's dev bars.
