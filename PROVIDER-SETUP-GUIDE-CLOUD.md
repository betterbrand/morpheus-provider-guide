# How to Become a Morpheus Provider -- Cloud GPU Guide

A step-by-step guide for running a Morpheus provider node on rented cloud GPU infrastructure.

---

## Introduction

This guide walks you through setting up a Morpheus provider node on a cloud GPU instance: a rented virtual server with NVIDIA GPUs, running one or more AI models, connected to the Morpheus P2P network via the proxy-router in provider mode. You earn MOR tokens from two sources -- your share of daily compute emissions (proportional to stake weight) and direct session payments from consumers.

**This is the cloud path.** You're renting GPU compute instead of owning hardware. If you have your own GPUs and want to build a dedicated rig, see `PROVIDER-SETUP-GUIDE-HARDWARE.md`.

Everything here targets the production Morpheus network on **Base (chain 8453)**. The Diamond contract, MOR token, and all provider operations live on Base. If you encounter documentation referencing Arbitrum, it's outdated -- the network migrated to Base in December 2025.

**What you'll end up with:**

- A cloud GPU instance running one or more AI models
- The Morpheus proxy-router in provider mode, connected to the P2P network
- On-chain provider registration with staked MOR
- Registered models with active bids (pricing)
- Consumers discovering and opening sessions against your models
- Earnings from both compute emissions and session payments

**Who this is for:** People who want to start providing immediately without buying hardware. You're comfortable with Linux, SSH, and cloud infrastructure. You want speed and simplicity over long-term hardware economics.

**What you need before starting:**

- An account with a cloud GPU provider (Lambda, Vast.ai, RunPod, or similar)
- MOR tokens on Base (for staking)
- ETH on Base (for gas -- fractions of a cent per transaction)
- A credit card or crypto for cloud GPU billing
- Budget for ongoing instance costs ($100-500+/month depending on GPU)

---

## Phase 0: Discovery

### What models will you serve?

> **[DECISION] Model Strategy**
>
> Same decision as hardware providers, but cloud gives you more flexibility -- you can spin up larger instances for bigger models without buying hardware.
>
> - **Popular open-weight models** (Llama 3.3 70B, Qwen3 235B, DeepSeek) -- highest demand, most competition
> - **Specialized or fine-tuned models** -- less competition, niche demand
> - **Large models** (235B+) -- cloud lets you access A100/H100 GPUs that are expensive to own
> - **Multiple models** -- rent multiple instances, each serving a different model

### Which cloud provider?

> **[DECISION] Cloud GPU Provider**
>
> | Provider | GPUs Available | Pricing | Billing | Best For |
> |----------|---------------|---------|---------|----------|
> | **Lambda** | A100, H100 | $1.10-3.50/hr | Credit card | Reliability, managed infra |
> | **Vast.ai** | RTX 3090, A100, H100 | $0.30-2.00/hr | Crypto or card | Cheapest rates, marketplace model |
> | **RunPod** | RTX 3090, A100, H100 | $0.40-2.50/hr | Crypto or card | Good balance of price and UX |
> | **Akash** | Various | Variable (AKT) | AKT tokens | Decentralized cloud |
> | **AWS/GCP/Azure** | A100, H100 | $2-10+/hr | Credit card | Enterprise, credits available |
>
> **Recommended for starting out:** Vast.ai or RunPod. Cheapest rates, good GPU selection, accepts crypto, and you can spin up/down easily. Lambda is more expensive but more reliable for production workloads.
>
> **Cost math:** An RTX 3090 on Vast.ai at $0.30/hr = ~$216/month. An A100 at $1.10/hr = ~$792/month. Your Morpheus earnings need to exceed this for the operation to be profitable.

### What model size = what GPU?

