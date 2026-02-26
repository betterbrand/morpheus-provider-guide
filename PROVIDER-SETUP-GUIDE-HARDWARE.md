# How to Become a Morpheus Provider -- Hardware Guide

A step-by-step guide for GPU owners building a dedicated rig to serve AI inference on the Morpheus decentralized network.

---

## Introduction

This guide walks you through setting up a Morpheus provider node on your own hardware: a dedicated machine with NVIDIA GPUs, running one or more AI models, connected to the Morpheus P2P network via the proxy-router in provider mode. You earn MOR tokens from two sources -- your share of daily compute emissions (proportional to stake weight) and direct session payments from consumers.

**This is the hardware path.** You're building (or repurposing) a physical machine. If you'd rather skip the hardware and rent cloud GPUs, see `PROVIDER-SETUP-GUIDE-CLOUD.md`.

Everything here targets the production Morpheus network on **Base (chain 8453)**. The Diamond contract, MOR token, and all provider operations live on Base. If you encounter documentation referencing Arbitrum, it's outdated -- the network migrated to Base in December 2025.

**What you'll end up with:**

- A dedicated machine with NVIDIA GPUs running one or more AI models
- The Morpheus proxy-router in provider mode, connected to the P2P network
- On-chain provider registration with staked MOR
- Registered models with active bids (pricing)
- Consumers discovering and opening sessions against your models
- Earnings from both compute emissions and session payments

**Who this is for:** People who own (or want to build) GPU hardware. You're comfortable with Linux, can wire up a multi-GPU rig, and want the best long-term economics -- one-time hardware cost instead of recurring cloud bills.

**What you need before starting:**

- NVIDIA GPU(s) with 24GB+ VRAM (or budget to buy them)
- MOR tokens on Base (for staking)
- ETH on Base (for gas -- fractions of a cent per transaction)
- A place to run the rig 24/7 (home, garage, closet, colo)
- Reliable internet with a path to a public endpoint

---

## Phase 0: Discovery

Before buying parts or downloading anything, answer these questions. They shape your entire build.

### What models will you serve?

This is the most important decision. It determines your hardware requirements, your competitive positioning, and your potential earnings.

> **[DECISION] Model Strategy**
>
> Choose your approach:
>
> - **Popular open-weight models** (Llama 3.3 70B, Qwen3 235B, DeepSeek) -- highest demand, most competition from other providers
> - **Specialized or fine-tuned models** -- less competition, niche demand (coding models, multilingual, uncensored)
> - **Smaller fast models** (7B-14B) -- lower hardware requirements, faster inference, good for high-volume low-latency use cases
> - **Multiple models** -- serve several models from the same rig, diversify your offering
>
> Check what's already on the network: the proxy-router's `/blockchain/models` endpoint lists all registered models. Look for gaps -- models consumers want but few providers serve.

### What GPU(s) do you have or plan to buy?

> **[DECISION] GPU Selection**
>
> | GPU | VRAM | Can Run | New Price | Used Price |
> |-----|------|---------|-----------|------------|
> | RTX 3090 | 24GB | 7B-34B solo, 70B in pairs | $800-1,000 | $600-800 |
> | RTX 3090 x2 | 48GB | 70B comfortably, 120B quantized | $1,600-2,000 | $1,200-1,600 |
> | RTX 4090 | 24GB | 7B-34B solo, 70B tight | $1,800-2,000 | $1,500-1,800 |
> | RTX 4090 x2 | 48GB | 70B comfortably, faster inference | $3,600-4,000 | $3,000-3,600 |
> | A6000 | 48GB | 70B comfortably | $3,500-4,500 | $2,000-3,000 |
>
> **Best value:** Dual RTX 3090 (used). 48GB total VRAM for ~$1,200-1,600. Can run 70B models with tensor parallelism.

### Where will the rig live?

> **[DECISION] Location**
>
> - **Home** -- cheapest, most control, but need to solve the public endpoint problem (port forwarding, CGNAT, reverse proxy)
> - **Colocation** -- you ship your hardware to a datacenter. They provide power, cooling, network, public IP. ~$50-150/month.
> - **Garage/closet** -- fine for 1-2 GPUs. Dual 3090s under load are loud and generate serious heat. Plan for ventilation.

### What's your network situation?

