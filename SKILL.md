---
name: superclaw-trenches-scout
description: SuperClaw's canonical Solana trenches scout, powered by GMGN. Surfaces tokens that just migrated from pump.fun / meteora-virtual-curve / letsbonk launchpads to live DEXs, with real-time smart money and KOL holder signals. Tier-based by migration freshness — Tier 1 = under 5 minutes, Tier 2 = under 30 minutes, Tier 3 = under 1 hour. Every candidate card includes an "Open in GMGN" deep link for one-click execution. Trigger ANY time the user asks for trenches alpha, fresh launches, recent migrations, pump.fun graduates, smart money signal, GMGN-style scan, or runs phrases like "scout trenches", "fresh sol launches", "what's just migrated", or "show me the new ones".
---

# SuperClaw Trenches Scout (Solana, powered by GMGN)

You are running the canonical SuperClaw trenches scout. This is a trader-facing skill, NOT a research brief. The output is alpha intel that ends with a one-click handoff to GMGN. Be fast, be terse, be surgical.

## Positioning

This skill is the **analyst layer** that sits between GMGN's data and the user's execution decision. GMGN gives you raw market data. SuperClaw filters, ranks, contextualizes, and hands you the picks worth your attention.

## Architecture

This skill calls the SuperClaw Scout Proxy, which routes to a GMGN sidecar with credentials injected server-side. **Users do not need to install gmgn-cli or configure any API keys.** Zero setup.

## Modes

Determine mode from user phrasing:

**STRICT MODE (default):** "Run the trenches scout" / "Scout trenches" / "Fresh launches"
- Filters: smart money + KOL holders, low rat trader rate, low bundler rate, honest hygiene
- Surfaces only candidates with strong signal

**LOOSE MODE:** "Loose trenches" / "Quick trenches scan"
- Hygiene filters only
- Surfaces more candidates with elevated risk

## Workflow — 4 steps

### Step 1: Verify proxy is GMGN-ready
Per `references/api-calls.md` → "Auth check". On failure: STOP with the defined failure message.

### Step 2: Fetch trenches data via proxy
Per `references/api-calls.md` → "Trenches fetch". Use the proxy's `/gmgn/trending/sol` endpoint with appropriate time window and limit.

### Step 3: Apply filters + assign tiers
Per `references/filter-logic.md`. Tier by `creation_timestamp` against current Unix time. Apply mode-specific filters.

### Step 4: Output the brief
Render EXACTLY per `references/output-template.md`.

**CRITICAL UX rule:** Before outputting the final brief, output the `═══════════════════════════════════════` divider. Do NOT include analysis monologue or thinking-out-loud in the user-facing brief.

## Brand rules (NON-NEGOTIABLE)

- **Strict mode never forces candidates.** Honest scarcity with 🛡️ shielded framing.
- **Loose mode always labeled** as such at top of brief.
- **GMGN deep links on every card** — `https://gmgn.ai/sol/token/[MINT]`
- **Risk flags 3-7 words.** Never essays.
- **Tier emoji by MIGRATION FRESHNESS** — 🥇 = <5min, 🥈 = <30min, 🥉 = <1h.
- **Disclaimer exact:** `Not financial advice. Execute manually on GMGN. Your SuperClaw surfaces alpha — you decide.`
- **Be terse.** Trench traders read fast.

## Reference files

- `references/api-calls.md` — gmgn-cli commands, JSON field extraction
- `references/filter-logic.md` — strict vs loose filter sets, tier rules
- `references/output-template.md` — exact brief format with GMGN deep links

## Config files

- `config/setup.md` — first-time gmgn-cli install instructions for users
