# Morpheus Provider Guide

Documentation suite for becoming a provider on the Morpheus decentralized AI network -- running GPU inference nodes and earning MOR tokens.

## Documents

| File | Purpose | Audience |
|------|---------|----------|
| `PROVIDER-ECONOMICS.md` | Why run a node: revenue streams, costs, earnings scenarios | Decision-makers evaluating the opportunity |
| `PROVIDER-OVERVIEW.md` | TLDR: what you're building, the stack, the phases | Technical users scoping the work |
| `PROVIDER-SETUP-GUIDE-HARDWARE.md` | Step-by-step walkthrough for own GPU hardware | Builders with physical GPUs |
| `PROVIDER-SETUP-GUIDE-CLOUD.md` | Step-by-step walkthrough for cloud GPU instances | Builders renting cloud compute |
| `PROVIDER-SETUP-PROMPT-HARDWARE.md` | Interactive Claude Code prompt (hardware path) | AI-assisted hardware setup |
| `PROVIDER-SETUP-PROMPT-CLOUD.md` | Interactive Claude Code prompt (cloud path) | AI-assisted cloud setup |

## Architecture

The funnel: Economics sells the vision, Overview scopes the work, Guides walk through it (pick your path), Prompts hold your hand.

Two paths diverge at the guide level: hardware (own GPUs) vs cloud (rented GPUs). Economics and Overview are shared.

## Key Technical Facts

- **Chain:** Base (8453), NOT Arbitrum. Morpheus migrated December 2025.
- **Diamond Contract:** `0x6aBE1d282f72B474E54527D93b979A4f64d3030a` (EIP-2535, one contract with four facets)
- **MOR Token:** `0x7431aDa8a591C955a994a21710752EF9b882b8e3`
- **Same binary:** Providers and consumers run the same proxy-router, different config.
- **Compute emissions:** 3,456 MOR/day to providers, proportional to stake weight.

## PDF Generation

```bash
for f in PROVIDER-ECONOMICS PROVIDER-OVERVIEW PROVIDER-SETUP-GUIDE-HARDWARE PROVIDER-SETUP-GUIDE-CLOUD PROVIDER-SETUP-PROMPT-HARDWARE PROVIDER-SETUP-PROMPT-CLOUD; do
  pandoc "${f}.md" -o "pdf/${f}.pdf" --pdf-engine=weasyprint --css=pdf-style.css
done
```

## Conventions

- No AI attributions in commits, PRs, or documentation
- Contract addresses must match Basescan (Base 8453)
- .env variables must match proxy-router.all.env from upstream repo
- Tone: bullish but honest (Economics), technical and precise (Guides), interactive and supportive (Prompts)