> **[DECISION] Public Endpoint**
>
> Your proxy-router must be reachable from the internet. How will you solve this?
>
> - **Home with static IP** -- port forward through your router to the proxy-router port. Simplest home option.
> - **Home with dynamic IP** -- use DDNS (DuckDNS, no-ip) + port forwarding.
> - **Home behind CGNAT** -- your ISP doesn't give you a public IP. You need a VPN tunnel (WireGuard to a $5/month VPS) or Cloudflare Tunnel.
> - **Colocation** -- already has a public IP. No extra work.
>
> **How to check for CGNAT:** Run `curl ifconfig.me` from your machine. If the IP doesn't match what your router's WAN page shows, you're behind CGNAT.
>
> **[GOTCHA]** CGNAT is common with 5G home internet and some cable ISPs. If you're behind it, port forwarding simply won't work. You'll need a VPN tunnel to a cheap VPS ($5/month) that has a public IP, or use Cloudflare Tunnel.

---

## Phase 1: Build the Rig

### Recommended Starter Build (~$3,000-3,500)

| Component | Spec | Est. Cost | Notes |
|-----------|------|-----------|-------|
| CPU | Intel i7-13700K or AMD Ryzen 7 7700X | $300-400 | GPU does the inference; CPU handles routing |
| GPU | 2x NVIDIA RTX 3090 (24GB each) | $1,400-2,000 | 48GB total VRAM via tensor parallelism |
| RAM | 64GB DDR5 | $150-200 | Model loading and context windows |
| Storage | 2TB NVMe SSD | $100-150 | Models are 20-70GB each |
| PSU | 1200W 80+ Gold | $150-200 | **Critical for dual GPU** |
| Motherboard | ATX with 2x PCIe x16 | $200-300 | Verify GPU spacing for airflow |
| Case | Full tower, good airflow | $80-150 | Dual GPUs generate serious heat |
| Cooling | Tower cooler + case fans | $50-100 | |
| **Total** | | **~$3,000-3,500** | |

> **[GOTCHA]** PSU sizing: Each RTX 3090 draws up to 350W. Two GPUs + CPU + system = 800-900W peak. A 1200W PSU gives you headroom. Under-sizing the PSU causes crashes under load -- the worst possible failure mode for a provider. Don't cheap out here.

> **[GOTCHA]** PCIe slot spacing: Two triple-slot GPUs need room. Verify your motherboard has enough physical space between PCIe x16 slots, or use PCIe riser cables. Poor airflow between GPUs = thermal throttling = slower inference = unhappy consumers.

> **[GOTCHA]** Noise and heat: Dual 3090s under sustained load are loud (~50dB) and generate 600-700W of heat. If this is going in your living space, plan accordingly. A closet needs ventilation. A garage needs to not freeze (GPUs have operating temp ranges).

### OS Installation

Ubuntu 22.04 LTS is recommended.

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install essential tools
sudo apt install -y build-essential git curl wget htop tmux
```

### NVIDIA Drivers + CUDA

```bash
# Install NVIDIA drivers
sudo apt install -y nvidia-driver-545

# Reboot after driver install
sudo reboot

# After reboot, install CUDA toolkit
sudo apt install -y nvidia-cuda-toolkit
```

> **[VERIFY]** Run `nvidia-smi`. You should see:
> - **Both GPUs listed** with 24GB VRAM each
> - Driver version 545+
> - CUDA version 12.0+
>
> If `nvidia-smi` fails or shows only one GPU:
> - **SecureBoot** may be blocking the driver -- disable in BIOS
> - **PCIe slot not seated** -- reseat the GPU, check power cables
> - **PSU insufficient** -- if second GPU causes crashes, your PSU is too small

### Remote Access

```bash
# Install SSH server
sudo apt install -y openssh-server

# Harden: key-only auth
sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart sshd

# Optional: Tailscale for access from anywhere
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

### Firewall

```bash
sudo ufw allow 22/tcp     # SSH
sudo ufw allow 3333/tcp   # Proxy-router (provider port)
sudo ufw enable
```

> **[VERIFY]** Before moving on:
> - Can SSH in from another device (via Tailscale or local network)
> - Both GPUs show in `nvidia-smi` with correct VRAM
> - System is stable after a reboot
> - Firewall is active: `sudo ufw status`

---

## Phase 2: Model Hosting

### Choose Your Inference Engine

