---
id: why-curve
title: Why Build on Curve
sidebar_label: Why Curve
description: Curve is a permissionless DEX and lending protocol owned by the Curve DAO. Issuers, DeFi protocols and chains deploy liquidity pools, Llamalend lending markets and gauges on it. Opening a market to borrowers and CRV emissions for a gauge need a Curve DAO vote.
---

import ChainPresence from '@site/src/components/ChainPresence'

Curve is a decentralized exchange (DEX) and lending protocol owned by the [Curve DAO](/user/dao/overview). Anyone can deploy a liquidity pool, a [Llamalend](./lending/launch-isolated-lending-market.md) lending market or a [gauge](/protocol/glossary#gauge) (the contract that pays incentives to a pool's liquidity providers, or LPs) for an ERC-20 token. Liquidity pools have no listing process and cost only gas to deploy. Opening a new Llamalend market to borrowers or enabling CRV emissions for a gauge requires DAO approval.

A token on Curve can trade in a pool, back loans in a lending market and earn incentives through one gauge system. The [pool oracle](/protocol/glossary#pool-oracle) (the pool's own moving-average price) and trading liquidity are what a lending market for the token relies on.

## Key Figures

| Metric | Value |
| --- | --- |
| Liquidity pools | About 2,400 |
| Liquidity in pools | About $1.15B |
| Trading volume, November 2026 | About $3.66B |
| Llamalend v2 markets | 11, on Ethereum and Optimism |
| Live since | 2020 |

Pool counts and liquidity are from the [Curve Prices API](https://prices.curve.finance/v1/chains/) as of 17 November 2026 and cover the 10 chains it tracks. November volume is the sum of DefiLlama's daily [Curve DEX volume](https://defillama.com/protocol/curve-dex) for 1 to 30 November 2026. The market count is read onchain from the Llamalend v2 factories.

## Who Controls Curve

The Curve DAO controls Curve's contracts on every chain. Holders of [veCRV](/protocol/glossary#vecrv) (CRV locked for voting power) vote onchain on Ethereum. When an approved proposal includes an action on another chain, that action is relayed from Ethereum for execution. Enabling CRV emissions for a gauge and raising a new lending market's borrow cap above zero each require a public Curve DAO vote.

The Curve DAO delegates limited powers to the [Emergency DAO](/user/dao/emergency-dao) so it can respond quickly when risks arise. The Emergency DAO is a 5-of-9 [multisig](/protocol/glossary#multisig), meaning five of its nine signers must agree to act. It can, for example, lower the debt ceiling of a crvUSD mint market. It cannot move user funds.

Curve's contracts have been audited by ChainSecurity, MixBytes, Quantstamp, StateMind and Trail of Bits, and a bug bounty pays up to $250,000. See [Security](/developer/security).

## Where to Go Next

| Job | Start here |
| --- | --- |
| Find the setup for your token or protocol | [Use Cases](./use-cases/overview.md) |
| Deploy a pool | [Deploy a Pool](./pool/overview.md) |
| Deploy a lending market | [Deploy and Run a Lending Market](./lending/launch-isolated-lending-market.md) |
| Fund liquidity and get CRV emissions | [Incentivize Liquidity](./gauge/overview.md) |
| Integrate Curve contracts and data | [Integrate Curve](./integrate/overview.md) |

## Chains

<ChainPresence />