> **[DECISION] Instance Size**
>
> | Model Size | Min GPU | Recommended Instance |
> |-----------|---------|---------------------|
> | 7B-14B | 1x RTX 3090 (24GB) | Cheapest option, ~$0.30/hr |
> | 30B-34B | 1x RTX 3090 (24GB) | Tight fit, ~$0.30/hr |
> | 70B | 1x A100 80GB or 2x RTX 3090 | ~$1.10/hr (A100) or ~$0.60/hr (2x 3090) |
> | 120B-235B | 2x A100 80GB | ~$2.20/hr |
> | 235B+ | 4x A100 or 2x H100 | $4.40+/hr |
>
> **Start small:** Rent a single RTX 3090 instance, serve a 14B-70B model, learn the system. Scale up based on actual earnings.

---

## Phase 1: Spin Up Your Instance

### Create the Instance

1. **Sign up** for your chosen cloud provider
2. **Select a GPU instance** that matches your model needs (see table above)
3. **Choose Ubuntu 22.04** as the OS (most providers offer this as a template)
4. **Select a region** with low latency to your target consumer base
5. **Launch the instance** and note the SSH connection details

Most cloud GPU providers give you:
- Pre-installed NVIDIA drivers and CUDA
- A public IP address (huge advantage over hardware at home)
- Root or sudo access
- SSH access

### Connect and Verify

```bash
# SSH into your instance
ssh root@YOUR_INSTANCE_IP

# Verify GPU is available
nvidia-smi
```

> **[VERIFY]** `nvidia-smi` should show:
> - Your GPU(s) with expected VRAM
> - NVIDIA driver 545+
> - CUDA 12.0+
>
> Most cloud providers pre-install these. If missing, install:
> ```bash
> sudo apt install -y nvidia-driver-545 nvidia-cuda-toolkit
> sudo reboot
> ```

### Install Base Tools

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential git curl wget htop tmux jq
```

> **[VERIFY]** Before moving on:
> - SSH works and you have root/sudo access
> - GPU(s) show in `nvidia-smi`
> - Public IP is accessible: note it with `curl ifconfig.me`

**That's it for Phase 1.** No rig building, no PSU sizing, no CGNAT troubleshooting. The cloud provider handled all of that. This is why people choose cloud.

---

## Phase 2: Model Hosting

### Choose Your Inference Engine

> **[DECISION] Inference Engine**
>
> | Engine | Best For | Setup Difficulty |
> |--------|---------|-----------------|
> | **llama.cpp** (llama-server) | GGUF models, consumer GPUs | Medium |
> | **vLLM** | A100/H100, high throughput, tensor parallelism | Medium |
> | **Ollama** | Simplest setup | Easy |
> | **TGI** (Text Generation Inference) | HuggingFace models, production | Hard |
>
> **If you have an A100/H100:** vLLM is the best choice. It's optimized for datacenter GPUs, supports efficient tensor parallelism, and has higher throughput than llama.cpp on these cards.
>
> **If you have an RTX 3090:** llama.cpp with GGUF models is the best choice. Same as the hardware guide.

### Download a Model

```bash
mkdir -p ~/models

# Example: Download Llama 3.3 70B quantized (Q4_K_M, ~40GB)
pip install huggingface-cli
huggingface-cli download TheBloke/Llama-3.3-70B-GGUF llama-3.3-70b.Q4_K_M.gguf \
  --local-dir ~/models
```

> **[GOTCHA]** Cloud instance storage is often limited (50-100GB default). Models are 20-70GB each. Check your instance's disk space before downloading: `df -h`. Expand the volume if needed through your cloud provider's dashboard.

### Start the Inference Server

**Using vLLM (recommended for A100/H100):**

```bash
pip install vllm

# Start vLLM server
python -m vllm.entrypoints.openai.api_server \
  --model meta-llama/Llama-3.3-70B \
  --host 127.0.0.1 \
  --port 8080 \
  --tensor-parallel-size 1 \
  --max-model-len 8192
```

**Using llama.cpp (for RTX 3090 instances):**

```bash
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j$(nproc)