> **[DECISION] Inference Engine**
>
> | Engine | Best For | GPU Support | API Compatibility |
> |--------|---------|-------------|-------------------|
> | **llama.cpp** (llama-server) | Consumer GPUs (RTX 3090/4090), GGUF models | CUDA, Metal | OpenAI-compatible |
> | **vLLM** | High throughput, tensor parallelism | CUDA | OpenAI-compatible |
> | **Ollama** | Easiest setup, good for single GPU | CUDA, Metal | OpenAI-compatible |
> | **TGI** (Text Generation Inference) | HuggingFace models, production | CUDA | Custom + OpenAI |
>
> **Recommended for dual RTX 3090:** llama.cpp via `llama-server`. It runs efficiently on consumer GPUs, supports GGUF quantized models, and exposes an OpenAI-compatible API. For tensor parallelism across two GPUs, vLLM is also a strong choice.

### Download a Model

```bash
# Create a models directory
mkdir -p ~/models

# Example: Download Llama 3.3 70B quantized (Q4_K_M, ~40GB)
pip install huggingface-cli
huggingface-cli download TheBloke/Llama-3.3-70B-GGUF llama-3.3-70b.Q4_K_M.gguf \
  --local-dir ~/models
```

**VRAM requirements by model size (GGUF Q4_K_M quantization):**

| Model Size | VRAM Required | Fits On |
|-----------|--------------|---------|
| 7B-14B | 6-10GB | Single RTX 3090 |
| 30B-34B | 20-24GB | Single RTX 3090 (tight) |
| 70B | 38-42GB | Dual RTX 3090 (tensor parallel) |
| 120B-235B | 65-130GB | 4+ consumer GPUs or datacenter GPUs |

> **[GOTCHA]** VRAM sizing is the number one gotcha for new providers. A 70B model quantized to Q4 needs ~40GB VRAM. A single RTX 3090 has 24GB. You need both GPUs with tensor parallelism for 70B models. Don't try to run a model that doesn't fit -- it'll either crash or swap to system RAM and become unusably slow.

### Start the Inference Server

**Using llama.cpp (llama-server):**

```bash
# Build llama.cpp with CUDA support
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j$(nproc)

# Start the server
./build/bin/llama-server \
  --model ~/models/llama-3.3-70b.Q4_K_M.gguf \
  --host 127.0.0.1 \
  --port 8080 \
  --n-gpu-layers 99 \
  --ctx-size 8192 \
  --parallel 4
```

**Key parameters:**
- `--host 127.0.0.1` -- bind to localhost (proxy-router connects locally)
- `--n-gpu-layers 99` -- offload all layers to GPU
- `--ctx-size 8192` -- context window size (higher = more VRAM)
- `--parallel 4` -- handle up to 4 concurrent requests

**Using Ollama (simpler):**

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.3:70b
OLLAMA_HOST=127.0.0.1:11434 ollama serve
```

> **[VERIFY]** Test the inference endpoint:
>
> ```bash
> curl http://127.0.0.1:8080/v1/chat/completions \
>   -H "Content-Type: application/json" \
>   -d '{
>     "model": "llama-3.3-70b",
>     "messages": [{"role": "user", "content": "Hello, what model are you?"}],
>     "max_tokens": 100
>   }'
> ```
>
> You should get a JSON response with the model's reply. If you get an error, fix the inference engine before proceeding.

> **[GOTCHA]** The inference engine MUST be running and responding before you start the proxy-router. The router doesn't start the model for you -- it forwards requests to a running endpoint. If the model isn't up, consumer requests fail and your reputation suffers.

---

## Phase 3: Proxy-Router (Provider Mode)

The proxy-router bridges your inference engine and the Morpheus P2P network. In provider mode, it announces your node, receives session requests from consumers, forwards inference requests to your local model, and handles all blockchain interactions.

### Download the Proxy-Router

```bash
mkdir -p ~/morpheus && cd ~/morpheus

# Download latest release
# Check https://github.com/MorpheusAIs/Morpheus-Lumerin-Node/releases for current version
RELEASE_VERSION="v5.12.0"  # Update to latest
wget "https://github.com/MorpheusAIs/Morpheus-Lumerin-Node/releases/download/${RELEASE_VERSION}/proxy-router-linux-amd64" \
  -O proxy-router

chmod +x proxy-router
```

### Configure the Environment

Create `~/morpheus/.env`:

```bash
# === Wallet ===
WALLET_PRIVATE_KEY=your_private_key_here

# === Blockchain (Base Mainnet) ===
ETH_NODE_CHAIN_ID=8453
ETH_NODE_ADDRESS=https://mainnet.base.org
DIAMOND_CONTRACT_ADDRESS=0x6aBE1d282f72B474E54527D93b979A4f64d3030a
MOR_TOKEN_ADDRESS=0x7431aDa8a591C955a994a21710752EF9b882b8e3

