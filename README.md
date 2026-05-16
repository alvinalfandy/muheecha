# MuHeeCha — Autonomous Crypto & Airdrop Agent

MuHeeCha is a fully autonomous AI agent built on the [Hermes Agent](https://github.com/hermesagent) framework, running on a VPS. Designed for crypto automation, airdrop hunting, and on-chain task execution.

## Features

- 🌐 **Browser Automation** — Powered by Camoufox anti-detect browser for stealth web interaction
- 📬 **Email Verification** — Autonomous Gmail login via TOTP + IMAP for airdrop email verification
- 🔗 **On-Chain Tasks** — Wallet interaction with dry-run simulation and tx hash verification
- 🐦 **Social Automation** — X/Twitter and Discord task execution (follow, retweet, join server)
- 🧠 **Persistent Memory** — Remembers workflows, corrections, and preferences across sessions
- 🔁 **Skill System** — Reusable automation procedures saved after successful task completion

## Stack

| Component | Tech |
|---|---|
| Agent Framework | Hermes Agent |
| Browser | Camoufox (anti-detect, Firefox-based) |
| 2FA | pyotp (TOTP autonomous generation) |
| Model | Xiaomi MiMo / Claude via OpenAI-compatible API |
| Platform | Ubuntu 24.04 on AWS EC2 |
| Messaging | Telegram Bot (command & control) |

## Architecture

```
Telegram (C&C)
     │
     ▼
Hermes Gateway (VPS)
     │
     ├── Browser Engine (Camoufox CDP)
     │     ├── Airdrop form submission
     │     ├── Google/Gmail autonomous login
     │     └── Social task execution
     │
     ├── Terminal Tools
     │     ├── TOTP generation (pyotp)
     │     ├── IMAP email check
     │     └── On-chain CLI tools
     │
     └── Memory & Skills
           ├── Persistent cross-session memory
           └── Reusable skill procedures
```

## Use Cases

### Airdrop Automation
1. Navigate to target airdrop/waitlist URL
2. Auto-detect and fill email field
3. Submit form
4. Check Gmail for verification email (autonomous TOTP login)
5. Click verification link
6. Report founder/waitlist status

### On-Chain Protocol
- Verify contract address + chain ID before execute
- Dry-run simulation before broadcast
- Gas estimation with anomaly alert (>2x normal = stop)
- Explorer verification of tx hash after submit

### Social Tasks
- X/Twitter: follow, retweet, like via cookie-based auth
- Discord: join server, send message via user token

## Setup

```bash
# Clone repo
git clone https://github.com/yourusername/muheecha-agent

# Install dependencies
pip install pyotp --break-system-packages

# Install Camoufox browser server
git clone https://github.com/jo-inc/camofox-browser
cd camofox-browser && npm install && nohup npm start > ~/camofox.log 2>&1 &

# Configure Hermes
cp config/config.example.yaml ~/.hermes/config.yaml
# Edit with your API keys and model endpoint
```

## Configuration

```yaml
# config.yaml (example)
model:
  default: mimo-model-name
  provider: custom
  base_url: https://api.xiaomimimo.com/v1

browser:
  engine: camofox
  camofox:
    managed_persistence: true

memory:
  memory_enabled: true
  user_profile_enabled: true
```

## Results

- ✅ Swoobz waitlist — Founder #4070 registered & verified autonomously
- ✅ Google autonomous login via TOTP (no manual 2FA)
- ✅ Discord credentials configured
- ✅ X/Twitter cookie-based auth

## License

MIT