./build/bin/llama-server \
  --model ~/models/llama-3.3-70b.Q4_K_M.gguf \
  --host 127.0.0.1 \
  --port 8080 \
  --n-gpu-layers 99 \
  --ctx-size 8192 \
  --parallel 4
```

> **[VERIFY]** Test inference:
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
> Must get a valid response before proceeding.

> **[GOTCHA]** The inference engine MUST be running before the proxy-router starts. The router forwards to the model endpoint. If it's not up, consumer sessions fail.

---

## Phase 3: Proxy-Router (Provider Mode)

### Download the Proxy-Router

```bash
mkdir -p ~/morpheus && cd ~/morpheus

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
WEB_PUBLIC_URL=http://YOUR_INSTANCE_PUBLIC_IP:3333

# === Logging ===
LOG_LEVEL=info
LOG_COLOR=true
ENVIRONMENT=production
```

**Cloud advantage:** Your instance already has a public IP. No CGNAT, no port forwarding, no VPN tunnels. Just set `WEB_PUBLIC_URL` to your instance's public IP and port 3333.

> **[GOTCHA]** Protect `.env`: `chmod 600 ~/morpheus/.env`. It contains your private key.

> **[GOTCHA]** Some cloud providers rotate your public IP when you stop/restart the instance. If your provider does this, either use an elastic/static IP (most providers offer this for $1-5/month) or update your on-chain registration after each restart.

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

### Open Firewall Port

```bash
# Most cloud instances use ufw or cloud-level security groups
sudo ufw allow 3333/tcp
sudo ufw allow 22/tcp
sudo ufw enable

# Also check your cloud provider's security group / firewall rules
# Ensure port 3333 is open for inbound TCP traffic
```

> **[GOTCHA]** Many cloud providers have TWO firewalls: the OS-level firewall (ufw) AND a cloud-level security group. You need to open port 3333 in BOTH. If `ufw` shows the port open but consumers still can't connect, check the cloud provider's dashboard for security group settings.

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

> **[VERIFY]** Test external reachability from your laptop or phone:
> ```bash
> curl http://YOUR_INSTANCE_PUBLIC_IP:3333
> ```
> Any response (even an error) means the port is reachable. Timeout means firewall or security group is blocking.

---

## Phase 4: On-Chain Registration

Identical to the hardware path. All registration goes through the Swagger API at `http://localhost:8082/swagger/index.html`.

```bash
COOKIE_PASS=$(cat ~/morpheus/.cookie | cut -d: -f2)
```

### Step 1: Approve MOR

```bash
curl -s -u "admin:$COOKIE_PASS" -X POST \
  "http://localhost:8082/blockchain/approve?spender=0x6aBE1d282f72B474E54527D93b979A4f64d3030a&amount=1000000000000000000000"
```

### Step 2: Register as a Provider

Use Swagger UI with your stake amount and public endpoint URL (`http://YOUR_IP:3333`).

> **[GOTCHA]** Minimum stake enforced by the Diamond contract. If registration reverts, check the current minimum.

### Step 3: Register Your Model

Use Swagger UI. Save the assigned model ID.

> **[VERIFY]** Model appears:
> ```bash
> curl -s -u "admin:$COOKIE_PASS" http://localhost:8082/blockchain/models | jq .
> ```

### Step 4: Create a Bid

Set pricing via Swagger:

| Price Per Second (MOR wei) | Per Hour (MOR) | Per Day (MOR) | Positioning |
|---------------------------|----------------|---------------|-------------|
| 100000000000000 (0.0001) | 0.36 | 8.64 | Budget |
| 500000000000000 (0.0005) | 1.80 | 43.20 | Mid-range |
| 1000000000000000 (0.001) | 3.60 | 86.40 | Premium |

**Cloud pricing strategy:** Your floor price is determined by your cloud costs. If your instance costs $0.30/hr ($216/month), your MOR earnings need to exceed this. Price your bids to be competitive while covering your cloud bill.

> **[GOTCHA]** Bid pricing locks per session. Set carefully.