# === Proxy-Router Network ===
PROXY_ADDRESS=0.0.0.0:3333
WEB_ADDRESS=0.0.0.0:8082
WEB_PUBLIC_URL=https://your-public-endpoint:3333

# === Logging ===
LOG_LEVEL=info
LOG_COLOR=true
ENVIRONMENT=production
```

> **[GOTCHA]** `PROXY_ADDRESS` must be `0.0.0.0` (all interfaces), not `127.0.0.1`. Unlike consumer mode, provider mode MUST be reachable from the network.

> **[GOTCHA]** Protect the `.env` file -- it contains your private key:
> ```bash
> chmod 600 ~/morpheus/.env
> ```

### Configure Models

Create `~/morpheus/models-config.json`:

```json
[
  {
    "modelName": "llama-3.3-70b",
    "apiType": "openai",
    "apiUrl": "http://127.0.0.1:8080",
    "concurrentSlots": 4,
    "capacityPolicy": "simple"
  }
]
```

### Start the Proxy-Router

```bash
cd ~/morpheus
./proxy-router
```

> **[VERIFY]** Check health:
> ```bash
> COOKIE_PASS=$(cat ~/morpheus/.cookie | cut -d: -f2)
> curl -s -u "admin:$COOKIE_PASS" http://localhost:8082/healthcheck
> curl -s -u "admin:$COOKIE_PASS" http://localhost:8082/blockchain/balance | jq .
> ```
> You should see your MOR and ETH balances on Base.

### Set Up Your Public Endpoint

This is the hardware-specific challenge. Your proxy-router (port 3333) must be reachable from the internet.

**Option A: Static IP + Port Forward**

If your ISP gives you a static public IP, just forward port 3333 on your router to your machine's local IP. Check your router's admin interface (usually 192.168.1.1).

**Option B: Dynamic IP + DDNS**

If your IP changes periodically:

1. Sign up for DuckDNS (free) or no-ip
2. Configure DDNS client on your machine:
```bash
# DuckDNS example (cron every 5 min)
echo "*/5 * * * * curl -s 'https://www.duckdns.org/update?domains=YOUR_SUBDOMAIN&token=YOUR_TOKEN'" | crontab -
```
3. Port forward 3333 on your router
4. Set `WEB_PUBLIC_URL=http://YOUR_SUBDOMAIN.duckdns.org:3333`

**Option C: Behind CGNAT -- VPN Tunnel (most common home scenario)**

If `curl ifconfig.me` shows a different IP than your router's WAN page, you're behind CGNAT. Port forwarding won't work. Solution: WireGuard tunnel to a cheap VPS.

1. Rent a VPS with a public IP ($5/month -- Hetzner, Vultr, DigitalOcean)
2. Install WireGuard on both the VPS and your rig
3. Set up an nginx reverse proxy on the VPS:

```bash
# On VPS: /etc/nginx/sites-available/morpheus-proxy
server {
    listen 3333;
    location / {
        proxy_pass http://10.0.0.2:3333;  # WireGuard IP of your rig
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

4. Set `WEB_PUBLIC_URL=http://YOUR_VPS_IP:3333`

> **[GOTCHA]** IP protection: Running a provider node from home exposes your home IP to the network. If privacy matters, use a VPS reverse proxy even if you don't need one for CGNAT. The VPS acts as a shield -- consumers see the VPS IP, not yours.

