# Optimum-Signal – Live Latency Demo

This repository shows how to connect to **Optimum Signal** and measure its latency advantage on Hyperliquid.

Optimum Signal is a low-latency market data feed (powered by RLNC) that delivers Hyperliquid data ahead of the public API. This repo focuses on the **Top of Book & Trades** feed and includes ready-to-run commands you can execute in GitHub Codespaces.

> **Note:** Signal is a **read-only data feed**. It does not place trades. You still trade on Hyperliquid using your own wallet/API. The feed simply gives you market data faster so your strategy or bot can react sooner.

---

## What you will see

- Live top-of-book and trade updates from Hyperliquid
- A built-in benchmark that compares Optimum Signal vs the public Hyperliquid feed
- Median lead time (typically ~90–110 ms depending on region)

---

## Prerequisites

- GitHub account (for Codespaces)
- An Optimum Signal API key (24-hour trial available for $1 at [getoptimum.xyz/traders](https://www.getoptimum.xyz/traders))
- Go 1.21+ (Codespaces can install it automatically)

---

## Quick Start (Recommended – Codespaces)

1. Open this repo in **GitHub Codespaces**.
2. In the Codespaces terminal, run the following commands one by one.

### 1. Install the official client
```bash
go install github.com/getoptimum/hyperliquid-feed/cmd/hlfeed@latest
export PATH="$PATH:$(go env GOPATH)/bin"

2. Save your API key
bash
mkdir -p ~/.config
install -m 600 /dev/null ~/.config/optimum-feed.key
nano ~/.config/optimum-feed.key
Paste your ofk_... key on a single line, save, and exit.

3. Run the latency benchmark (best for demo)
bash
# Washington D.C. region
hlfeed bench -metro iad -feed tob -samples 200

# Other regions:
# Tokyo:        -metro nrt
# Ohio:         -metro cmh
# London:       -metro lhr
4. Stream live top-of-book (optional)
bash
hlfeed -feed tob -metro nrt -key-file ~/.config/optimum-feed.key -symbols BTC,ETH
Metro Codes
Code	Location
nrt	Tokyo
cmh	Ohio
iad	Washington, D.C.
lhr	London
Choose the metro closest to your Codespace or target users.

Using the data for trading
Signal only delivers market data. To actually trade on Hyperliquid you still need:

A Hyperliquid account / wallet
Your own trading logic or bot
Hyperliquid’s official trading API or their web/app interface
Typical flow:

Use Optimum Signal for the fastest market data
Run your strategy / bot using that data
Send orders through Hyperliquid’s normal API
This repo does not include order placement code (by design).

Important Trial Notes
The $1 card trial lasts 24 hours from the moment your key first connects.
After 24 hours it automatically switches to the full daily rate unless you cancel.
Cancel anytime under Billing in the Optimum Console if you only want the $1 test.
Never share your API key publicly.
Official Links
Optimum Signal: https://www.getoptimum.xyz/traders
Documentation: https://docs.getoptimum.xyz/traders/
Client source: https://github.com/getoptimum/hyperliquid-feed
Disclaimer
This is a community demo repo. Performance numbers depend on network conditions, Codespace location, and load. Always verify results yourself and manage your trial/subscription carefully.