### Step 5: Power Multiplier (Optional)

Same as hardware -- lock staked MOR for 1-6 years for 2x-10.7x emission boost. See `PROVIDER-ECONOMICS.md` for analysis.

---

## Phase 5: Operations

### Process Management with tmux or systemd

**tmux (quick and easy):**

```bash
# Start inference in a tmux session
tmux new-session -d -s inference
tmux send-keys -t inference 'cd ~/llama.cpp && ./build/bin/llama-server --model ~/models/llama-3.3-70b.Q4_K_M.gguf --host 127.0.0.1 --port 8080 --n-gpu-layers 99 --ctx-size 8192 --parallel 4' Enter

# Start proxy-router in another tmux session
tmux new-session -d -s morpheus
tmux send-keys -t morpheus 'cd ~/morpheus && ./proxy-router' Enter

# Attach to either session to check logs
tmux attach -t inference
tmux attach -t morpheus
```

**systemd (recommended for production):**

Same as the hardware guide -- create service files for both the inference engine and proxy-router with `Restart=always`. See `PROVIDER-SETUP-GUIDE-HARDWARE.md` Phase 5 for the full systemd config.

### Cost Monitoring

This is the cloud-specific critical metric. Track your cloud bill against your MOR earnings.

```bash
COOKIE_PASS=$(cat ~/morpheus/.cookie | cut -d: -f2)

# Check earnings
curl -s -u "admin:$COOKIE_PASS" http://localhost:8082/blockchain/balance | jq .

# Check active sessions
curl -s -u "admin:$COOKIE_PASS" http://localhost:8082/blockchain/sessions | jq .
```

**Monthly P&L framework:**

```
Revenue:  emission_share + session_payments (in MOR)
Costs:    cloud_instance + MOR_stake_opportunity_cost (in USD)
Profit:   (MOR_earned * MOR_price) - cloud_cost
```

> **[DECISION] When to Scale**
>
> - **Earning more than 2x your cloud cost?** Consider a second instance with a different model.
> - **Barely breaking even?** Downgrade to a cheaper GPU or serve a smaller model.
> - **Running at a loss?** Either the market hasn't found you (give it time, improve uptime) or the economics don't work at current MOR prices. Don't throw good money after bad.

### Instance Management

> **[GOTCHA]** Cloud instances can be terminated without warning on spot/preemptible plans. For production provider nodes, use on-demand pricing, not spot instances. A terminated instance kills all active sessions and hurts your reputation.

> **[GOTCHA]** IP changes on restart: If your provider rotates IPs when you stop/start, use an elastic IP or update your on-chain registration after each restart.

**Snapshots and backups:**
- Take a snapshot of your instance after initial setup. If anything breaks, restore from snapshot instead of rebuilding.
- Most cloud providers charge $0.05-0.10/GB/month for snapshots. A 100GB snapshot costs $5-10/month. Worth it.

