# How to Become a Morpheus Provider -- Overview

## What You're Building

A machine that serves AI inference on the Morpheus peer-to-peer network, earning MOR tokens from two sources: protocol-level compute emissions (proportional to your stake) and direct session payments from consumers who use your models. Your GPU does the work. The blockchain handles discovery, staking, and payment. You keep the earnings.

## The Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Hardware | GPU rig (NVIDIA RTX 3090/4090, or cloud GPU) | Runs inference workloads |
| Inference Engine | llama.cpp, vLLM, Ollama, or TGI | Serves the AI model on a local endpoint |
| Proxy-Router | Morpheus proxy-router (provider mode) | Connects your node to the P2P network, handles sessions |
| Blockchain | Base (chain 8453), Diamond contract | Provider registration, model registry, session management, payments |
| Network | Public endpoint (reverse proxy, VPN, or datacenter IP) | Consumers reach your node from the internet |

## The Build in Five Phases

**Phase 0 -- Discovery.** Decide what models you'll serve, what hardware you're using, and how your network is set up. Not every provider runs the same stack. The plan adapts to your situation.

**Phase 1 -- Hardware + OS Setup.** Ubuntu on bare metal or cloud GPU instance. NVIDIA drivers and CUDA toolkit installed. PSU sized for your GPU configuration. The rig is stable, cool, and accessible remotely.

**Phase 2 -- Model Hosting.** Download an open-weight model from Hugging Face, configure your inference engine (llama.cpp recommended for consumer GPUs), and start the server. Verify it responds to inference requests on a local endpoint before connecting it to the network.

**Phase 3 -- Proxy-Router (Provider Mode).** Download the Morpheus proxy-router, configure it for provider mode with your wallet key, Diamond contract, and model endpoint. Start it up. The router connects to the Morpheus P2P network and makes your model discoverable by consumers. Public endpoint required -- your node must be reachable from the internet.

**Phase 4 -- On-Chain Registration.** Register as a provider (requires MOR stake), register your model, and create a bid (set your pricing). All done via the proxy-router's Swagger API -- no direct smart contract interaction needed. Once registered, consumers can discover and open sessions with your model.

**Phase 5 -- Operations + Monitoring.** Monitor sessions and earnings. Manage logs. Update models. Reprice bids. Optionally stake with power multipliers for boosted emissions. Security hardening.

## Key Concepts

- **One Diamond contract does everything.** Morpheus uses EIP-2535 (Diamond proxy pattern) -- a single contract at `0x6aBE1d282f72B474E54527D93b979A4f64d3030a` on Base with four facets: ProviderRegistry, ModelRegistry, Marketplace, and SessionRouter. You interact with all of them through the proxy-router's Swagger API.
- **Provider staking is your skin in the game.** You stake MOR to register as a provider. Your stake weight determines your share of compute emissions (3,456 MOR/day). Power multipliers (lock MOR for 1-6 years) boost your effective stake by 2x-10.7x.
- **Model registration is separate from provider registration.** First you register as a provider (stake MOR), then you register models (declare what you're serving), then you create bids (set pricing). Three distinct on-chain operations.
- **Bids set your price per second.** Consumers see your bid when browsing available models. They open a session by staking MOR proportional to `duration x your_price_per_second`. You earn from both the session payment and your share of emissions.
- **Same binary, different config.** Providers and consumers run the same `proxy-router` binary. The difference is configuration: providers need a public endpoint, model hosting, and provider-mode environment variables. Consumers bind to localhost and open sessions against providers.
- **Base (chain 8453), not Arbitrum.** Morpheus migrated from Arbitrum to Base in December 2025. All contracts, tokens, and operations are on Base. If you see Arbitrum references in older documentation, they're outdated.

## What You Need

### Hardware
- **GPU:** NVIDIA with 24GB+ VRAM (RTX 3090 minimum, dual recommended for larger models)
- **CPU:** Modern multi-core (Intel i7/i9 or AMD Ryzen 7/9)
- **RAM:** 64GB recommended
- **Storage:** 2TB+ NVMe SSD (models are large -- 70B model is ~40GB quantized)
- **PSU:** 1200W+ for dual GPU setups
- **Alternative:** Cloud GPU instance (Lambda, Vast.ai, Akash) -- skip hardware, pay monthly

### Tokens
- **MOR:** Stake required for provider registration (check Diamond contract for current minimum)
- **ETH on Base:** For gas (fractions of a cent per transaction on Base L2)

### Network
- **Public endpoint:** Your proxy-router must be reachable from the internet
- **Options:** Static IP + port forwarding, reverse proxy (nginx/Caddy), VPN tunnel, or datacenter/cloud with public IP
- **Bandwidth:** Decent upload -- inference responses are text, not video, so bandwidth requirements are modest

### Software
- **Ubuntu 22.04+ LTS** (recommended; other Linux distros work)
- **NVIDIA drivers + CUDA toolkit**
- **Inference engine** (llama.cpp, vLLM, Ollama, or TGI)
- **Morpheus proxy-router** (from MorpheusAIs/Morpheus-Lumerin-Node releases)
- **An Ethereum wallet** funded with MOR + ETH on Base

## Architecture

```
Consumer                          Provider (you)
+----------------+                +------------------+
| proxy-router   |   P2P network  | proxy-router     |
| (consumer mode)|<-------------->| (provider mode)  |
+-------+--------+                +--------+---------+
        |                                  |
        v                                  v
  Diamond Contract (Base)          +-------+--------+
  0x6aBE1d282f72B474E54...         | Inference Engine|
  - ProviderRegistry facet         | (llama.cpp,     |
  - ModelRegistry facet            |  vLLM, Ollama)  |
  - Marketplace facet              +-------+---------+
  - SessionRouter facet                    |
                                           v
                                   +-------+--------+
                                   | GPU(s)          |
                                   | RTX 3090/4090   |
                                   +-----------------+
```

The consumer's proxy-router discovers your node via the Diamond contract, opens a session (staking MOR), and sends inference requests over the P2P network. Your proxy-router receives the requests, forwards them to your local inference engine, and returns the responses. When the session closes, payment settles on-chain.

## Cost Summary

| Item | Cost | Type |
|------|------|------|
| GPU hardware (dual RTX 3090) | ~$2,500-4,500 | One-time |
| MOR stake | Variable (check contract) | Locked (returned on deregister) |
| ETH for gas (Base) | < $5 | Refillable |
| Electricity | ~$30-80/month | Recurring |
| Internet (if not already covered) | ~$0-50/month | Recurring |
| Cloud GPU (alternative to hardware) | ~$200-500/month | Recurring |

**Total to start (hardware path):** ~$2,500-5,000 one-time + MOR stake + ~$30-130/month ongoing.

## Resources

- **Economics companion:** `PROVIDER-ECONOMICS.md` (revenue streams, power multipliers, earnings scenarios)
- **Setup guide (hardware):** `PROVIDER-SETUP-GUIDE-HARDWARE.md` (own your GPUs, build a rig)
- **Setup guide (cloud):** `PROVIDER-SETUP-GUIDE-CLOUD.md` (rent cloud GPUs, skip the hardware)
- **Interactive setup (hardware):** `PROVIDER-SETUP-PROMPT-HARDWARE.md` (paste into Claude Code)
- **Interactive setup (cloud):** `PROVIDER-SETUP-PROMPT-CLOUD.md` (paste into Claude Code)
