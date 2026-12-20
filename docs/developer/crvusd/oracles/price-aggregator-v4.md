# PriceAggregator (v4)

The `AggregateStablePrice4` contract **aggregates the price of crvUSD from multiple Curve StableSwap pools that pair crvUSD with redeemable stablecoins**. Each pool's price is weighted by its liquidity, the weight of any single pool is capped relative to the others, and pools whose price strays from the consensus are exponentially down-weighted.

Key properties:

- the **relative TVL weight** of each price source is capped, so one deep pool cannot dominate the price;
- `sigma`, `min_liquidity` and `tvl_ma_time` are **adjustable by the admin**;
- an **`emergency_admin`** can remove a limited number of price sources;
- TVL of StableSwap-NG pools is read from `D_oracle()`, and newly added legacy pools are phased in through the TVL EMA;
- when no source has enough liquidity, the last checkpointed price is held.

:::vyper[`AggregateStablePrice4.vy`]

The source code for the `AggregateStablePrice4.vy` contract can be found on [GitHub](https://github.com/curvefi/curve-stablecoin/blob/master/curve_stablecoin/price_oracles/aggregate_stable_price/AggregateStablePrice4.vy). The contract is written in [Vyper](https://vyperlang.org/) version `0.4.3` and uses the [`capped_share.vy`](https://github.com/curvefi/curve-stablecoin/blob/master/curve_stablecoin/price_oracles/aggregate_stable_price/capped_share.vy) and [`weighted_price.vy`](https://github.com/curvefi/curve-stablecoin/blob/master/curve_stablecoin/price_oracles/aggregate_stable_price/weighted_price.vy) modules, as well as `math.vy` from [Snekmate 🐍](https://github.com/pcaversaccio/snekmate).

The contract is deployed on :logos-ethereum: Ethereum at [`0xA6648aDb4227314073C263DeABFa245098d0F939`](https://etherscan.io/address/0xA6648aDb4227314073C263DeABFa245098d0F939).

<ContractABI>

```json
[{"anonymous":false,"inputs":[{"indexed":false,"name":"n","type":"uint256"},{"indexed":true,"name":"pool","type":"address"},{"indexed":false,"name":"is_inverse","type":"bool"},{"indexed":false,"name":"is_ng","type":"bool"}],"name":"AddPricePair","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"n","type":"uint256"},{"indexed":true,"name":"pool","type":"address"}],"name":"RemovePricePair","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"n_from","type":"uint256"},{"indexed":false,"name":"n_to","type":"uint256"}],"name":"MovePricePair","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"admin","type":"address"}],"name":"SetAdmin","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"emergency_admin","type":"address"}],"name":"SetEmergencyAdmin","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"emergency_remove_count","type":"uint256"}],"name":"SetEmergencyRemoveCount","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"min_liquidity","type":"uint256"}],"name":"SetMinLiquidity","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"tvl_ma_time","type":"uint256"}],"name":"SetTvlMaTime","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"sigma","type":"uint256"}],"name":"SetSigma","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"share_cap","type":"uint256"}],"name":"SetShareCap","type":"event"},{"inputs":[],"name":"custom_share_cap","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[{"name":"n_active","type":"uint256"}],"name":"default_cap","outputs":[{"name":"","type":"uint256"}],"stateMutability":"pure","type":"function"},{"inputs":[],"name":"sigma","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"stablecoin","outputs":[{"name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"share_cap","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"ema_tvl","outputs":[{"name":"","type":"uint256[]"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"price","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"price_w","outputs":[{"name":"","type":"uint256"}],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"_pool","type":"address"}],"name":"add_price_pair","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"_pool","type":"address"}],"name":"remove_price_pair","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"_share_cap","type":"uint256"}],"name":"set_share_cap","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"_sigma","type":"uint256"}],"name":"set_sigma","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"_min_liquidity","type":"uint256"}],"name":"set_min_liquidity","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"_tvl_ma_time","type":"uint256"}],"name":"set_tvl_ma_time","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"_admin","type":"address"}],"name":"set_admin","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"_emergency_admin","type":"address"}],"name":"set_emergency_admin","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"_emergency_remove_count","type":"uint256"}],"name":"set_emergency_remove_count","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"name":"arg0","type":"uint256"}],"name":"price_pairs","outputs":[{"components":[{"name":"pool","type":"address"},{"name":"is_inverse","type":"bool"},{"name":"is_ng","type":"bool"}],"name":"","type":"tuple"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"n_price_pairs","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"min_liquidity","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"last_timestamp","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[{"name":"arg0","type":"uint256"}],"name":"last_tvl","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"tvl_ma_time","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"last_price","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"admin","outputs":[{"name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"emergency_admin","outputs":[{"name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"emergency_remove_count","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[{"name":"_stablecoin","type":"address"},{"name":"_sigma","type":"uint256"},{"name":"_admin","type":"address"},{"name":"_emergency_admin","type":"address"}],"outputs":[],"stateMutability":"nonpayable","type":"constructor"}]
```

</ContractABI>

:::

Contracts that read the crvUSD price from an older aggregator ([v3](./price-aggregator.md), [v2](./price-aggregator-old.md)) can be pointed at this contract through the `AggregatorPoolAdapter`, which presents the v4 price as a StableSwap pool. See [Backward Compatibility](#backward-compatibility).


---


## Price Calculation

The price is computed in four steps: determine each source's TVL, keep only sources with enough liquidity, compute capped weights, and apply an exponential penalty around a weighted reference price. All values are WAD-scaled ($10^{18}$).

### TVL of a Price Source

How a pool's TVL is measured depends on its type, which is detected when the pool is added (see [`add_price_pair`](#add_price_pair)):

- **StableSwap-NG pools** (`is_ng = True`): TVL is read directly from the pool's own `D_oracle()`, which is already an EMA.
- **Legacy StableSwap pools**: TVL is $\text{totalSupply} \cdot \text{virtual\_price} / 10^{18}$, smoothed with an EMA kept by this contract:

$$\alpha = e^{-\frac{\Delta t}{\text{tvl\_ma\_time}}}$$

$$\text{tvl}_i = \text{tvl}_{\text{new},i} \cdot (1 - \alpha) + \text{last\_tvl}_i \cdot \alpha$$

where $\Delta t$ is the time since `last_timestamp`. A newly added legacy pool starts from a stored TVL of zero, so its weight phases in over `tvl_ma_time` rather than counting immediately.

A source is **active** only if its TVL is at least `min_liquidity`. Inactive sources are ignored entirely. If no source is active, `price()` returns `last_price`.

### Capped Weights

Active sources are weighted by TVL, but no single source may exceed a relative share of `share_cap`. The cap is applied by "water-filling": each source gets its TVL-proportional share of the remaining weight; any source above the cap is fixed at the cap, and the leftover weight is redistributed over the uncapped sources until no source exceeds it:

$$w_i = \min\left(c, \; \frac{D_i \cdot S_{\text{rem}}}{D_{\text{rem}}}\right)$$

where $c$ is the share cap, $D_i$ the source's TVL, and $S_{\text{rem}}$ and $D_{\text{rem}}$ the share and TVL not yet assigned to capped sources.

Unless the admin sets a `custom_share_cap`, the cap depends on the number of active sources:

| Active sources | Default share cap |
| -------------- | ----------------- |
| 0–1            | 100%              |
| 2              | 70%               |
| 3–5            | 45%               |
| 6+             | 24%               |

If the cap is at or below $1 / n_{\text{active}}$, every source is capped and all active sources get equal weight regardless of TVL.

### Reference Price and Exponential Penalty

First, a reference price is taken as the weighted average:

$$p_{\text{ref}} = \frac{\sum_i w_i \cdot p_i}{\sum_i w_i}$$

Each source is then penalized by how far its price is from $p_{\text{ref}}$, normalized by `sigma`:

$$e_i = \left(\frac{p_i - p_{\text{ref}}}{\sigma}\right)^2 \qquad w'_i = w_i \cdot e^{-(e_i - e_{\min})}$$

$e_{\min}$ is the smallest $e_i$ among sources with non-zero weight, so the source closest to consensus always keeps its full weight. The final price is:

$$p = \frac{\sum_i w'_i \cdot p_i}{\sum_i w'_i}$$

A pool's price $p_i$ is read from `price_oracle()` (legacy) or `price_oracle(0)` (NG). If crvUSD is `coins(0)` of the pool, the price is inverted ($10^{36} / p$) so that it is always the price of crvUSD.

---

## Price and TVL Methods

### `price`
::::description[`AggregateStablePrice4.price() -> uint256: view`]

Getter for the aggregated crvUSD price. This is a view of the current price and does not update any state.

Returns: aggregated crvUSD price (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="AggregateStablePrice4.vy" label="AggregateStablePrice4.vy">

```vyper
MAX_PAIRS: constant(uint256) = 20
MAX_N: constant(uint256) = 64
WAD: constant(uint256) = 10**18
STABLECOIN: immutable(address)
price_pairs: public(PricePair[MAX_PAIRS])
n_price_pairs: public(uint256)
min_liquidity: public(uint256)
last_timestamp: public(uint256)
last_tvl: public(uint256[MAX_PAIRS])
tvl_ma_time: public(uint256)  # s, EMA window of legacy pool TVL
last_price: public(uint256)

@external
@view
def price() -> uint256:
    return self._price(self._ema_tvl())

@internal
@view
def _price(tvls: DynArray[uint256, MAX_PAIRS]) -> uint256:
    prices: DynArray[uint256, MAX_PAIRS] = []
    D: DynArray[uint256, MAX_PAIRS] = []
    prices, D = self._active_sources(tvls)
    if len(D) == 0:
        return self.last_price  # No active sources: hold the last checkpoint

    # Limit impact of a single source by capping its relative share.
    weights: DynArray[uint256, MAX_N] = capped_share.capped_weights(D)
    # Take weighted average price as reference.
    p_ref: uint256 = weighted_price.weighted_avg(prices, weights)
    # Penalize price sources according to the selected reference price.
    return weighted_price.exp_penalized_price(prices, weights, p_ref)

@internal
@view
def _active_sources(
    tvls: DynArray[uint256, MAX_PAIRS]
) -> (DynArray[uint256, MAX_PAIRS], DynArray[uint256, MAX_PAIRS]):
    min_liquidity: uint256 = self.min_liquidity
    prices: DynArray[uint256, MAX_PAIRS] = []
    D: DynArray[uint256, MAX_PAIRS] = []
    for i: uint256 in range(len(tvls), bound=MAX_PAIRS):
        # Only sufficiently deep pools participate in price aggregation.
        if tvls[i] >= min_liquidity:
            prices.append(self._get_p(self.price_pairs[i]))
            D.append(tvls[i])

    return prices, D

@internal
@view
def _get_p(price_pair: PricePair) -> uint256:
    p: uint256 = 0
    if price_pair.is_ng:
        p = staticcall price_pair.pool.price_oracle(0)
    else:
        p = staticcall price_pair.pool.price_oracle()
    if price_pair.is_inverse:
        p = 10**36 // p
    return p

@internal
@view
def _ema_tvl() -> DynArray[uint256, MAX_PAIRS]:
    tvls: DynArray[uint256, MAX_PAIRS] = []
    last_timestamp: uint256 = self.last_timestamp

    # alpha = exp(-dt / tvl_ma_time), WAD-scaled.
    # EMA = current_tvl * (1 - alpha) + last_tvl * alpha.
    alpha: uint256 = WAD
    if last_timestamp < block.timestamp:
        dt: uint256 = block.timestamp - last_timestamp
        alpha = convert(math._wad_exp(-convert(dt * WAD // self.tvl_ma_time, int256)), uint256)
    n_price_pairs: uint256 = self.n_price_pairs

    for i: uint256 in range(n_price_pairs, bound=MAX_PAIRS):
        price_pair: PricePair = self.price_pairs[i]
        tvl: uint256 = 0
        if price_pair.is_ng:
            tvl = staticcall price_pair.pool.D_oracle()
        else:
            tvl = self.last_tvl[i]
            if alpha != WAD:
                new_tvl: uint256 = self._legacy_tvl(price_pair.pool)
                tvl = (new_tvl * (WAD - alpha) + tvl * alpha) // WAD
        tvls.append(tvl)

    return tvls

@internal
@view
def _legacy_tvl(pool: Stableswap) -> uint256:
    supply: uint256 = staticcall pool.totalSupply()
    if supply == 0:
        return 0
    return supply * (staticcall pool.get_virtual_price()) // WAD
```

</TabItem>
<TabItem value="capped_share.vy" label="capped_share.vy">

```vyper
MAX_N: constant(uint256) = 64
WAD: constant(uint256) = 10**18
custom_share_cap: public(uint256)

@internal
@pure
def _default_cap(n_active: uint256) -> uint256:
    if n_active <= 1:
        return WAD
    elif n_active == 2:
        return 70 * (WAD // 100)  # 0.7
    elif n_active <= 5:
        return 45 * (WAD // 100)  # 0.45
    else:
        return 24 * (WAD // 100)  # 0.24

@internal
@view
def share_cap(n_active: uint256) -> uint256:
    max_share: uint256 = self.custom_share_cap
    if max_share == 0:
        max_share = self._default_cap(n_active)
    return max_share

@internal
@view
def capped_weights(D: DynArray[uint256, MAX_N]) -> DynArray[uint256, MAX_N]:
    n_sources: uint256 = len(D)
    max_share: uint256 = self.share_cap(n_sources)

    Dsum: uint256 = 0
    # Water-filling with an upper cap:
    #   weight[i] = min(max_share, D[i] * remaining_share / remaining_Dsum)
    # Each pass fixes newly capped sources, then redistributes the remaining
    # share over the still-uncapped liquidity.
    weights: DynArray[uint256, MAX_N] = []
    for d: uint256 in D:
        Dsum += d
        weights.append(0)

    remaining_Dsum: uint256 = Dsum
    remaining_share: uint256 = WAD

    # At most floor((WAD - 1) / max_share) sources can be capped before
    # the remaining share is <= max_share. n_sources is also an upper bound:
    # each successful pass caps at least one active source.
    max_passes: uint256 = min(n_sources, unsafe_div(WAD - 1, max_share))
    for _: uint256 in range(max_passes, bound=MAX_N):
        did_cap: bool = False
        for i: uint256 in range(n_sources, bound=MAX_N):
            if weights[i] == 0:
                candidate_share: uint256 = unsafe_div(remaining_share * D[i], remaining_Dsum)
                if candidate_share > max_share:
                    weights[i] = max_share
                    remaining_Dsum -= D[i]
                    remaining_share -= max_share
                    did_cap = True
        if not did_cap:
            break

    for i: uint256 in range(n_sources, bound=MAX_N):
        if weights[i] == 0:
            weights[i] = unsafe_div(remaining_share * D[i], remaining_Dsum)

    return weights
```

</TabItem>
<TabItem value="weighted_price.vy" label="weighted_price.vy">

```vyper
MAX_N: constant(uint256) = 64
WAD: constant(uint256) = 10**18
sigma: public(uint256)

@internal
@pure
def weighted_avg(prices: DynArray[uint256, MAX_N], weights: DynArray[uint256, MAX_N]) -> uint256:
    # sum(weights[i] * prices[i]) / sum(weights[i])
    assert len(prices) == len(weights), "length mismatch"
    weighted_sum: uint256 = 0
    weight_sum: uint256 = 0
    for i: uint256 in range(len(prices), bound=MAX_N):
        weighted_sum += weights[i] * prices[i]
        weight_sum += weights[i]
    return weighted_sum // weight_sum  # dev: zero length or zero weights

@internal
@view
def exp_penalized_price(
    prices: DynArray[uint256, MAX_N],
    weights: DynArray[uint256, MAX_N],
    p_ref: uint256,
) -> uint256:
    # Exponential penalty using squared normalized deviation:
    #   e[i] = ((p[i] - p_ref) / sigma) ** 2
    #   exp_weight[i] = weight[i] * exp(-(e[i] - min(e)))
    # Subtracting min(e) keeps the largest exponential at 1.0 and avoids
    # underweighting every source when all prices are far from p_ref.
    # min(e) is taken over sources with non-zero weight only, so a zero-weight
    # source does not affect the result and the nearest weighted source keeps
    # its full weight.
    sigma_sq: uint256 = self.sigma**2 // WAD
    e: DynArray[uint256, MAX_N] = []
    e_min: uint256 = max_value(uint256)
    for i: uint256 in range(len(prices), bound=MAX_N):
        p: uint256 = prices[i]
        price_delta: uint256 = max(p, p_ref) - min(p, p_ref)
        e.append(price_delta**2 // sigma_sq)
        if weights[i] > 0:
            e_min = min(e[i], e_min)

    exp_weights: DynArray[uint256, MAX_N] = []
    for i: uint256 in range(len(prices), bound=MAX_N):
        # max() only matters for zero-weight sources closer to p_ref than e_min.
        penalty: uint256 = max(e[i], e_min) - e_min
        exp_weights.append(
            weights[i] * convert(math._wad_exp(-convert(penalty, int256)), uint256) // WAD
        )
    return self.weighted_avg(prices, exp_weights)
```

</TabItem>
<TabItem value="math.vy" label="math.vy (Snekmate 🐍)">

```vyper
@internal
@pure
def _wad_exp(x: int256) -> int256:
    # If the result is `< 1`, we return zero. This happens when we have the following:
    # "x <= (log(1e-18) * 1e18) ~ -4.15e19".
    if x <= -41_446_531_673_892_822_313:
        return empty(int256)

    # When the result is "> (2**255 - 1) / 1e18" we cannot represent it as a signed integer.
    # This happens when "x >= floor(log((2**255 - 1) / 1e18) * 1e18) ~ 135".
    assert x < 135_305_999_368_893_231_589, "math: wad_exp overflow"

    # `x` is now in the range "(-42, 136) * 1e18". Convert to "(-42, 136) * 2**96" for higher
    # intermediate precision and a binary base. This base conversion is a multiplication with
    # "1e18 / 2**96 = 5**18 / 2**78".
    x = unsafe_div(x << 78, 5 ** 18)

    # Reduce the range of `x` to "(-½ ln 2, ½ ln 2) * 2**96" by factoring out powers of two
    # so that "exp(x) = exp(x') * 2**k", where `k` is a signer integer. Solving this gives
    # "k = round(x / log(2))" and "x' = x - k * log(2)". Thus, `k` is in the range "[-61, 195]".
    k: int256 = unsafe_add(unsafe_div(x << 96, 54_916_777_467_707_473_351_141_471_128), 2 ** 95) >> 96
    x = unsafe_sub(x, unsafe_mul(k, 54_916_777_467_707_473_351_141_471_128))

    # Evaluate using a "(6, 7)"-term rational approximation. Since `p` is monic,
    # we will multiply by a scaling factor later.
    y: int256 = unsafe_add(
        unsafe_mul(unsafe_add(x, 1_346_386_616_545_796_478_920_950_773_328), x) >> 96,
        57_155_421_227_552_351_082_224_309_758_442,
    )
    p: int256 = unsafe_add(
        unsafe_mul(
            unsafe_add(
                unsafe_mul(unsafe_sub(unsafe_add(y, x), 94_201_549_194_550_492_254_356_042_504_812), y) >> 96,
                28_719_021_644_029_726_153_956_944_680_412_240,
            ),
            x,
        ),
        4_385_272_521_454_847_904_659_076_985_693_276 << 96,
    )

    # We leave `p` in the "2**192" base so that we do not have to scale it up
    # again for the division.
    q: int256 = unsafe_add(
        unsafe_mul(unsafe_sub(x, 2_855_989_394_907_223_263_936_484_059_900), x) >> 96,
        50_020_603_652_535_783_019_961_831_881_945,
    )
    q = unsafe_sub(unsafe_mul(q, x) >> 96, 533_845_033_583_426_703_283_633_433_725_380)
    q = unsafe_add(unsafe_mul(q, x) >> 96, 3_604_857_256_930_695_427_073_651_918_091_429)
    q = unsafe_sub(unsafe_mul(q, x) >> 96, 14_423_608_567_350_463_180_887_372_962_807_573)
    q = unsafe_add(unsafe_mul(q, x) >> 96, 26_449_188_498_355_588_339_934_803_723_976_023)

    # The polynomial `q` has no zeros in the range because all its roots are complex.
    # No scaling is required, as `p` is already "2**96" too large. Also,
    # `r` is in the range "(0.09, 0.25) * 2**96" after the division.
    r: int256 = unsafe_div(p, q)

    # To finalise the calculation, we have to multiply `r` by:
    #   - the scale factor "s = ~6.031367120",
    #   - the factor "2**k" from the range reduction, and
    #   - the factor "1e18 / 2**96" for the base conversion.
    # We do this all at once, with an intermediate result in "2**213" base,
    # so that the final right shift always gives a positive value.

    # Note that to circumvent Vyper's safecast feature for the potentially
    # negative parameter value `r`, we first convert `r` to `bytes32` and
    # subsequently to `uint256`. Remember that the EVM default behaviour is
    # to use two's complement representation to handle signed integers.
    return convert(
        unsafe_mul(
            convert(convert(r, bytes32), uint256), 3_822_833_074_963_236_453_042_738_258_902_158_003_155_416_615_667
        )
        >> convert(unsafe_sub(195, k), uint256),
        int256,
    )
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function price() view returns (uint256)"]} method="price" contractName="AggregateStablePrice4" />

</Example>

::::

### `price_w`
::::description[`AggregateStablePrice4.price_w() -> uint256`]

Function to compute the aggregated crvUSD price and checkpoint it. Writes `last_timestamp`, `last_tvl` and `last_price`. The checkpoint happens at most once per block; later calls within the same block return `last_price`.

Returns: aggregated crvUSD price (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="AggregateStablePrice4.vy" label="AggregateStablePrice4.vy">

```vyper
MAX_PAIRS: constant(uint256) = 20
MAX_N: constant(uint256) = 64
WAD: constant(uint256) = 10**18
STABLECOIN: immutable(address)
price_pairs: public(PricePair[MAX_PAIRS])
n_price_pairs: public(uint256)
min_liquidity: public(uint256)
last_timestamp: public(uint256)
last_tvl: public(uint256[MAX_PAIRS])
tvl_ma_time: public(uint256)  # s, EMA window of legacy pool TVL
last_price: public(uint256)

@external
def price_w() -> uint256:
    return self._price_w()

@internal
def _price_w() -> uint256:
    if self.last_timestamp == block.timestamp:
        return self.last_price
    else:
        ema_tvl: DynArray[uint256, MAX_PAIRS] = self._ema_tvl()
        self.last_timestamp = block.timestamp
        for i: uint256 in range(len(ema_tvl), bound=MAX_PAIRS):
            self.last_tvl[i] = ema_tvl[i]
        p: uint256 = self._price(ema_tvl)
        self.last_price = p
        return p

@internal
@view
def _price(tvls: DynArray[uint256, MAX_PAIRS]) -> uint256:
    prices: DynArray[uint256, MAX_PAIRS] = []
    D: DynArray[uint256, MAX_PAIRS] = []
    prices, D = self._active_sources(tvls)
    if len(D) == 0:
        return self.last_price  # No active sources: hold the last checkpoint

    # Limit impact of a single source by capping its relative share.
    weights: DynArray[uint256, MAX_N] = capped_share.capped_weights(D)
    # Take weighted average price as reference.
    p_ref: uint256 = weighted_price.weighted_avg(prices, weights)
    # Penalize price sources according to the selected reference price.
    return weighted_price.exp_penalized_price(prices, weights, p_ref)

@internal
@view
def _active_sources(
    tvls: DynArray[uint256, MAX_PAIRS]
) -> (DynArray[uint256, MAX_PAIRS], DynArray[uint256, MAX_PAIRS]):
    min_liquidity: uint256 = self.min_liquidity
    prices: DynArray[uint256, MAX_PAIRS] = []
    D: DynArray[uint256, MAX_PAIRS] = []
    for i: uint256 in range(len(tvls), bound=MAX_PAIRS):
        # Only sufficiently deep pools participate in price aggregation.
        if tvls[i] >= min_liquidity:
            prices.append(self._get_p(self.price_pairs[i]))
            D.append(tvls[i])

    return prices, D

@internal
@view
def _get_p(price_pair: PricePair) -> uint256:
    p: uint256 = 0
    if price_pair.is_ng:
        p = staticcall price_pair.pool.price_oracle(0)
    else:
        p = staticcall price_pair.pool.price_oracle()
    if price_pair.is_inverse:
        p = 10**36 // p
    return p

@internal
@view
def _ema_tvl() -> DynArray[uint256, MAX_PAIRS]:
    tvls: DynArray[uint256, MAX_PAIRS] = []
    last_timestamp: uint256 = self.last_timestamp

    # alpha = exp(-dt / tvl_ma_time), WAD-scaled.
    # EMA = current_tvl * (1 - alpha) + last_tvl * alpha.
    alpha: uint256 = WAD
    if last_timestamp < block.timestamp:
        dt: uint256 = block.timestamp - last_timestamp
        alpha = convert(math._wad_exp(-convert(dt * WAD // self.tvl_ma_time, int256)), uint256)
    n_price_pairs: uint256 = self.n_price_pairs

    for i: uint256 in range(n_price_pairs, bound=MAX_PAIRS):
        price_pair: PricePair = self.price_pairs[i]
        tvl: uint256 = 0
        if price_pair.is_ng:
            tvl = staticcall price_pair.pool.D_oracle()
        else:
            tvl = self.last_tvl[i]
            if alpha != WAD:
                new_tvl: uint256 = self._legacy_tvl(price_pair.pool)
                tvl = (new_tvl * (WAD - alpha) + tvl * alpha) // WAD
        tvls.append(tvl)

    return tvls

@internal
@view
def _legacy_tvl(pool: Stableswap) -> uint256:
    supply: uint256 = staticcall pool.totalSupply()
    if supply == 0:
        return 0
    return supply * (staticcall pool.get_virtual_price()) // WAD
```

</TabItem>
<TabItem value="capped_share.vy" label="capped_share.vy">

```vyper
MAX_N: constant(uint256) = 64
WAD: constant(uint256) = 10**18
custom_share_cap: public(uint256)

@internal
@pure
def _default_cap(n_active: uint256) -> uint256:
    if n_active <= 1:
        return WAD
    elif n_active == 2:
        return 70 * (WAD // 100)  # 0.7
    elif n_active <= 5:
        return 45 * (WAD // 100)  # 0.45
    else:
        return 24 * (WAD // 100)  # 0.24

@internal
@view
def share_cap(n_active: uint256) -> uint256:
    max_share: uint256 = self.custom_share_cap
    if max_share == 0:
        max_share = self._default_cap(n_active)
    return max_share

@internal
@view
def capped_weights(D: DynArray[uint256, MAX_N]) -> DynArray[uint256, MAX_N]:
    n_sources: uint256 = len(D)
    max_share: uint256 = self.share_cap(n_sources)

    Dsum: uint256 = 0
    # Water-filling with an upper cap:
    #   weight[i] = min(max_share, D[i] * remaining_share / remaining_Dsum)
    # Each pass fixes newly capped sources, then redistributes the remaining
    # share over the still-uncapped liquidity.
    weights: DynArray[uint256, MAX_N] = []
    for d: uint256 in D:
        Dsum += d
        weights.append(0)

    remaining_Dsum: uint256 = Dsum
    remaining_share: uint256 = WAD

    # At most floor((WAD - 1) / max_share) sources can be capped before
    # the remaining share is <= max_share. n_sources is also an upper bound:
    # each successful pass caps at least one active source.
    max_passes: uint256 = min(n_sources, unsafe_div(WAD - 1, max_share))
    for _: uint256 in range(max_passes, bound=MAX_N):
        did_cap: bool = False
        for i: uint256 in range(n_sources, bound=MAX_N):
            if weights[i] == 0:
                candidate_share: uint256 = unsafe_div(remaining_share * D[i], remaining_Dsum)
                if candidate_share > max_share:
                    weights[i] = max_share
                    remaining_Dsum -= D[i]
                    remaining_share -= max_share
                    did_cap = True
        if not did_cap:
            break

    for i: uint256 in range(n_sources, bound=MAX_N):
        if weights[i] == 0:
            weights[i] = unsafe_div(remaining_share * D[i], remaining_Dsum)

    return weights
```

</TabItem>
<TabItem value="weighted_price.vy" label="weighted_price.vy">

```vyper
MAX_N: constant(uint256) = 64
WAD: constant(uint256) = 10**18
sigma: public(uint256)

@internal
@pure
def weighted_avg(prices: DynArray[uint256, MAX_N], weights: DynArray[uint256, MAX_N]) -> uint256:
    # sum(weights[i] * prices[i]) / sum(weights[i])
    assert len(prices) == len(weights), "length mismatch"
    weighted_sum: uint256 = 0
    weight_sum: uint256 = 0
    for i: uint256 in range(len(prices), bound=MAX_N):
        weighted_sum += weights[i] * prices[i]
        weight_sum += weights[i]
    return weighted_sum // weight_sum  # dev: zero length or zero weights

@internal
@view
def exp_penalized_price(
    prices: DynArray[uint256, MAX_N],
    weights: DynArray[uint256, MAX_N],
    p_ref: uint256,
) -> uint256:
    # Exponential penalty using squared normalized deviation:
    #   e[i] = ((p[i] - p_ref) / sigma) ** 2
    #   exp_weight[i] = weight[i] * exp(-(e[i] - min(e)))
    # Subtracting min(e) keeps the largest exponential at 1.0 and avoids
    # underweighting every source when all prices are far from p_ref.
    # min(e) is taken over sources with non-zero weight only, so a zero-weight
    # source does not affect the result and the nearest weighted source keeps
    # its full weight.
    sigma_sq: uint256 = self.sigma**2 // WAD
    e: DynArray[uint256, MAX_N] = []
    e_min: uint256 = max_value(uint256)
    for i: uint256 in range(len(prices), bound=MAX_N):
        p: uint256 = prices[i]
        price_delta: uint256 = max(p, p_ref) - min(p, p_ref)
        e.append(price_delta**2 // sigma_sq)
        if weights[i] > 0:
            e_min = min(e[i], e_min)

    exp_weights: DynArray[uint256, MAX_N] = []
    for i: uint256 in range(len(prices), bound=MAX_N):
        # max() only matters for zero-weight sources closer to p_ref than e_min.
        penalty: uint256 = max(e[i], e_min) - e_min
        exp_weights.append(
            weights[i] * convert(math._wad_exp(-convert(penalty, int256)), uint256) // WAD
        )
    return self.weighted_avg(prices, exp_weights)
```

</TabItem>
<TabItem value="math.vy" label="math.vy (Snekmate 🐍)">

```vyper
@internal
@pure
def _wad_exp(x: int256) -> int256:
    # If the result is `< 1`, we return zero. This happens when we have the following:
    # "x <= (log(1e-18) * 1e18) ~ -4.15e19".
    if x <= -41_446_531_673_892_822_313:
        return empty(int256)

    # When the result is "> (2**255 - 1) / 1e18" we cannot represent it as a signed integer.
    # This happens when "x >= floor(log((2**255 - 1) / 1e18) * 1e18) ~ 135".
    assert x < 135_305_999_368_893_231_589, "math: wad_exp overflow"

    # `x` is now in the range "(-42, 136) * 1e18". Convert to "(-42, 136) * 2**96" for higher
    # intermediate precision and a binary base. This base conversion is a multiplication with
    # "1e18 / 2**96 = 5**18 / 2**78".
    x = unsafe_div(x << 78, 5 ** 18)

    # Reduce the range of `x` to "(-½ ln 2, ½ ln 2) * 2**96" by factoring out powers of two
    # so that "exp(x) = exp(x') * 2**k", where `k` is a signer integer. Solving this gives
    # "k = round(x / log(2))" and "x' = x - k * log(2)". Thus, `k` is in the range "[-61, 195]".
    k: int256 = unsafe_add(unsafe_div(x << 96, 54_916_777_467_707_473_351_141_471_128), 2 ** 95) >> 96
    x = unsafe_sub(x, unsafe_mul(k, 54_916_777_467_707_473_351_141_471_128))

    # Evaluate using a "(6, 7)"-term rational approximation. Since `p` is monic,
    # we will multiply by a scaling factor later.
    y: int256 = unsafe_add(
        unsafe_mul(unsafe_add(x, 1_346_386_616_545_796_478_920_950_773_328), x) >> 96,
        57_155_421_227_552_351_082_224_309_758_442,
    )
    p: int256 = unsafe_add(
        unsafe_mul(
            unsafe_add(
                unsafe_mul(unsafe_sub(unsafe_add(y, x), 94_201_549_194_550_492_254_356_042_504_812), y) >> 96,
                28_719_021_644_029_726_153_956_944_680_412_240,
            ),
            x,
        ),
        4_385_272_521_454_847_904_659_076_985_693_276 << 96,
    )

    # We leave `p` in the "2**192" base so that we do not have to scale it up
    # again for the division.
    q: int256 = unsafe_add(
        unsafe_mul(unsafe_sub(x, 2_855_989_394_907_223_263_936_484_059_900), x) >> 96,
        50_020_603_652_535_783_019_961_831_881_945,
    )
    q = unsafe_sub(unsafe_mul(q, x) >> 96, 533_845_033_583_426_703_283_633_433_725_380)
    q = unsafe_add(unsafe_mul(q, x) >> 96, 3_604_857_256_930_695_427_073_651_918_091_429)
    q = unsafe_sub(unsafe_mul(q, x) >> 96, 14_423_608_567_350_463_180_887_372_962_807_573)
    q = unsafe_add(unsafe_mul(q, x) >> 96, 26_449_188_498_355_588_339_934_803_723_976_023)

    # The polynomial `q` has no zeros in the range because all its roots are complex.
    # No scaling is required, as `p` is already "2**96" too large. Also,
    # `r` is in the range "(0.09, 0.25) * 2**96" after the division.
    r: int256 = unsafe_div(p, q)

    # To finalise the calculation, we have to multiply `r` by:
    #   - the scale factor "s = ~6.031367120",
    #   - the factor "2**k" from the range reduction, and
    #   - the factor "1e18 / 2**96" for the base conversion.
    # We do this all at once, with an intermediate result in "2**213" base,
    # so that the final right shift always gives a positive value.

    # Note that to circumvent Vyper's safecast feature for the potentially
    # negative parameter value `r`, we first convert `r` to `bytes32` and
    # subsequently to `uint256`. Remember that the EVM default behaviour is
    # to use two's complement representation to handle signed integers.
    return convert(
        unsafe_mul(
            convert(convert(r, bytes32), uint256), 3_822_833_074_963_236_453_042_738_258_902_158_003_155_416_615_667
        )
        >> convert(unsafe_sub(195, k), uint256),
        int256,
    )
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.price_w()
```

</Example>

::::

### `last_price`
::::description[`AggregateStablePrice4.last_price() -> uint256: view`]

Getter for the price stored at the last checkpoint. It is also returned by `price()` when no source is active. Initialized to `10**18` at deployment.

Returns: last checkpointed price (`uint256`).

<SourceCode>

```vyper
last_price: public(uint256)

@internal
def _price_w() -> uint256:
    if self.last_timestamp == block.timestamp:
        return self.last_price
    else:
        ema_tvl: DynArray[uint256, MAX_PAIRS] = self._ema_tvl()
        self.last_timestamp = block.timestamp
        for i: uint256 in range(len(ema_tvl), bound=MAX_PAIRS):
            self.last_tvl[i] = ema_tvl[i]
        p: uint256 = self._price(ema_tvl)
        self.last_price = p
        return p
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function last_price() view returns (uint256)"]} method="last_price" contractName="AggregateStablePrice4" />

</Example>

::::

### `last_timestamp`
::::description[`AggregateStablePrice4.last_timestamp() -> uint256: view`]

Getter for the timestamp of the last checkpoint.

Returns: timestamp of the last checkpoint (`uint256`).

<SourceCode>

```vyper
last_timestamp: public(uint256)

@internal
def _price_w() -> uint256:
    if self.last_timestamp == block.timestamp:
        return self.last_price
    else:
        ema_tvl: DynArray[uint256, MAX_PAIRS] = self._ema_tvl()
        self.last_timestamp = block.timestamp
        for i: uint256 in range(len(ema_tvl), bound=MAX_PAIRS):
            self.last_tvl[i] = ema_tvl[i]
        p: uint256 = self._price(ema_tvl)
        self.last_price = p
        return p
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function last_timestamp() view returns (uint256)"]} method="last_timestamp" contractName="AggregateStablePrice4" />

</Example>

::::

### `ema_tvl`
::::description[`AggregateStablePrice4.ema_tvl() -> DynArray[uint256, MAX_PAIRS]: view`]

Getter for the current TVL of each price source, aligned to the `price_pairs` indices. NG pools report `D_oracle()`; legacy pools report the EMA of their TVL as of the current block. Does not update storage.

Returns: TVL per price source (`DynArray[uint256, MAX_PAIRS]`).

<SourceCode>

<Tabs>
<TabItem value="AggregateStablePrice4.vy" label="AggregateStablePrice4.vy">

```vyper
MAX_PAIRS: constant(uint256) = 20
WAD: constant(uint256) = 10**18
price_pairs: public(PricePair[MAX_PAIRS])
n_price_pairs: public(uint256)
last_timestamp: public(uint256)
last_tvl: public(uint256[MAX_PAIRS])
tvl_ma_time: public(uint256)  # s, EMA window of legacy pool TVL

@external
@view
def ema_tvl() -> DynArray[uint256, MAX_PAIRS]:
    return self._ema_tvl()

@internal
@view
def _ema_tvl() -> DynArray[uint256, MAX_PAIRS]:
    tvls: DynArray[uint256, MAX_PAIRS] = []
    last_timestamp: uint256 = self.last_timestamp

    # alpha = exp(-dt / tvl_ma_time), WAD-scaled.
    # EMA = current_tvl * (1 - alpha) + last_tvl * alpha.
    alpha: uint256 = WAD
    if last_timestamp < block.timestamp:
        dt: uint256 = block.timestamp - last_timestamp
        alpha = convert(math._wad_exp(-convert(dt * WAD // self.tvl_ma_time, int256)), uint256)
    n_price_pairs: uint256 = self.n_price_pairs

    for i: uint256 in range(n_price_pairs, bound=MAX_PAIRS):
        price_pair: PricePair = self.price_pairs[i]
        tvl: uint256 = 0
        if price_pair.is_ng:
            tvl = staticcall price_pair.pool.D_oracle()
        else:
            tvl = self.last_tvl[i]
            if alpha != WAD:
                new_tvl: uint256 = self._legacy_tvl(price_pair.pool)
                tvl = (new_tvl * (WAD - alpha) + tvl * alpha) // WAD
        tvls.append(tvl)

    return tvls

@internal
@view
def _legacy_tvl(pool: Stableswap) -> uint256:
    supply: uint256 = staticcall pool.totalSupply()
    if supply == 0:
        return 0
    return supply * (staticcall pool.get_virtual_price()) // WAD
```

</TabItem>
<TabItem value="math.vy" label="math.vy (Snekmate 🐍)">

```vyper
@internal
@pure
def _wad_exp(x: int256) -> int256:
    # If the result is `< 1`, we return zero. This happens when we have the following:
    # "x <= (log(1e-18) * 1e18) ~ -4.15e19".
    if x <= -41_446_531_673_892_822_313:
        return empty(int256)

    # When the result is "> (2**255 - 1) / 1e18" we cannot represent it as a signed integer.
    # This happens when "x >= floor(log((2**255 - 1) / 1e18) * 1e18) ~ 135".
    assert x < 135_305_999_368_893_231_589, "math: wad_exp overflow"

    # `x` is now in the range "(-42, 136) * 1e18". Convert to "(-42, 136) * 2**96" for higher
    # intermediate precision and a binary base. This base conversion is a multiplication with
    # "1e18 / 2**96 = 5**18 / 2**78".
    x = unsafe_div(x << 78, 5 ** 18)

    # Reduce the range of `x` to "(-½ ln 2, ½ ln 2) * 2**96" by factoring out powers of two
    # so that "exp(x) = exp(x') * 2**k", where `k` is a signer integer. Solving this gives
    # "k = round(x / log(2))" and "x' = x - k * log(2)". Thus, `k` is in the range "[-61, 195]".
    k: int256 = unsafe_add(unsafe_div(x << 96, 54_916_777_467_707_473_351_141_471_128), 2 ** 95) >> 96
    x = unsafe_sub(x, unsafe_mul(k, 54_916_777_467_707_473_351_141_471_128))

    # Evaluate using a "(6, 7)"-term rational approximation. Since `p` is monic,
    # we will multiply by a scaling factor later.
    y: int256 = unsafe_add(
        unsafe_mul(unsafe_add(x, 1_346_386_616_545_796_478_920_950_773_328), x) >> 96,
        57_155_421_227_552_351_082_224_309_758_442,
    )
    p: int256 = unsafe_add(
        unsafe_mul(
            unsafe_add(
                unsafe_mul(unsafe_sub(unsafe_add(y, x), 94_201_549_194_550_492_254_356_042_504_812), y) >> 96,
                28_719_021_644_029_726_153_956_944_680_412_240,
            ),
            x,
        ),
        4_385_272_521_454_847_904_659_076_985_693_276 << 96,
    )

    # We leave `p` in the "2**192" base so that we do not have to scale it up
    # again for the division.
    q: int256 = unsafe_add(
        unsafe_mul(unsafe_sub(x, 2_855_989_394_907_223_263_936_484_059_900), x) >> 96,
        50_020_603_652_535_783_019_961_831_881_945,
    )
    q = unsafe_sub(unsafe_mul(q, x) >> 96, 533_845_033_583_426_703_283_633_433_725_380)
    q = unsafe_add(unsafe_mul(q, x) >> 96, 3_604_857_256_930_695_427_073_651_918_091_429)
    q = unsafe_sub(unsafe_mul(q, x) >> 96, 14_423_608_567_350_463_180_887_372_962_807_573)
    q = unsafe_add(unsafe_mul(q, x) >> 96, 26_449_188_498_355_588_339_934_803_723_976_023)

    # The polynomial `q` has no zeros in the range because all its roots are complex.
    # No scaling is required, as `p` is already "2**96" too large. Also,
    # `r` is in the range "(0.09, 0.25) * 2**96" after the division.
    r: int256 = unsafe_div(p, q)

    # To finalise the calculation, we have to multiply `r` by:
    #   - the scale factor "s = ~6.031367120",
    #   - the factor "2**k" from the range reduction, and
    #   - the factor "1e18 / 2**96" for the base conversion.
    # We do this all at once, with an intermediate result in "2**213" base,
    # so that the final right shift always gives a positive value.

    # Note that to circumvent Vyper's safecast feature for the potentially
    # negative parameter value `r`, we first convert `r` to `bytes32` and
    # subsequently to `uint256`. Remember that the EVM default behaviour is
    # to use two's complement representation to handle signed integers.
    return convert(
        unsafe_mul(
            convert(convert(r, bytes32), uint256), 3_822_833_074_963_236_453_042_738_258_902_158_003_155_416_615_667
        )
        >> convert(unsafe_sub(195, k), uint256),
        int256,
    )
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function ema_tvl() view returns (uint256[])"]} method="ema_tvl" contractName="AggregateStablePrice4" />

</Example>

::::

### `last_tvl`
::::description[`AggregateStablePrice4.last_tvl(arg0: uint256) -> uint256: view`]

Getter for the TVL of a price source stored at the last checkpoint. Only used for legacy pools, whose TVL is smoothed by this contract; for NG pools the live `D_oracle()` is used instead.

| Input  | Type      | Description               |
| ------ | --------- | ------------------------- |
| `arg0` | `uint256` | Index of the price source |

Returns: stored TVL (`uint256`).

<SourceCode>

```vyper
MAX_PAIRS: constant(uint256) = 20
last_tvl: public(uint256[MAX_PAIRS])

@internal
def _price_w() -> uint256:
    if self.last_timestamp == block.timestamp:
        return self.last_price
    else:
        ema_tvl: DynArray[uint256, MAX_PAIRS] = self._ema_tvl()
        self.last_timestamp = block.timestamp
        for i: uint256 in range(len(ema_tvl), bound=MAX_PAIRS):
            self.last_tvl[i] = ema_tvl[i]
        p: uint256 = self._price(ema_tvl)
        self.last_price = p
        return p
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function last_tvl(uint256) view returns (uint256)"]} method="last_tvl" args={["0"]} labels={["arg0"]} contractName="AggregateStablePrice4" />

</Example>

::::

### `tvl_ma_time`
::::description[`AggregateStablePrice4.tvl_ma_time() -> uint256: view`]

Getter for the EMA time window, in seconds, used to smooth the TVL of legacy pools. Initialized to `50_000` (~13.9 hours) at deployment; can be changed with `set_tvl_ma_time`.

Returns: EMA time window in seconds (`uint256`).

<SourceCode>

```vyper
tvl_ma_time: public(uint256)  # s, EMA window of legacy pool TVL
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function tvl_ma_time() view returns (uint256)"]} method="tvl_ma_time" contractName="AggregateStablePrice4" />

</Example>

::::

### `set_tvl_ma_time`
::::description[`AggregateStablePrice4.set_tvl_ma_time(_tvl_ma_time: uint256)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the contract. The `admin` is the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968), so changes go through a Curve DAO vote.
:::

Function to set the EMA time window for legacy pool TVLs. Sources are checkpointed first, so the new window only applies from now on. The value must be greater than zero and at most `MAX_TVL_MA_TIME` (30 days).

| Input          | Type      | Description               |
| -------------- | --------- | ------------------------- |
| `_tvl_ma_time` | `uint256` | New EMA window in seconds |

Emits: `SetTvlMaTime` event.

<SourceCode>

```vyper
event SetTvlMaTime:
    tvl_ma_time: uint256

MAX_TVL_MA_TIME: constant(uint256) = 30 * 86400  # s
tvl_ma_time: public(uint256)  # s, EMA window of legacy pool TVL

@external
def set_tvl_ma_time(_tvl_ma_time: uint256):
    assert msg.sender == self.admin, "only admin"
    assert _tvl_ma_time > 0, "zero ma time"
    assert _tvl_ma_time <= MAX_TVL_MA_TIME, "ma time too high"
    self._price_w()
    self.tvl_ma_time = _tvl_ma_time
    log SetTvlMaTime(tvl_ma_time=_tvl_ma_time)

@internal
def _price_w() -> uint256:
    if self.last_timestamp == block.timestamp:
        return self.last_price
    else:
        ema_tvl: DynArray[uint256, MAX_PAIRS] = self._ema_tvl()
        self.last_timestamp = block.timestamp
        for i: uint256 in range(len(ema_tvl), bound=MAX_PAIRS):
            self.last_tvl[i] = ema_tvl[i]
        p: uint256 = self._price(ema_tvl)
        self.last_price = p
        return p
```

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.set_tvl_ma_time(86400)
```

</Example>

::::

### `min_liquidity`
::::description[`AggregateStablePrice4.min_liquidity() -> uint256: view`]

Getter for the minimum TVL a price source needs to be considered active. Sources below this threshold are ignored. Initialized to `100_000 * 10**18` at deployment.

Returns: minimum TVL (`uint256`).

<SourceCode>

```vyper
min_liquidity: public(uint256)

@internal
@view
def _active_sources(
    tvls: DynArray[uint256, MAX_PAIRS]
) -> (DynArray[uint256, MAX_PAIRS], DynArray[uint256, MAX_PAIRS]):
    min_liquidity: uint256 = self.min_liquidity
    prices: DynArray[uint256, MAX_PAIRS] = []
    D: DynArray[uint256, MAX_PAIRS] = []
    for i: uint256 in range(len(tvls), bound=MAX_PAIRS):
        # Only sufficiently deep pools participate in price aggregation.
        if tvls[i] >= min_liquidity:
            prices.append(self._get_p(self.price_pairs[i]))
            D.append(tvls[i])

    return prices, D
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function min_liquidity() view returns (uint256)"]} method="min_liquidity" contractName="AggregateStablePrice4" />

</Example>

::::

### `set_min_liquidity`
::::description[`AggregateStablePrice4.set_min_liquidity(_min_liquidity: uint256)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the contract. The `admin` is the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968), so changes go through a Curve DAO vote.
:::

Function to set the minimum TVL for a price source to be active. The value must be greater than zero.

| Input            | Type      | Description                  |
| ---------------- | --------- | ---------------------------- |
| `_min_liquidity` | `uint256` | New minimum TVL (WAD-scaled) |

Emits: `SetMinLiquidity` event.

<SourceCode>

```vyper
event SetMinLiquidity:
    min_liquidity: uint256

min_liquidity: public(uint256)

@external
def set_min_liquidity(_min_liquidity: uint256):
    assert msg.sender == self.admin, "only admin"
    # A zero threshold would activate empty sources and break the weighted average.
    assert _min_liquidity > 0, "zero min liquidity"
    self.min_liquidity = _min_liquidity
    log SetMinLiquidity(min_liquidity=_min_liquidity)
```

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.set_min_liquidity(500000000000000000000000)
```

</Example>

::::


---

## Weighting Parameters

### `sigma`
::::description[`AggregateStablePrice4.sigma() -> uint256: view`]

Getter for `sigma`, the width of the exponential penalty applied to sources whose price deviates from the reference price. A smaller `sigma` penalizes deviations more strongly. Set in the constructor and adjustable with `set_sigma`.

Returns: sigma (`uint256`).

<SourceCode>

```vyper
sigma: public(uint256)
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function sigma() view returns (uint256)"]} method="sigma" contractName="AggregateStablePrice4" />

</Example>

::::

### `set_sigma`
::::description[`AggregateStablePrice4.set_sigma(_sigma: uint256)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the contract. The `admin` is the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968), so changes go through a Curve DAO vote.
:::

Function to set `sigma`. The value must be within `[MIN_SIGMA, MAX_SIGMA]`, i.e. between `10**9` and `10**18`.

| Input    | Type      | Description                  |
| -------- | --------- | ---------------------------- |
| `_sigma` | `uint256` | New sigma value (WAD-scaled) |

Emits: `SetSigma` event.

<SourceCode>

<Tabs>
<TabItem value="AggregateStablePrice4.vy" label="AggregateStablePrice4.vy">

```vyper
@external
def set_sigma(_sigma: uint256):
    assert msg.sender == self.admin, "only admin"
    weighted_price.set_sigma(_sigma)
```

</TabItem>
<TabItem value="weighted_price.vy" label="weighted_price.vy">

```vyper
event SetSigma:
    sigma: uint256

MIN_SIGMA: constant(uint256) = 10**9
MAX_SIGMA: constant(uint256) = WAD
sigma: public(uint256)

@internal
def set_sigma(_sigma: uint256):
    assert MIN_SIGMA <= _sigma and _sigma <= MAX_SIGMA, "bad sigma value"
    self.sigma = _sigma
    log SetSigma(sigma=_sigma)
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.set_sigma(2000000000000000)
```

</Example>

::::

### `share_cap`
::::description[`AggregateStablePrice4.share_cap() -> uint256: view`]

Getter for the share cap currently applied to active sources: `custom_share_cap` if it is set, otherwise `default_cap` for the current number of active sources.

Returns: effective share cap (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="AggregateStablePrice4.vy" label="AggregateStablePrice4.vy">

```vyper
@external
@view
def share_cap() -> uint256:
    return capped_share.share_cap(self._n_active_sources(self._ema_tvl()))

@internal
@view
def _n_active_sources(tvls: DynArray[uint256, MAX_PAIRS]) -> uint256:
    min_liquidity: uint256 = self.min_liquidity
    n_active: uint256 = 0
    for tvl: uint256 in tvls:
        if tvl >= min_liquidity:
            n_active += 1
    return n_active

@internal
@view
def _ema_tvl() -> DynArray[uint256, MAX_PAIRS]:
    tvls: DynArray[uint256, MAX_PAIRS] = []
    last_timestamp: uint256 = self.last_timestamp

    # alpha = exp(-dt / tvl_ma_time), WAD-scaled.
    # EMA = current_tvl * (1 - alpha) + last_tvl * alpha.
    alpha: uint256 = WAD
    if last_timestamp < block.timestamp:
        dt: uint256 = block.timestamp - last_timestamp
        alpha = convert(math._wad_exp(-convert(dt * WAD // self.tvl_ma_time, int256)), uint256)
    n_price_pairs: uint256 = self.n_price_pairs

    for i: uint256 in range(n_price_pairs, bound=MAX_PAIRS):
        price_pair: PricePair = self.price_pairs[i]
        tvl: uint256 = 0
        if price_pair.is_ng:
            tvl = staticcall price_pair.pool.D_oracle()
        else:
            tvl = self.last_tvl[i]
            if alpha != WAD:
                new_tvl: uint256 = self._legacy_tvl(price_pair.pool)
                tvl = (new_tvl * (WAD - alpha) + tvl * alpha) // WAD
        tvls.append(tvl)

    return tvls
```

</TabItem>
<TabItem value="capped_share.vy" label="capped_share.vy">

```vyper
custom_share_cap: public(uint256)

@internal
@view
def share_cap(n_active: uint256) -> uint256:
    max_share: uint256 = self.custom_share_cap
    if max_share == 0:
        max_share = self._default_cap(n_active)
    return max_share

@internal
@pure
def _default_cap(n_active: uint256) -> uint256:
    if n_active <= 1:
        return WAD
    elif n_active == 2:
        return 70 * (WAD // 100)  # 0.7
    elif n_active <= 5:
        return 45 * (WAD // 100)  # 0.45
    else:
        return 24 * (WAD // 100)  # 0.24
```

</TabItem>
<TabItem value="math.vy" label="math.vy (Snekmate 🐍)">

```vyper
@internal
@pure
def _wad_exp(x: int256) -> int256:
    # If the result is `< 1`, we return zero. This happens when we have the following:
    # "x <= (log(1e-18) * 1e18) ~ -4.15e19".
    if x <= -41_446_531_673_892_822_313:
        return empty(int256)

    # When the result is "> (2**255 - 1) / 1e18" we cannot represent it as a signed integer.
    # This happens when "x >= floor(log((2**255 - 1) / 1e18) * 1e18) ~ 135".
    assert x < 135_305_999_368_893_231_589, "math: wad_exp overflow"

    # `x` is now in the range "(-42, 136) * 1e18". Convert to "(-42, 136) * 2**96" for higher
    # intermediate precision and a binary base. This base conversion is a multiplication with
    # "1e18 / 2**96 = 5**18 / 2**78".
    x = unsafe_div(x << 78, 5 ** 18)

    # Reduce the range of `x` to "(-½ ln 2, ½ ln 2) * 2**96" by factoring out powers of two
    # so that "exp(x) = exp(x') * 2**k", where `k` is a signer integer. Solving this gives
    # "k = round(x / log(2))" and "x' = x - k * log(2)". Thus, `k` is in the range "[-61, 195]".
    k: int256 = unsafe_add(unsafe_div(x << 96, 54_916_777_467_707_473_351_141_471_128), 2 ** 95) >> 96
    x = unsafe_sub(x, unsafe_mul(k, 54_916_777_467_707_473_351_141_471_128))

    # Evaluate using a "(6, 7)"-term rational approximation. Since `p` is monic,
    # we will multiply by a scaling factor later.
    y: int256 = unsafe_add(
        unsafe_mul(unsafe_add(x, 1_346_386_616_545_796_478_920_950_773_328), x) >> 96,
        57_155_421_227_552_351_082_224_309_758_442,
    )
    p: int256 = unsafe_add(
        unsafe_mul(
            unsafe_add(
                unsafe_mul(unsafe_sub(unsafe_add(y, x), 94_201_549_194_550_492_254_356_042_504_812), y) >> 96,
                28_719_021_644_029_726_153_956_944_680_412_240,
            ),
            x,
        ),
        4_385_272_521_454_847_904_659_076_985_693_276 << 96,
    )

    # We leave `p` in the "2**192" base so that we do not have to scale it up
    # again for the division.
    q: int256 = unsafe_add(
        unsafe_mul(unsafe_sub(x, 2_855_989_394_907_223_263_936_484_059_900), x) >> 96,
        50_020_603_652_535_783_019_961_831_881_945,
    )
    q = unsafe_sub(unsafe_mul(q, x) >> 96, 533_845_033_583_426_703_283_633_433_725_380)
    q = unsafe_add(unsafe_mul(q, x) >> 96, 3_604_857_256_930_695_427_073_651_918_091_429)
    q = unsafe_sub(unsafe_mul(q, x) >> 96, 14_423_608_567_350_463_180_887_372_962_807_573)
    q = unsafe_add(unsafe_mul(q, x) >> 96, 26_449_188_498_355_588_339_934_803_723_976_023)

    # The polynomial `q` has no zeros in the range because all its roots are complex.
    # No scaling is required, as `p` is already "2**96" too large. Also,
    # `r` is in the range "(0.09, 0.25) * 2**96" after the division.
    r: int256 = unsafe_div(p, q)

    # To finalise the calculation, we have to multiply `r` by:
    #   - the scale factor "s = ~6.031367120",
    #   - the factor "2**k" from the range reduction, and
    #   - the factor "1e18 / 2**96" for the base conversion.
    # We do this all at once, with an intermediate result in "2**213" base,
    # so that the final right shift always gives a positive value.

    # Note that to circumvent Vyper's safecast feature for the potentially
    # negative parameter value `r`, we first convert `r` to `bytes32` and
    # subsequently to `uint256`. Remember that the EVM default behaviour is
    # to use two's complement representation to handle signed integers.
    return convert(
        unsafe_mul(
            convert(convert(r, bytes32), uint256), 3_822_833_074_963_236_453_042_738_258_902_158_003_155_416_615_667
        )
        >> convert(unsafe_sub(195, k), uint256),
        int256,
    )
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function share_cap() view returns (uint256)"]} method="share_cap" contractName="AggregateStablePrice4" />

</Example>

::::

### `custom_share_cap`
::::description[`AggregateStablePrice4.custom_share_cap() -> uint256: view`]

Getter for the custom share cap set by the admin. `0` means no custom cap is set and the default cap schedule applies.

Returns: custom share cap (`uint256`).

<SourceCode>

```vyper
custom_share_cap: public(uint256)
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function custom_share_cap() view returns (uint256)"]} method="custom_share_cap" contractName="AggregateStablePrice4" />

</Example>

::::

### `default_cap`
::::description[`AggregateStablePrice4.default_cap(n_active: uint256) -> uint256: pure`]

Getter for the default share cap for a given number of active sources: 100% for 0–1 sources, 70% for 2, 45% for 3–5 and 24% for 6 or more.

| Input      | Type      | Description                    |
| ---------- | --------- | ------------------------------ |
| `n_active` | `uint256` | Number of active price sources |

Returns: default share cap (`uint256`).

<SourceCode>

```vyper
@external
@pure
def default_cap(n_active: uint256) -> uint256:
    return self._default_cap(n_active)

@internal
@pure
def _default_cap(n_active: uint256) -> uint256:
    if n_active <= 1:
        return WAD
    elif n_active == 2:
        return 70 * (WAD // 100)  # 0.7
    elif n_active <= 5:
        return 45 * (WAD // 100)  # 0.45
    else:
        return 24 * (WAD // 100)  # 0.24
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function default_cap(uint256) pure returns (uint256)"]} method="default_cap" args={["4"]} labels={["n_active"]} contractName="AggregateStablePrice4" />

</Example>

::::

### `set_share_cap`
::::description[`AggregateStablePrice4.set_share_cap(_share_cap: uint256)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the contract. The `admin` is the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968), so changes go through a Curve DAO vote.
:::

Function to set a custom share cap that overrides the default schedule. Must be `0` (use the default schedule) or between `MIN_SHARE` (1%) and `10**18` (100%). A cap at or below `1 / n_active` makes all active sources equally weighted.

| Input        | Type      | Description                                        |
| ------------ | --------- | -------------------------------------------------- |
| `_share_cap` | `uint256` | New share cap (WAD-scaled), or `0` for the default |

Emits: `SetShareCap` event.

<SourceCode>

<Tabs>
<TabItem value="AggregateStablePrice4.vy" label="AggregateStablePrice4.vy">

```vyper
@external
def set_share_cap(_share_cap: uint256):
    assert msg.sender == self.admin, "only admin"
    capped_share.set_custom_share_cap(_share_cap)
```

</TabItem>
<TabItem value="capped_share.vy" label="capped_share.vy">

```vyper
event SetShareCap:
    share_cap: uint256

MIN_SHARE: constant(uint256) = WAD // 100  # 1%
custom_share_cap: public(uint256)

@internal
def set_custom_share_cap(_share_cap: uint256):
    assert _share_cap == 0 or _share_cap >= MIN_SHARE, "share cap too low"
    assert _share_cap <= WAD, "share cap too high"
    self.custom_share_cap = _share_cap
    log SetShareCap(share_cap=_share_cap)
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.set_share_cap(400000000000000000)
```

</Example>

::::


---

## Price Pairs

### `price_pairs`
::::description[`AggregateStablePrice4.price_pairs(arg0: uint256) -> PricePair: view`]

Getter for a price source by index. Each entry holds the pool address, whether the pool's price must be inverted (`is_inverse`, crvUSD is `coins(0)`), and whether it is a StableSwap-NG pool (`is_ng`). Removing a source moves the last entry into the freed slot, so indices can change.

| Input  | Type      | Description               |
| ------ | --------- | ------------------------- |
| `arg0` | `uint256` | Index of the price source |

Returns: price source (`PricePair`).

<SourceCode>

```vyper
struct PricePair:
    pool: Stableswap
    is_inverse: bool
    is_ng: bool

MAX_PAIRS: constant(uint256) = 20
price_pairs: public(PricePair[MAX_PAIRS])
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function price_pairs(uint256) view returns (tuple(address pool, bool is_inverse, bool is_ng))"]} method="price_pairs" args={["0"]} labels={["arg0"]} contractName="AggregateStablePrice4" />

</Example>

::::

### `n_price_pairs`
::::description[`AggregateStablePrice4.n_price_pairs() -> uint256: view`]

Getter for the number of price sources. Includes sources that are currently inactive because their TVL is below `min_liquidity`.

Returns: number of price sources (`uint256`).

<SourceCode>

```vyper
n_price_pairs: public(uint256)
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function n_price_pairs() view returns (uint256)"]} method="n_price_pairs" contractName="AggregateStablePrice4" />

</Example>

::::

### `add_price_pair`
::::description[`AggregateStablePrice4.add_price_pair(_pool: Stableswap)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the contract. The `admin` is the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968), so changes go through a Curve DAO vote.
:::

Function to add a pool as a price source. The pool must be a two-coin StableSwap pool with crvUSD as `coins(0)` or `coins(1)`. A pool is classified as NG if a static call to `price_oracle(uint256)` succeeds. Before the pool is stored, its price and TVL are read through the same paths `price()` uses, so an incompatible pool reverts here instead of breaking price reads later. Existing sources are checkpointed first. A legacy pool starts from zero stored TVL and phases in through the EMA; any pool stays inactive until its TVL reaches `min_liquidity`. At most `MAX_PAIRS` (20) sources can be added.

| Input   | Type         | Description                   |
| ------- | ------------ | ----------------------------- |
| `_pool` | `Stableswap` | Pool to add as a price source |

Emits: `AddPricePair` event.

<SourceCode>

```vyper
event AddPricePair:
    n: uint256
    pool: indexed(Stableswap)
    is_inverse: bool
    is_ng: bool

interface Stableswap:
    def price_oracle(i: uint256 = 0) -> uint256: view
    def coins(i: uint256) -> address: view
    def get_virtual_price() -> uint256: view
    def totalSupply() -> uint256: view
    def D_oracle() -> uint256: view

struct PricePair:
    pool: Stableswap
    is_inverse: bool
    is_ng: bool

STABLECOIN: immutable(address)
price_pairs: public(PricePair[MAX_PAIRS])
n_price_pairs: public(uint256)
price_pair_i: HashMap[Stableswap, uint256]  # 1 + index of pool in price_pairs

@external
def add_price_pair(_pool: Stableswap):
    assert msg.sender == self.admin, "only admin"
    assert self.price_pair_i[_pool] == 0, "pool already added"
    self._price_w()
    n: uint256 = self.n_price_pairs

    price_pair: PricePair = empty(PricePair)
    price_pair.pool = _pool
    success: bool = False
    response: Bytes[32] = b""
    success, response = raw_call(
        _pool.address,
        abi_encode(convert(0, uint256), method_id=method_id("price_oracle(uint256)")),
        max_outsize=32,
        is_static_call=True,
        revert_on_failure=False,
    )
    if success and len(response) == 32:
        price_pair.is_ng = True
    coins: address[2] = [staticcall _pool.coins(0), staticcall _pool.coins(1)]
    if coins[0] == STABLECOIN:
        price_pair.is_inverse = True
    else:
        assert coins[1] == STABLECOIN, "not stablecoin pair"
    # Exercise the same read paths as `price()` before storing the source.
    assert self._get_p(price_pair) > 0, "bad price"
    tvl: uint256 = staticcall _pool.D_oracle() if price_pair.is_ng else self._legacy_tvl(_pool)
    # `tvl` is read only to validate the interface. A legacy source starts from
    # zero stored TVL and phases in through the EMA, so liquidity supplied around
    # registration cannot seed its weight; NG sources read `D_oracle()` directly.
    self.price_pairs[n] = price_pair  # dev: too many pairs
    self.n_price_pairs = n + 1
    self.price_pair_i[_pool] = n + 1
    log AddPricePair(
        n=n,
        pool=_pool,
        is_inverse=price_pair.is_inverse,
        is_ng=price_pair.is_ng,
    )

@internal
@view
def _get_p(price_pair: PricePair) -> uint256:
    p: uint256 = 0
    if price_pair.is_ng:
        p = staticcall price_pair.pool.price_oracle(0)
    else:
        p = staticcall price_pair.pool.price_oracle()
    if price_pair.is_inverse:
        p = 10**36 // p
    return p

@internal
@view
def _legacy_tvl(pool: Stableswap) -> uint256:
    supply: uint256 = staticcall pool.totalSupply()
    if supply == 0:
        return 0
    return supply * (staticcall pool.get_virtual_price()) // WAD

@internal
def _price_w() -> uint256:
    if self.last_timestamp == block.timestamp:
        return self.last_price
    else:
        ema_tvl: DynArray[uint256, MAX_PAIRS] = self._ema_tvl()
        self.last_timestamp = block.timestamp
        for i: uint256 in range(len(ema_tvl), bound=MAX_PAIRS):
            self.last_tvl[i] = ema_tvl[i]
        p: uint256 = self._price(ema_tvl)
        self.last_price = p
        return p
```

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.add_price_pair("0x4DEcE678ceceb27446b35C672dC7d61F30bAD69E")
```

</Example>

::::

### `remove_price_pair`
::::description[`AggregateStablePrice4.remove_price_pair(_pool: Stableswap)`]

:::guard[Guarded Method]
This function is callable by the `admin` of the contract (the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968), i.e. the Curve DAO) without limit, and by the `emergency_admin` (the [EmergencyDAO](https://etherscan.io/address/0x467947EE34aF926cF1DCac093870f613C96B1E0c)) as many times as `emergency_remove_count` allows.
:::

Function to remove a price source by its pool address. The `admin` can remove any number of sources. The `emergency_admin` can also call it, but each removal consumes one unit of `emergency_remove_count` and reverts when none are left. If the removed source is not the last one, the last source is moved into its slot.

| Input   | Type         | Description                        |
| ------- | ------------ | ---------------------------------- |
| `_pool` | `Stableswap` | Pool of the price source to remove |

Emits: `RemovePricePair` event, and `MovePricePair` event if another source was moved into the freed slot.

<SourceCode>

```vyper
event RemovePricePair:
    n: uint256
    pool: indexed(Stableswap)

event MovePricePair:
    n_from: uint256
    n_to: uint256

price_pairs: public(PricePair[MAX_PAIRS])
n_price_pairs: public(uint256)
price_pair_i: HashMap[Stableswap, uint256]  # 1 + index of pool in price_pairs
last_tvl: public(uint256[MAX_PAIRS])
emergency_remove_count: public(uint256)

@external
def remove_price_pair(_pool: Stableswap):
    if msg.sender == self.admin:
        # Checking admin first, so admin==emergency_admin case
        # does not create issues with remove counter
        pass
    else:
        assert msg.sender == self.emergency_admin, "only admin"
        self.emergency_remove_count -= 1  # dev: no emergency removals

    n: uint256 = self.price_pair_i[_pool] - 1  # dev: pool not found
    n_max: uint256 = self.n_price_pairs - 1
    if n < n_max:
        self.price_pairs[n] = self.price_pairs[n_max]
        self.last_tvl[n] = self.last_tvl[n_max]
        self.price_pair_i[self.price_pairs[n].pool] = n + 1
        log MovePricePair(n_from=n_max, n_to=n)
    # Clear the vacated tail slot so public getters do not expose stale data.
    self.price_pairs[n_max] = empty(PricePair)
    self.last_tvl[n_max] = 0
    self.n_price_pairs = n_max
    self.price_pair_i[_pool] = 0
    log RemovePricePair(n=n, pool=_pool)
```

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.remove_price_pair("0x4DEcE678ceceb27446b35C672dC7d61F30bAD69E")
```

</Example>

::::


---

## Emergency Admin

The `emergency_admin` can remove a misbehaving price source without waiting for a DAO vote. The number of such removals is limited by `emergency_remove_count`, which only the `admin` can set.

### `emergency_admin`
::::description[`AggregateStablePrice4.emergency_admin() -> address: view`]

Getter for the emergency admin. This is the [EmergencyDAO](https://etherscan.io/address/0x467947EE34aF926cF1DCac093870f613C96B1E0c).

Returns: emergency admin (`address`).

<SourceCode>

```vyper
emergency_admin: public(address)
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function emergency_admin() view returns (address)"]} method="emergency_admin" contractName="AggregateStablePrice4" />

</Example>

::::

### `emergency_remove_count`
::::description[`AggregateStablePrice4.emergency_remove_count() -> uint256: view`]

Getter for the number of price sources the `emergency_admin` may still remove. Each emergency removal decrements it by one.

Returns: remaining emergency removals (`uint256`).

<SourceCode>

```vyper
emergency_remove_count: public(uint256)
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function emergency_remove_count() view returns (uint256)"]} method="emergency_remove_count" contractName="AggregateStablePrice4" />

</Example>

::::

### `set_emergency_admin`
::::description[`AggregateStablePrice4.set_emergency_admin(_emergency_admin: address)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the contract. The `admin` is the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968), so changes go through a Curve DAO vote.
:::

Function to set a new emergency admin.

| Input              | Type      | Description         |
| ------------------ | --------- | ------------------- |
| `_emergency_admin` | `address` | New emergency admin |

Emits: `SetEmergencyAdmin` event.

<SourceCode>

```vyper
event SetEmergencyAdmin:
    emergency_admin: address

emergency_admin: public(address)

@external
def set_emergency_admin(_emergency_admin: address):
    assert msg.sender == self.admin, "only admin"
    self.emergency_admin = _emergency_admin
    log SetEmergencyAdmin(emergency_admin=_emergency_admin)
```

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.set_emergency_admin("0x467947EE34aF926cF1DCac093870f613C96B1E0c")
```

</Example>

::::

### `set_emergency_remove_count`
::::description[`AggregateStablePrice4.set_emergency_remove_count(_emergency_remove_count: uint256)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the contract. The `admin` is the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968), so changes go through a Curve DAO vote.
:::

Function to set how many price sources the `emergency_admin` may remove. The value replaces the current count rather than adding to it.

| Input                     | Type      | Description                            |
| ------------------------- | --------- | -------------------------------------- |
| `_emergency_remove_count` | `uint256` | Number of permitted emergency removals |

Emits: `SetEmergencyRemoveCount` event.

<SourceCode>

```vyper
event SetEmergencyRemoveCount:
    emergency_remove_count: uint256

emergency_remove_count: public(uint256)

@external
def set_emergency_remove_count(_emergency_remove_count: uint256):
    assert msg.sender == self.admin, "only admin"
    self.emergency_remove_count = _emergency_remove_count
    log SetEmergencyRemoveCount(emergency_remove_count=_emergency_remove_count)
```

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.set_emergency_remove_count(2)
```

</Example>

::::


---

## Contract Ownership

### `admin`
::::description[`AggregateStablePrice4.admin() -> address: view`]

Getter for the admin of the contract. The admin can add and remove price sources and change all parameters. This is the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968).

Returns: admin (`address`).

<SourceCode>

```vyper
admin: public(address)
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function admin() view returns (address)"]} method="admin" contractName="AggregateStablePrice4" />

</Example>

::::

### `set_admin`
::::description[`AggregateStablePrice4.set_admin(_admin: address)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the contract. The `admin` is the [CurveOwnershipAgent](https://etherscan.io/address/0x40907540d8a6C65c637785e8f8B742ae6b0b9968), so changes go through a Curve DAO vote.
:::

Function to set a new admin.

| Input    | Type      | Description |
| -------- | --------- | ----------- |
| `_admin` | `address` | New admin   |

Emits: `SetAdmin` event.

<SourceCode>

```vyper
event SetAdmin:
    admin: address

admin: public(address)

@external
def set_admin(_admin: address):
    assert msg.sender == self.admin, "only admin"
    self.admin = _admin
    log SetAdmin(admin=_admin)
```

</SourceCode>

<Example>

```shell
>>> AggregateStablePrice4.set_admin("0x40907540d8a6C65c637785e8f8B742ae6b0b9968")
```

</Example>

::::


---

## Other Methods

### `stablecoin`
::::description[`AggregateStablePrice4.stablecoin() -> address: view`]

Getter for the stablecoin whose price is aggregated. This is crvUSD.

Returns: stablecoin (`address`).

<SourceCode>

```vyper
STABLECOIN: immutable(address)

@external
@view
def stablecoin() -> address:
    return STABLECOIN
```

</SourceCode>

<Example>

<ContractCall address="0xA6648aDb4227314073C263DeABFa245098d0F939" abi={["function stablecoin() view returns (address)"]} method="stablecoin" contractName="AggregateStablePrice4" />

</Example>

::::

---

## Backward Compatibility

The `AggregatorPoolAdapter` contract **wraps this aggregator in the interface of a StableSwap pool**. Older price aggregators ([v3](./price-aggregator.md), [v2](./price-aggregator-old.md) and v1) can only take StableSwap pools as price sources; by adding this adapter as a price pair, they can read the v4 aggregated price without being redeployed.

:::vyper[`AggregatorPoolAdapter.vy`]

The source code for the `AggregatorPoolAdapter.vy` contract is verified on [Etherscan](https://etherscan.io/address/0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0#code). The contract is written in [Vyper](https://vyperlang.org/) version `0.4.3`.

The contract is deployed on :logos-ethereum: Ethereum at [`0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0`](https://etherscan.io/address/0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0). It wraps the `AggregateStablePrice4` contract documented on this page.

<ContractABI>

```json
[{"inputs":[{"name":"i","type":"uint256"}],"name":"coins","outputs":[{"name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"price_oracle","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[{"name":"i","type":"uint256"}],"name":"price_oracle","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"totalSupply","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"get_virtual_price","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"D_oracle","outputs":[{"name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"AGGREGATOR","outputs":[{"name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"STABLECOIN","outputs":[{"name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[{"name":"_aggregator","type":"address"}],"outputs":[],"stateMutability":"nonpayable","type":"constructor"}]
```

</ContractABI>

:::

### How It Works

The adapter has no state and no admin. It answers every call a legacy aggregator makes to a price source:

| Pool method           | Adapter returns                                   | Effect in a legacy aggregator                                      |
| --------------------- | ------------------------------------------------- | ------------------------------------------------------------------ |
| `coins(0)`            | `0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE`      | crvUSD is not `coins(0)`, so the price is not inverted             |
| `coins(1)`            | crvUSD                                            | The pair is accepted as a crvUSD pair                              |
| `price_oracle()`      | `AGGREGATOR.price()`                              | The v4 aggregated price is used as this source's price             |
| `price_oracle(0)`     | `AGGREGATOR.price()`                              | Same, for aggregators that detect the source as an NG pool         |
| `totalSupply()`       | `1_000_000 * 10**18`                              | Constant TVL, well above the legacy `MIN_LIQUIDITY` of `100_000 * 10**18` |
| `get_virtual_price()` | `10**18`                                          | TVL is not scaled                                                  |
| `D_oracle()`          | `1_000_000 * 10**18`                              | Constant TVL for aggregators that read NG pool TVL                 |

Because the adapter exposes `price_oracle(uint256)`, aggregators that detect NG pools (v3) register it as one and read `price_oracle(0)` and `D_oracle()`. Older versions read `price_oracle()` and `totalSupply()` (and, in v1, `get_virtual_price()`). Either way the source is always active and always reports the v4 price.

:::info
The adapter reports a fixed TVL of 1,000,000. If it is the **only** price pair of a legacy aggregator, that aggregator returns exactly the v4 price. If other pools remain as price pairs, the adapter is weighted against them as if it were a pool with 1,000,000 of TVL.
:::

The constructor checks that the aggregator address is not empty, that its `stablecoin()` is set and is not the placeholder address, and that `price()` is greater than zero.

<Dropdown title="Source code for the constructor">

```vyper
interface IAggregator:
    def price() -> uint256: view
    def stablecoin() -> address: view

WAD: constant(uint256) = 10**18
CONSTANT_SUPPLY: constant(uint256) = 1_000_000 * WAD
USD_PLACEHOLDER: constant(address) = 0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE
AGGREGATOR: public(immutable(IAggregator))
STABLECOIN: public(immutable(address))

@deploy
def __init__(_aggregator: IAggregator):
    assert _aggregator.address != empty(address), "zero aggregator"
    stablecoin: address = staticcall _aggregator.stablecoin()
    assert stablecoin != empty(address), "zero stablecoin"
    assert stablecoin != USD_PLACEHOLDER, "bad stablecoin"
    assert staticcall _aggregator.price() > 0, "bad price"
    AGGREGATOR = _aggregator
    STABLECOIN = stablecoin
```

</Dropdown>

### `coins`
::::description[`AggregatorPoolAdapter.coins(i: uint256) -> address: view`]

Getter for the coins of the emulated pool. Index `0` returns a placeholder address and index `1` returns crvUSD, so legacy aggregators register the adapter as a non-inverted crvUSD pair. Any other index reverts with `bad coin index`.

| Input | Type      | Description             |
| ----- | --------- | ----------------------- |
| `i`   | `uint256` | Coin index (`0` or `1`) |

Returns: coin address (`address`).

<SourceCode>

```vyper
USD_PLACEHOLDER: constant(address) = 0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE
STABLECOIN: public(immutable(address))

@external
@view
def coins(i: uint256) -> address:
    if i == 0:
        return USD_PLACEHOLDER
    elif i == 1:
        return STABLECOIN
    raise "bad coin index"
```

</SourceCode>

<Example>

<ContractCall address="0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0" abi={["function coins(uint256) view returns (address)"]} method="coins" args={["1"]} labels={["i"]} contractName="AggregatorPoolAdapter" />

</Example>

::::

### `price_oracle`
::::description[`AggregatorPoolAdapter.price_oracle(i: uint256 = 0) -> uint256: view`]

Getter for the price of the emulated pool. Returns the current aggregated crvUSD price from `AGGREGATOR.price()`. Can be called without an argument or with `i = 0`; any other index reverts with `bad index`.

| Input | Type      | Description                        |
| ----- | --------- | ---------------------------------- |
| `i`   | `uint256` | Price index, must be `0` (default) |

Returns: aggregated crvUSD price (`uint256`).

<SourceCode>

```vyper
interface IAggregator:
    def price() -> uint256: view
    def stablecoin() -> address: view

AGGREGATOR: public(immutable(IAggregator))

@external
@view
def price_oracle(i: uint256 = 0) -> uint256:
    assert i == 0, "bad index"
    return staticcall AGGREGATOR.price()
```

</SourceCode>

<Example>

<ContractCall address="0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0" abi={["function price_oracle() view returns (uint256)"]} method="price_oracle" contractName="AggregatorPoolAdapter" />

</Example>

::::

### `totalSupply`
::::description[`AggregatorPoolAdapter.totalSupply() -> uint256: view`]

Getter for the LP supply of the emulated pool. Always returns `CONSTANT_SUPPLY` (`1_000_000 * 10**18`), so legacy aggregators always treat the adapter as an active source.

Returns: constant supply (`uint256`).

<SourceCode>

```vyper
WAD: constant(uint256) = 10**18
CONSTANT_SUPPLY: constant(uint256) = 1_000_000 * WAD

@external
@view
def totalSupply() -> uint256:
    return CONSTANT_SUPPLY
```

</SourceCode>

<Example>

<ContractCall address="0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0" abi={["function totalSupply() view returns (uint256)"]} method="totalSupply" contractName="AggregatorPoolAdapter" />

</Example>

::::

### `get_virtual_price`
::::description[`AggregatorPoolAdapter.get_virtual_price() -> uint256: view`]

Getter for the virtual price of the emulated pool. Always returns `10**18`.

Returns: virtual price (`uint256`).

<SourceCode>

```vyper
WAD: constant(uint256) = 10**18

@external
@view
def get_virtual_price() -> uint256:
    return WAD
```

</SourceCode>

<Example>

<ContractCall address="0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0" abi={["function get_virtual_price() view returns (uint256)"]} method="get_virtual_price" contractName="AggregatorPoolAdapter" />

</Example>

::::

### `D_oracle`
::::description[`AggregatorPoolAdapter.D_oracle() -> uint256: view`]

Getter for the TVL of the emulated pool, as read by aggregators that treat the adapter as an NG pool. Always returns `CONSTANT_SUPPLY` (`1_000_000 * 10**18`).

Returns: constant TVL (`uint256`).

<SourceCode>

```vyper
WAD: constant(uint256) = 10**18
CONSTANT_SUPPLY: constant(uint256) = 1_000_000 * WAD

@external
@view
def D_oracle() -> uint256:
    return CONSTANT_SUPPLY
```

</SourceCode>

<Example>

<ContractCall address="0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0" abi={["function D_oracle() view returns (uint256)"]} method="D_oracle" contractName="AggregatorPoolAdapter" />

</Example>

::::
### `AGGREGATOR`
::::description[`AggregatorPoolAdapter.AGGREGATOR() -> IAggregator: view`]

Getter for the wrapped price aggregator. Set at deployment and immutable.

Returns: aggregator (`IAggregator`).

<SourceCode>

```vyper
AGGREGATOR: public(immutable(IAggregator))

@deploy
def __init__(_aggregator: IAggregator):
    assert _aggregator.address != empty(address), "zero aggregator"
    stablecoin: address = staticcall _aggregator.stablecoin()
    assert stablecoin != empty(address), "zero stablecoin"
    assert stablecoin != USD_PLACEHOLDER, "bad stablecoin"
    assert staticcall _aggregator.price() > 0, "bad price"
    AGGREGATOR = _aggregator
    STABLECOIN = stablecoin
```

</SourceCode>

<Example>

<ContractCall address="0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0" abi={["function AGGREGATOR() view returns (address)"]} method="AGGREGATOR" contractName="AggregatorPoolAdapter" />

</Example>

::::

### `STABLECOIN`
::::description[`AggregatorPoolAdapter.STABLECOIN() -> address: view`]

Getter for the stablecoin, read from `AGGREGATOR.stablecoin()` at deployment. This is crvUSD.

Returns: stablecoin (`address`).

<SourceCode>

```vyper
STABLECOIN: public(immutable(address))

@deploy
def __init__(_aggregator: IAggregator):
    assert _aggregator.address != empty(address), "zero aggregator"
    stablecoin: address = staticcall _aggregator.stablecoin()
    assert stablecoin != empty(address), "zero stablecoin"
    assert stablecoin != USD_PLACEHOLDER, "bad stablecoin"
    assert staticcall _aggregator.price() > 0, "bad price"
    AGGREGATOR = _aggregator
    STABLECOIN = stablecoin
```

</SourceCode>

<Example>

<ContractCall address="0xabf1A9a444Bf3508283FfD66148bE8721D3dD3c0" abi={["function STABLECOIN() view returns (address)"]} method="STABLECOIN" contractName="AggregatorPoolAdapter" />

</Example>

::::
