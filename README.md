# Morpheus Provider Guide

![Hero Banner](images/hero-banner.png)

**Run GPU inference. Earn MOR. Power the decentralized AI network.**

This is the complete guide to becoming a provider on the [Morpheus](https://mor.org) decentralized AI network. Providers run AI models on their own hardware or cloud GPUs, serve inference to consumers over a peer-to-peer network, and earn MOR tokens from compute emissions and session payments.

---

## Why Provide?

- **3,456 MOR/day** distributed to providers -- proportional to your stake
- **Session payments** from consumers who use your models
- **Power multipliers** -- lock MOR for 1-6 years for up to 10.7x boosted emissions
- **Early mover advantage** -- fewer providers now means a larger share of emissions
- **Base L2** -- gas costs are fractions of a cent

Read the full analysis: **[Provider Economics](PROVIDER-ECONOMICS.md)**

---

## The Documents

### Shared (read these first)

| Document | What It Covers |
|----------|---------------|
| [**Provider Economics**](PROVIDER-ECONOMICS.md) | Revenue streams, costs, earnings scenarios, risks, power multipliers |
| [**Provider Overview**](PROVIDER-OVERVIEW.md) | What you're building, the stack, five build phases, key concepts |

### Pick Your Path

![Hardware Path](images/hardware-path.png)

#### Own Hardware

You have (or want to build) a GPU rig. Best long-term economics -- one-time hardware cost instead of recurring cloud bills.

| Document | What It Covers |
|----------|---------------|
| [**Hardware Setup Guide**](PROVIDER-SETUP-GUIDE-HARDWARE.md) | Rig building, Ubuntu + CUDA, home networking, CGNAT solutions |
| [**Hardware Claude Prompt**](PROVIDER-SETUP-PROMPT-HARDWARE.md) | Paste into Claude Code for interactive guided setup |

**Recommended build:** Dual RTX 3090 + Intel i7, ~$3,000-3,500. Runs 70B models.

---

![Cloud Path](images/cloud-path.png)

#### Cloud GPU

Skip the hardware. Rent GPU instances from Lambda, Vast.ai, RunPod, or Akash. Start in minutes.

| Document | What It Covers |
|----------|---------------|
| [**Cloud Setup Guide**](PROVIDER-SETUP-GUIDE-CLOUD.md) | Provider selection, instance setup, cost monitoring, scaling |
| [**Cloud Claude Prompt**](PROVIDER-SETUP-PROMPT-CLOUD.md) | Paste into Claude Code for interactive guided setup |

**Starting cost:** RTX 3090 on Vast.ai from ~$0.30/hr ($216/month).

---

## Quick Start

1. **Read** [Provider Economics](PROVIDER-ECONOMICS.md) to decide if this is for you
2. **Skim** [Provider Overview](PROVIDER-OVERVIEW.md) to understand the stack
3. **Pick your path** -- [Hardware Guide](PROVIDER-SETUP-GUIDE-HARDWARE.md) or [Cloud Guide](PROVIDER-SETUP-GUIDE-CLOUD.md)
4. **Or paste a prompt** into Claude Code and let AI walk you through it

## What You Need

| Requirement | Details |
|-------------|---------|
| GPU | NVIDIA with 24GB+ VRAM (RTX 3090 minimum) |
| MOR tokens | Staked for provider registration (on Base) |
| ETH on Base | For gas (< $5, fractions of a cent per tx) |
| Public endpoint | Consumers must reach your node from the internet |
| Linux | Ubuntu 22.04 LTS recommended |

## Key Technical Facts

| | |
|---|---|
| **Chain** | Base (8453) -- NOT Arbitrum |
| **Diamond Contract** | `0x6aBE1d282f72B474E54527D93b979A4f64d3030a` |
| **MOR Token** | `0x7431aDa8a591C955a994a21710752EF9b882b8e3` |
| **Architecture** | EIP-2535 Diamond proxy -- one contract, four facets |
| **Compute Emissions** | 3,456 MOR/day to providers |

## PDFs

Printable versions of all documents are in the [`pdf/`](pdf/) directory.

## License

This documentation is provided as-is for the Morpheus community. The Morpheus network, smart contracts, and proxy-router are maintained by [MorpheusAIs](https://github.com/MorpheusAIs).