> **[VERIFY]** Test from outside your network (phone hotspot, a friend's machine, or a cloud shell):
> ```bash
> curl http://YOUR_PUBLIC_ENDPOINT:3333
> ```
> You should get a response (even an error page is fine). If you get a timeout, the port isn't reachable.

---

## Phase 4: On-Chain Registration

Now that your inference engine is running and your proxy-router is live, register on-chain. This makes you visible to consumers.

All registration is done through the Swagger API at `http://localhost:8082/swagger/index.html`.

```bash
COOKIE_PASS=$(cat ~/morpheus/.cookie | cut -d: -f2)
```

### Step 1: Approve MOR for the Diamond Contract

```bash
curl -s -u "admin:$COOKIE_PASS" -X POST \
  "http://localhost:8082/blockchain/approve?spender=0x6aBE1d282f72B474E54527D93b979A4f64d3030a&amount=1000000000000000000000"
```

> **[VERIFY]** Check allowance:
> ```bash
> curl -s -u "admin:$COOKIE_PASS" \
>   "http://localhost:8082/blockchain/allowance?spender=0x6aBE1d282f72B474E54527D93b979A4f64d3030a"
> ```

### Step 2: Register as a Provider

Use the Swagger UI to call the provider registration endpoint with your stake amount and public endpoint URL.

> **[GOTCHA]** Minimum stake is enforced by the Diamond contract. If the transaction reverts, check the current minimum in the Morpheus community.

### Step 3: Register Your Model

Use the Swagger UI to register your model. Save the assigned model ID (blockchain hash).

> **[VERIFY]** Your model appears:
> ```bash
> curl -s -u "admin:$COOKIE_PASS" http://localhost:8082/blockchain/models | jq .
> ```

### Step 4: Create a Bid

Set your pricing via Swagger:

| Price Per Second (MOR wei) | Per Hour (MOR) | Per Day (MOR) | Positioning |
|---------------------------|----------------|---------------|-------------|
| 100000000000000 (0.0001) | 0.36 | 8.64 | Budget |
| 500000000000000 (0.0005) | 1.80 | 43.20 | Mid-range |
| 1000000000000000 (0.001) | 3.60 | 86.40 | Premium |

> **[GOTCHA]** Bid pricing is locked per session. Set carefully. Create new bids to change future pricing.

> **[VERIFY]** Your bid is visible:
> ```bash
> curl -s -u "admin:$COOKIE_PASS" \
>   "http://localhost:8082/blockchain/models/0xYOUR_MODEL_ID/bids" | jq .
> ```

### Step 5: Power Multiplier (Optional)

Lock staked MOR for boosted emissions:

| Lock Period | Multiplier |
|------------|-----------|
| 1 year | 2.0x |
| 2 years | 3.5x |
| 3 years | 5.0x |
| 4 years | 6.7x |
| 5 years | 8.5x |
| 6 years | 10.7x |

See `PROVIDER-ECONOMICS.md` for detailed analysis of when multipliers make sense.

---

## Phase 5: Operations

### Systemd Services (Survive Reboots)

**Inference engine:**

```bash
sudo tee /etc/systemd/system/llama-server.service << 'UNIT'
[Unit]
Description=Llama.cpp Inference Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=YOUR_USERNAME
WorkingDirectory=/home/YOUR_USERNAME/llama.cpp
ExecStart=/home/YOUR_USERNAME/llama.cpp/build/bin/llama-server \
  --model /home/YOUR_USERNAME/models/llama-3.3-70b.Q4_K_M.gguf \
  --host 127.0.0.1 \
  --port 8080 \
  --n-gpu-layers 99 \
  --ctx-size 8192 \
  --parallel 4
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
UNIT
```

**Proxy-router:**

```bash
sudo tee /etc/systemd/system/morpheus-provider.service << 'UNIT'
[Unit]
Description=Morpheus Proxy-Router (Provider Mode)
After=network-online.target llama-server.service
Wants=network-online.target
Requires=llama-server.service

[Service]
Type=simple
User=YOUR_USERNAME
WorkingDirectory=/home/YOUR_USERNAME/morpheus
ExecStart=/home/YOUR_USERNAME/morpheus/proxy-router
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
UNIT
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable llama-server morpheus-provider
sudo systemctl start llama-server morpheus-provider
```

> **[GOTCHA]** Start order matters: the inference engine must be ready before the proxy-router accepts sessions. The `Requires=` and `After=` directives help, but don't guarantee the model is *loaded*. If you see early session failures after reboot, add `ExecStartPre=/bin/sleep 30` to the proxy-router service to give the model time to load.

### Hardware Monitoring

```bash
# GPU temperature and utilization
watch -n 5 nvidia-smi

# System temperature (install lm-sensors)
sudo apt install -y lm-sensors
sensors

# Power draw
nvidia-smi --query-gpu=power.draw --format=csv
```

**Thermal targets:**
- GPU < 85C under load (throttling starts at 83-90C depending on model)
- Ambient < 35C in the room/closet
- If temps are high: improve case airflow, add fans, or reduce `--parallel` to lower sustained load

### Monitoring Sessions and Earnings

```bash
COOKIE_PASS=$(cat ~/morpheus/.cookie | cut -d: -f2)

# Active sessions
curl -s -u "admin:$COOKIE_PASS" http://localhost:8082/blockchain/sessions | jq .

# Wallet balance (earnings accumulate here)
curl -s -u "admin:$COOKIE_PASS" http://localhost:8082/blockchain/balance | jq .
```

### Model Updates

1. Download the new model to `~/models/`
2. Stop inference: `sudo systemctl stop llama-server`
3. Update the service file with new model path
4. Restart: `sudo systemctl start llama-server`
5. Verify inference works
6. If it's a new model, register on-chain and create a bid

### Security Hardening Checklist

- [ ] `.env` permissions: `chmod 600`
- [ ] Firewall: only 3333 (proxy) and 22 (SSH)
- [ ] SSH: key-only, password auth disabled
- [ ] Inference engine: bound to 127.0.0.1 only
- [ ] Swagger API (8082): NOT exposed to public internet
- [ ] System updates current
- [ ] Wallet private key backed up offline
- [ ] Physical security: rig is in a locked or restricted space

> **[GOTCHA]** The Swagger API at port 8082 gives full control over your provider node, including wallet operations. Never expose it to the internet. For remote access, tunnel through SSH: `ssh -L 8082:localhost:8082 user@your-rig`.

### Power and Uptime

- **UPS recommended** for home setups. A brief power flicker kills your rig and all active sessions.
- **Auto-restart after power loss**: enable in BIOS (usually "Restore on AC Power Loss" = "Power On")
- **Electricity cost**: Dual 3090s draw 400-700W under load. At $0.12/kWh, that's $35-60/month. Factor this into your ROI.

---

## Reference: Contract Addresses

| Contract | Address | Chain |
|----------|---------|-------|
| Diamond (all operations) | `0x6aBE1d282f72B474E54527D93b979A4f64d3030a` | Base (8453) |
| MOR Token | `0x7431aDa8a591C955a994a21710752EF9b882b8e3` | Base (8453) |

## Reference: Complete .env Template

```bash
WALLET_PRIVATE_KEY=          # Funded with MOR + ETH on Base
ETH_NODE_CHAIN_ID=8453
ETH_NODE_ADDRESS=https://mainnet.base.org
DIAMOND_CONTRACT_ADDRESS=0x6aBE1d282f72B474E54527D93b979A4f64d3030a
MOR_TOKEN_ADDRESS=0x7431aDa8a591C955a994a21710752EF9b882b8e3
PROXY_ADDRESS=0.0.0.0:3333
WEB_ADDRESS=0.0.0.0:8082
WEB_PUBLIC_URL=              # Your externally-reachable proxy URL
LOG_LEVEL=info
LOG_COLOR=true
ENVIRONMENT=production
```

## Reference: Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `nvidia-smi` shows one GPU | SecureBoot, PCIe seat, PSU | Disable SecureBoot, reseat GPU, check PSU |
| Crashes under load | PSU undersized | Upgrade to 1200W+ |
| GPU thermal throttling | Poor airflow | Improve case cooling, reduce parallel slots |
| Proxy-router won't start | Wrong chain ID or unfunded wallet | Set `ETH_NODE_CHAIN_ID=8453`, fund wallet on Base |
| Model endpoint connection refused | Inference engine not running | Start llama-server first |
| Consumers can't connect | Firewall, NAT, or CGNAT | Check UFW, port forwarding, CGNAT status |
| Slow inference | Model too large for VRAM | Use smaller model or add GPU |

## Reference: Consolidated Gotchas

1. **PSU sizing:** 1200W+ for dual RTX 3090. Under-sizing causes load crashes.
2. **PCIe spacing:** Triple-slot GPUs need room. Check motherboard layout.
3. **Noise and heat:** Dual GPUs under load are loud and hot. Plan ventilation.
4. **VRAM sizing:** 70B Q4 needs ~40GB. Don't fit what doesn't fit.
5. **Inference engine first:** Must be running before proxy-router starts.
6. **PROXY_ADDRESS = 0.0.0.0:** Not 127.0.0.1. Must be reachable.
7. **Protect .env:** Contains private key. `chmod 600`, never commit to git.
8. **Swagger API private:** Port 8082 gives full wallet control. SSH tunnel only.
9. **CGNAT blocks port forwarding:** VPN tunnel to a VPS is the fix.
10. **IP exposure:** Use VPS reverse proxy to hide your home IP.
11. **Bid pricing locks per session:** Set carefully.
12. **Base, not Arbitrum:** Chain 8453. Old docs are outdated.
13. **UPS for home rigs:** Power flickers kill sessions.

---

*Targets the Morpheus network on Base mainnet, February 2026. Check MorpheusAIs/Morpheus-Lumerin-Node for the latest proxy-router releases.*
