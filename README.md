# Optimum Signal – Live Latency Guide

A hands-on demonstration of **Optimum Signal's low-latency Hyperliquid market data feed**, featuring live data streaming and latency benchmarking against the public Hyperliquid feed.

This repository helps developers connect to Optimum Signal, stream live market data, and measure the latency difference.

> **Note:** Optimum Signal is a read-only market data feed. It does not execute trades or place orders.

---

## Key Features

| Feature | Description |
|---|---|
| Live Market Data | Real-time Hyperliquid top-of-book and trade updates |
| Latency Benchmark | Compare Optimum Signal against the public feed |
| Regional Endpoints | Connect through multiple geographic regions |
| Easy Integration | Official Go client with ready-to-run commands |

## Prerequisites

- GitHub account (for Codespaces)
- Optimum Signal API key ([Get a $1 trial](https://www.getoptimum.xyz/traders))
- Go 1.27.3 or later

*You can also follow this guide using a regular terminal (PowerShell, VS Code, Cursor, or any other terminal).*

---

## Quick Start

The easiest way to get started is with GitHub Codespaces.

### Step 1. Open Codespaces

Open this repository and launch a GitHub Codespace.

### Step 2. Install the official client

Run the following command in your terminal:

```bash
go install github.com/getoptimum/hyperliquid-feed/cmd/hlfeed@latest
```

Add Go binaries to your PATH (this lasts for the current terminal session):

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

### Step 3. Configure your API key

Create a secure configuration directory and key file:

```bash
mkdir -p ~/.config
install -m 600 /dev/null ~/.config/hlfeed.key
nano ~/.config/hlfeed.key
```

Paste your `ofk_...` API key on a single line.

1. Press Ctrl + O to save.
2. Press Enter to confirm the filename.
3. Press Ctrl + X to exit Nano.

**Important:** Never share your API key or commit it to GitHub.

### Step 4. Run the latency benchmark

Start by testing the Tokyo endpoint:

```bash
hlfeed bench -metro nrt -feed tob -samples 200
```

You can also test other regions:

| Region | Metro Code |
|---|---|
| Tokyo | `nrt` |
| Ohio | `cmh` |
| Washington, D.C. | `iad` |
| London | `lhr` |

(Change nrt to iad, cmh, or lhr depending on which region you want to demo.)

For example, to benchmark from Tokyo:

```bash
hlfeed bench -metro nrt -feed tob -samples 200
```

### Step 5. Stream live market data

Run the following command to receive live BTC and ETH top-of-book updates:

```bash
hlfeed -feed tob -metro nrt -key-file ~/.config/hlfeed.key -symbols BTC,ETH
```

---

## How It Works

The typical workflow looks like this:

1. Connect to Optimum Signal using your API key.
2. Receive low-latency Hyperliquid market data.
3. Run your strategy or trading bot using the incoming data.
4. Send orders through Hyperliquid's normal trading API.

**Optimum Signal provides the market data. Your trading logic handles execution.**

This repository does not include order placement functionality.

---

## $1 Trial Information

You can test Optimum Signal with a 24-hour trial for **$1**.

- The 24-hour period starts when your API key first connects.
- The trial ends no later than 14 days after purchase.
- After a successful connection, the selected subscription price is charged automatically when the trial ends.
- Cancel anytime in the Optimum Console under Billing if you only want to test the feed.

[Start your $1 trial →](https://console.getoptimum.xyz/)

---

## Official Resources

| Resource | Link |
|---|---|
| Optimum Signal | [getoptimum.xyz](https://www.getoptimum.xyz/traders) |
| Documentation | [docs.getoptimum.xyz](https://docs.getoptimum.xyz/traders/) |
| Official Go Client | [GitHub Repository](https://github.com/getoptimum/hyperliquid-feed) |
| Optimum Console | [console.getoptimum.xyz](https://console.getoptimum.xyz/) |

---

## Disclaimer

This is a community-built demonstration repository and is not an official trading product.

Latency measurements depend on network conditions, geographic location, infrastructure and system load. Actual results may vary.

Always verify benchmark results independently and manage your subscription carefully.
