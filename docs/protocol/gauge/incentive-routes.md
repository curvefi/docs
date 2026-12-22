---
id: incentive-routes
title: "Incentivize a Pool or Lending Market"
sidebar_label: "Incentivize a Pool or Market"
description: Every way an issuer can fund incentives on a Curve pool or a Llamalend lending market, for liquidity providers, lenders and borrowers, including direct rewards, veCRV, vlCVX, Merkl and vote incentives.
---

Liquidity providers (LPs) deposit where the yield is. This page lists the ways an issuer can fund or attract that yield on a Curve pool, what each method needs and when it fits. Methods appear in alphabetical order, and many issuers combine several. Lending markets take incentives too, on both the lender and the borrower side; see [Incentivize a Lending Market](#incentivize-a-lending-market).

## Before You Start

Most incentive methods pay LPs through the pool's **gauge**, a contract that rewards LPs who stake their LP tokens (tokens that represent a share of the pool) in it. Anyone can deploy a gauge for any pool, and it can pay your own token rewards as soon as it exists.

CRV emissions take more. The Curve DAO must first whitelist the gauge in a 7-day onchain vote, and creating that vote needs 2,500 [veCRV](/protocol/glossary#vecrv) (CRV locked for voting power). After that, the gauge earns a share of weekly CRV inflation equal to its share of veCRV gauge votes, updated every Thursday at 00:00 UTC. CRV emissions cost you nothing directly, but their value to LPs moves with the CRV price. A gauge on another chain with a full Curve deployment receives CRV through a root gauge on Ethereum, so whitelisting and voting both happen there. Its CRV arrives about a week later than on Ethereum: CRV accumulates in the root gauge for one week, then is bridged and streamed to LPs on the other chain ([Gauge Weights on L2s](/user/dao/gauge-weights#gauge-weights-on-l2s)). [Curve Lite](/protocol/glossary#curve-lite) deployments do not receive CRV emissions. See [Whitelist a Gauge](./whitelisting-gauge.md) and [Get CRV Emissions](./guides/getting-crv-emissions.md).

| Incentive method | Needs a gauge | Needs DAO whitelist | Who pays LPs |
| ----- | ------------- | ------------------- | ------------ |
| Direct rewards | Yes | No | You, in any standard token |
| Holding veCRV | Yes | Yes | Curve, in CRV |
| Holding vlCVX | Yes | Yes | Curve, in CRV |
| Merkl campaigns | No | No | You, in any standard token |
| Vote incentives | Yes | Yes | Curve, in CRV; you pay the voters |

![How Rewards Reach LPs: holding veCRV or vlCVX (your own votes) and vote incentives (votes you pay for) both go through the gauge weight vote and pay LPs in CRV; direct rewards (through the pool gauge) and Merkl campaigns (through Merkl) pay LPs in your token. Incentives that go through the gauge weight vote need a DAO-whitelisted gauge.](/img/protocol/gauge/incentive-routes.png)

## Incentive Methods {#routes}

### Direct Gauge Rewards

You deposit reward tokens into the gauge and it streams them to staked LPs. Each deposit streams to LPs over a period you choose, between 3 days and 48 weeks, 1 week by default.

**What it needs:** a deployed gauge, the gauge manager's wallet to register the token and a distributor, and a standard transferable token. A gauge holds at most 8 reward tokens, and a token can't be removed once added. Rebasing tokens (balances that grow without transfers) lose their rebases inside the gauge.

Only the gauge manager can register a reward token, so a third party needs the manager to add their token. The factory allows one gauge per pool: if someone else deployed your pool's gauge, they hold the manager role.

**When it fits:** you want rewards live on day one, in your own token or a stablecoin, with a budget you control. No vote is involved, so it works on any chain with Curve gauges.

Guide: [Add Direct Gauge Rewards](./guides/adding-direct-gauge-rewards.md).

### Holding veCRV

You lock CRV on Curve for up to four years and vote for your gauge yourself, at any time. Your vote stays in place until you change it, its weight decays as the lock runs down, and you can change your vote on a gauge once every 10 days. See [How to Lock CRV](/user/vecrv/how-to-lock).

To hold veCRV voting power indirectly, use a liquid locker such as [StakeDAO](https://www.stakedao.org): holders of its liquid token, sdCRV, direct StakeDAO's veCRV votes, which it casts every 2 weeks.

**What it needs:** a whitelisted gauge and enough locked CRV for your votes to matter against the total.

**When it fits:** you plan to stay on Curve for years and prefer owning votes to renting them each round. The emissions you direct cost you nothing beyond the capital tied up in the lock.

### Holding vlCVX

You lock CVX on [Convex](https://www.convexfinance.com) for 16 weeks. Convex holds a large share of veCRV and votes it every 2 weeks as holders of [vlCVX](/protocol/glossary#vlcvx) (CVX locked for Convex voting power) direct.

**What it needs:** a whitelisted gauge and enough vlCVX for your share of Convex's votes to matter.

**When it fits:** you want owned votes with a shorter lock than veCRV, and voting every 2 weeks suits you.

### Merkl Campaigns

[Merkl](https://merkl.xyz) runs incentive campaigns that pay LPs off-chain-computed rewards, which they claim from Merkl. The Curve app shows live Merkl campaigns on Curve pools.

**What it needs:** a reward budget. No gauge and no DAO vote. Merkl takes a fee from the budget, 3% for standard campaigns at the time of writing, with lower rates at higher volumes. Check the current [fee model](https://docs.merkl.xyz/distribute-with-merkl/fee-model) before funding a campaign.

**When it fits:** you want rewards without deploying or managing a gauge, or you want campaign rules a gauge can't express.

### Vote Incentives

You pay veCRV or vlCVX holders to vote for your gauge. They earn your tokens, and your LPs earn the CRV their votes direct. People also call these bribes.

Your budget buys votes, and those votes direct CRV emissions to your gauge, so LPs can receive more in CRV than you paid voters. How much more depends on the CRV price and the price per vote. Historically, issuers have often got more value for LPs this way than from direct rewards.

- **[Votemarket](https://www.votemarket.org/curve)** by StakeDAO: you fund a campaign for a gauge over a set number of weekly periods, cap the price per vote, and can blacklist addresses such as your own. StakeDAO's own liquid locker votes every 2 weeks.
- **[Votium](https://votium.app/curve):** incentives paid to vlCVX holders for the way Convex votes its veCRV. Rounds run every 2 weeks, matching Convex's vote.

**What it needs:** a whitelisted gauge and a budget. Both platforms charge a fee; check it before funding.

**When it fits:** you want CRV emissions without locking capital, and the CRV your votes direct is worth more to LPs than paying them the same budget directly. The price of a vote moves from round to round, so compare before each one.

## Incentivize a Lending Market

A Llamalend lending market can pay incentives to lenders, to borrowers, or both. The pool incentive methods above work the same way for lenders, with the lender vault's gauge in place of the pool's.

| Who earns | Incentive method | What it needs |
| --- | --- | --- |
| Lenders | Direct rewards or CRV emissions through a gauge on the lender vault, where lenders stake their vault shares | A gauge for the vault; a Curve DAO whitelist vote for CRV emissions |
| Lenders | Merkl campaigns | A reward budget |
| Borrowers | CRV emissions on collateral through the market's LMCallback, a gauge that tracks the collateral borrowers hold | Ethereum only; a Curve DAO whitelist vote and gauge weight votes, like any gauge |
| Borrowers | Merkl campaigns, as used for Llamalend v2 markets on Optimism | A reward budget |

The LMCallback is set per market through the Configurator. See [Llamalend Parameters and Access Control](../lending/parameters-and-access-control.md) and the [LMCallback reference](/developer/llamalend-v2/lm-callback).

## Combining Incentives {#combining-routes}

You can combine several incentives on the same pool. A common pattern starts with direct rewards or a Merkl campaign while the whitelist vote runs, then adds vote incentives or owned votes once the gauge can receive CRV.

![A common launch sequence: direct rewards or a Merkl campaign from day 0, the 7-day DAO gauge whitelist vote on Ethereum, votes cast for the gauge (Convex and StakeDAO vote every 2 weeks), then CRV on Ethereum from the Thursday 00:00 UTC weight update after that vote round, and on other chains one week later through the root gauge.](/img/protocol/gauge/incentive-timeline.png)

Background: [Gauge Weights](/user/dao/gauge-weights).
