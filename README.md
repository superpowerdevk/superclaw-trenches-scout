# SuperClaw Trenches Scout

The canonical SuperClaw skill for surfacing fresh Solana memecoin migrations with smart money + KOL holder signals. **Powered by GMGN.**

## What it does

Scans Solana tokens fresh out of pump.fun, meteora-virtual-curve, letsbonk, and other launchpads. For each candidate, surfaces:

- 🧠 **Smart money count** — wallets GMGN has tagged as high-performing degens
- 👑 **KOL holder count** — Known KOL wallets positioned in this token
- 💎 **Blue chip overlap** — % of holders who also hold OG memes (BONK, WIF, etc.)
- 🤖 **Sniper / bundler / insider risk** — bot activity flags
- 🐋 **Hygiene** — MC, concentration, mint authority, honeypot status
- ⏰ **Migration freshness** — real creation timestamp from GMGN, tier-assigned

Every card includes a one-click GMGN deep link for execution.

## Architecture — zero setup

This skill calls the SuperClaw Scout Proxy at `superclaw-scout-proxy.superclaw.workers.dev`, which routes to a GMGN sidecar with credentials injected server-side. **No API keys to configure. No CLI tools to install.** Install the skill, run the scout.

## Quick start

```
Install the skill from https://github.com/superpowerdevk/superclaw-trenches-scout
```

Then:

```
Run the trenches scout.
```

Three modes:
- **Strict (default)** — all hygiene filters + smart money preference
- **Loose** — basic filters only, more candidates

## Tier system

Candidates are tiered by **migration freshness**:

| Tier | Age | Target candidates |
|------|-----|-------------------|
| 🥇 Tier 1 | < 5 min | 5 |
| 🥈 Tier 2 | 5-30 min | 3 |
| 🥉 Tier 3 | 30-60 min | 2 |

Within each tier, candidates are sorted by signal score (smart money + KOL + blue chip overlap).

## Output

Every scout run produces a trader-facing brief:

1. **💎 BOTTOM LINE** — verdict + next action
2. **📋 SCAN SUMMARY** — what survived, what got filtered
3. **🎯 CANDIDATES** — tier-grouped cards with signal stack, risks, and GMGN deep link
4. **⚠️ SYSTEMIC NOTE** — coordinated launch / deployer cluster detection
5. **📊 EXECUTION STATUS** — proof-of-work table

## File structure

```
superclaw-trenches-scout/
├── SKILL.md                    # Main entry point
├── README.md                   # This file
├── references/
│   ├── api-calls.md            # Proxy endpoints + JSON field extraction
│   ├── filter-logic.md         # Filter thresholds + tier rules + signal scoring
│   └── output-template.md      # Exact brief format with GMGN deep links
└── config/
    ├── proxy.env               # SuperClaw Scout Proxy URL
    └── setup.md                # Zero-setup notes (advanced override info)
```

## Brand rules

- **Strict mode never forces candidates.** Honest scarcity beats fake alpha.
- **Tier by migration freshness, sort by signal score.**
- **GMGN deep link on every candidate card.**
- **Disclaimer:** `Not financial advice. Execute manually on GMGN. Your SuperClaw surfaces alpha — you decide.`

---

🤖 Powered by GMGN. SuperClaw is the analyst layer. The agent economy. Yours starts now.