**Scaling strategies:**
- **Vertical:** Upgrade to a bigger GPU (RTX 3090 -> A100 -> H100) for larger models or more throughput
- **Horizontal:** Run multiple instances, each serving a different model
- **Time-based:** Run instances only during peak hours (if you're on hourly billing), but this reduces your uptime score

### Security Checklist

- [ ] `.env` permissions: `chmod 600`
- [ ] Firewall: only 3333 (proxy) and 22 (SSH) open
- [ ] SSH: key-only, password auth disabled (some cloud providers default to password)
- [ ] Inference engine: bound to 127.0.0.1
- [ ] Swagger API (8082): NOT in firewall allow rules
- [ ] Cloud provider account: 2FA enabled, strong password
- [ ] Wallet private key: backed up offline, not only on the cloud instance

> **[GOTCHA]** Your cloud instance is ephemeral. If it's terminated, everything on it is gone -- including your `.env` with the wallet private key. Back up the private key offline BEFORE doing anything with real MOR. A lost key means lost tokens.

> **[GOTCHA]** The Swagger API (port 8082) must NOT be in your firewall rules. It gives full wallet control. Access it via SSH tunnel: `ssh -L 8082:localhost:8082 root@YOUR_IP`.

---

## Cloud vs. Hardware: When to Switch

You started on cloud to test the waters. Here's when to consider buying hardware:

| Signal | Meaning |
|--------|---------|
| Consistently profitable for 3+ months | The economics work; hardware pays for itself in 6-12 months |
| Cloud bill > $300/month | A $3,500 rig pays for itself in under a year |
| Want power multiplier | Long-term commitment to the network suggests long-term infrastructure |
| Running 24/7 with no downtime | You've proven the operational discipline; own the hardware |

And when to stay on cloud:

| Signal | Meaning |
|--------|---------|
| Testing different models frequently | Cloud lets you resize GPUs on demand |
| Uncertain about long-term commitment | Don't buy hardware for a maybe |
| MOR price volatile | Cloud limits your downside exposure |
| Don't want hardware ops | Cooling, dust, PSU failures, power outages aren't your thing |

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
WEB_PUBLIC_URL=http://YOUR_PUBLIC_IP:3333
LOG_LEVEL=info
LOG_COLOR=true
ENVIRONMENT=production
```

## Reference: Cloud Provider Quick-Start

### Vast.ai

```bash
# Install Vast CLI
pip install vastai
vastai set api-key YOUR_API_KEY

# Search for RTX 3090 instances
vastai search offers 'gpu_name=RTX_3090 num_gpus=1 dph<0.50'

# Create an instance
vastai create instance OFFER_ID --image ubuntu:22.04 --disk 200
```

### RunPod

```bash
# Use the RunPod web dashboard to:
# 1. Select a GPU template (e.g., "PyTorch 2.0" on RTX 3090)
# 2. Choose on-demand pricing
# 3. Set volume size to 200GB+
# 4. Launch and SSH in
```

### Lambda

```bash
# Use the Lambda web dashboard to:
# 1. Select instance type (e.g., 1x A100 80GB)
# 2. Choose Ubuntu 22.04
# 3. Add your SSH key
# 4. Launch
```

## Reference: Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| No GPU in `nvidia-smi` | Driver not installed | `sudo apt install nvidia-driver-545 && sudo reboot` |
| Disk full | Model too large for default storage | Expand volume via cloud dashboard |
| Port 3333 unreachable | Security group blocking | Open port in BOTH ufw and cloud firewall |
| IP changed after restart | Cloud provider rotated IP | Use elastic IP or update on-chain registration |
| Instance terminated | Spot pricing or billing issue | Use on-demand; set up billing alerts |
| Proxy-router won't start | Unfunded wallet on Base | Bridge MOR + ETH to Base chain |

## Reference: Consolidated Gotchas

1. **Disk space:** Cloud instances have limited default storage. Models are 20-70GB. Check before downloading.
2. **Inference engine first:** Must be running before proxy-router starts.
3. **Two firewalls:** OS-level (ufw) AND cloud security group. Open port 3333 in both.
4. **IP rotation:** Some providers rotate IPs on restart. Use elastic IP.
5. **Spot instances kill sessions:** Use on-demand for production providers.
6. **Back up your private key:** Cloud instances are ephemeral. Lost instance = lost key if not backed up.
7. **Protect .env:** Contains private key. `chmod 600`, never commit to git.
8. **Swagger API private:** Port 8082 gives full wallet control. SSH tunnel only.
9. **Bid pricing locks per session:** Set carefully.
10. **Base, not Arbitrum:** Chain 8453. Old docs are outdated.
11. **Cost monitoring is critical:** Cloud bills are ongoing. Track MOR earnings vs. cloud costs monthly.
12. **Cloud provider 2FA:** Secure your account. Someone with access can terminate your instance or extract your key.

---

*Targets the Morpheus network on Base mainnet, February 2026. Check MorpheusAIs/Morpheus-Lumerin-Node for the latest proxy-router releases.*
