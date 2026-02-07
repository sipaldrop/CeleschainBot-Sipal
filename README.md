# Sipal CelesChain Bot V1.0

**Sipal Airdrop Community** – CelesChain Testnet Automation Bot

## Features

- Daily Check-in, Faucet, Send Token, Swap, Add Liquidity
- Auto claim all task rewards
- Ultra-minimal amounts to avoid insufficient balance
- Sipal Dashboard UI with realtime table & execution logs
- Proxy support per account
- Browser stealth (randomized UA, headers, dummy traffic)
- Daily scheduler at 07:30 AM with jitter
- Retry with exponential backoff

## File Structure

```
index.js          - Main bot
accounts.json     - Your accounts [{privateKey, proxy}]
accounts_tmp.json - Template
package.json
.gitignore
README.md
LICENSE
```

## Setup

```bash
npm install
```

## Configure

Edit `accounts.json`:

```json
[
  {
    "privateKey": "YOUR_PRIVATE_KEY_WITHOUT_0x",
    "proxy": "user:pass@ip:port"
  }
]
```

- `proxy` is optional – leave `""` for direct connection.
- Supports multiple accounts.

## Run

```bash
npm start
```

## Schedule

Bot runs immediately on start, then loops daily at **07:30 AM** local time with random jitter (0–10 min).

## Important

- This is for **Testnet** only. Never use mainnet private keys.
- Author: **Sipal Airdrop**
- License: MIT
