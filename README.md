# CipherSpread

Automated spread trading for short-horizon crypto prediction markets. Built in Rust.

## Overview

CipherSpread watches paired prediction markets for ETH and BTC over 15-minute windows. It spots mispricings between complementary outcomes and trades when the combined cost of a hedged pair is below its guaranteed settlement value.

## Core Logic

Two linked markets are tracked:
- ETH 15-minute price direction
- BTC 15-minute price direction

Each market has Up and Down tokens. A hedged pair combines one Up and one Down (from different assets). At expiry, exactly one of the two pays out $1.00, so the pair has a known maximum loss and a minimum value floor.

The program buys when:

> Price(Outcome A) + Price(Outcome B) < 1.00

The difference between 1.00 and that sum is locked-in profit after settlement.

## Components

| Module | Purpose |
|--------|---------|
| `api.rs` | Gamma and CLOB API calls |
| `monitor.rs` | Continuous polling of both markets |
| `arbitrage.rs` | Spread detection and sizing |
| `trader.rs` | Order placement (live or simulated) |

## Installation

Rust toolchain required:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Compile:

```bash
cargo build --release
```

## Configuration

On first run a `config.json` is generated. You can override via `--config <path>`.

Example:

```json
{
  "polymarket": {
    "gamma_api_url": "https://gamma-api.polymarket.com",
    "clob_api_url": "https://clob.polymarket.com",
    "ws_url": "wss://clob-ws.polymarket.com",
    "api_key": null
  },
  "trading": {
    "min_profit_threshold": 0.01,
    "max_position_size": 100.0,
    "eth_condition_id": null,
    "btc_condition_id": null,
    "check_interval_ms": 1000
  }
}
```

Relevant fields:
- `min_profit_threshold`: Minimum edge (in dollars) to place a trade
- `max_position_size`: Cap per spread
- `check_interval_ms`: Poll frequency in milliseconds
- `api_key`: Polymarket credentials (needed for live trading)

## Running

**Dry run (no orders):**
```bash
cargo run -- --simulation
```

**Live trading:**
```bash
cargo run -- --no-simulation
```

Flags:
- `--simulation` / `--no-simulation`: Toggle live vs simulated execution
- `--config <path>`: Config path (default `config.json`)

## Pipeline

1. Fetch active ETH and BTC 15-minute markets from Gamma.
2. Pull order book data for Up/Down tokens.
3. Compute cost of each hedged pair (ETH Up + BTC Down, ETH Down + BTC Up).
4. Trigger when cost < 1.00 and profit >= `min_profit_threshold`.
5. Submit buy orders for both legs.

## Caveats

- Runs until interrupted (Ctrl+C).
- Simulation mode logs trades only; no real orders.
- Condition IDs can be discovered automatically if left unset.
- Production mode needs sufficient balance and API access.

## Disclaimer

Do not run this project. This software is provided for educational and informational purposes only. Use at your own risk.
