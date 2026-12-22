# Optimum-Signal

# Optimum Signal – Live Latency Demo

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
