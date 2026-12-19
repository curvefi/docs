---
id: fxswap-market-makers
title: FXSwap for Market Makers
sidebar_label: FXSwap for Market Makers
description: How Curve FXSwap pools recenter, and how a market maker can provide liquidity, arbitrage the pool against other venues or fund refuels.
---

An [FXSwap](./understanding-fxswap.md) pool follows a price that forms on other venues, so it depends on traders who move it toward that price. A market maker can take part as a liquidity provider, an arbitrageur or a refuel funder.

## How an FXSwap Pool Recenters

The pool concentrates liquidity around `price_scale`, its internal center price, and records a [pool oracle](/protocol/glossary#pool-oracle) (an EMA of recent trade prices). After swaps and liquidity changes, the pool can move `price_scale` toward the oracle price. It moves only when the oracle has drifted far enough and the move can be paid for.

Recentering costs the pool some of its measured profit. The pool pays first from unlocked [refuels](/protocol/glossary#refuel), then from its normal profit buffer. Refuels do not set the price or force a recenter. [Mechanism and Parameter Design](/developer/amm/fxswap/pools/mechanism) has the contract details.

## Provide Liquidity

Liquidity in an FXSwap pool is full-range and passive: you deposit both tokens, receive an ERC-20 LP token and choose no price range. Your deposit earns trading fees and, if the pool's gauge pays them, incentives.

## Arbitrage the Pool

When the pool's price moves away from the price on other venues, a trade that pushes it back can be profitable after fees. FXSwap's dynamic fee is lower for a swap that helps balance the pool and higher for one that unbalances it. This trading is what keeps the pool's price, and eventually `price_scale`, close to the market.

## Fund Refuels

Anyone can add refuels to an FXSwap pool. They unlock over 7 days by default and are burned first when the pool recenters. The refuel funder gets no claim on them and no guaranteed return. [Understanding FXSwap](./understanding-fxswap.md#refuels) explains the mechanics.

To fund refuels on a schedule, use [Automate FXSwap Refuels](./guides/donation-streamer.md). Executing a due refuel stream pays the caller a small ETH bounty set by the stream's funder.

## PropAMM Pilots

Curve is piloting propAMM pools with market makers, such as a pool on Gnosis.

<!-- TODO: details from Michael K. on the propAMM pilot, the Gnosis pAMM pool and what a market maker can do today -->

## Contact

To discuss market making on Curve, reach the Curve team in [Telegram](https://t.me/curvefi) or [Discord](https://discord.gg/twUngQYz85).
