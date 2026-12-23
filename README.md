# Automated Market-Making Bot (Optiver Optibook)

Python-based automated trading algorithm built for **Optibook**, **Optiver's** simulated trading exchange, targeting the cointegrated stock pair **`ASML` and `ASML_DUAL`**.

## Strategy Overview
The algorithm combines two execution engines with active risk controls:
- **Active Trading (Pairs Arbitrage):** Monitors both order books in real time; when the best bid on one stock exceeds the best ask on the other, it executes immediate buy/sell legs using **IOC (Immediate-or-Cancel)** orders to avoid leaving unfilled orders resting in the book.
- **Passive Trading (Market Making):** Places tiered bid and ask quotes on `ASML_DUAL` at varying distances from the mid-price—smaller, higher-fill-probability quotes near the mid, and larger, higher-payoff quotes further out.
- **Risk Management:** Uses a **position balancer** to enforce inventory limits and aggressively unwind excess exposure to stay market-neutral, alongside multi-level pricing to balance fill safety with spread capture.

## Results
- Ran continuously for a **1-hour live simulation** with no runtime errors.
- Generated **$8,000+ in simulated PnL** while managing inventory exposure during market volatility.

## Tech Stack
- Python, Optibook (Optiver Simulated Exchange)

## Note
Originally developed as a quantitative trading project at UNSW (`MATH2991`) using Optiver's Optibook platform. Course-provided boilerplate and identifying metadata have been removed.