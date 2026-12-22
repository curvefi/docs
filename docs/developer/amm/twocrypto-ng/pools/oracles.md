import DocCard, { DocCardGrid } from '@site/src/components/DocCard'

# Twocrypto-NG Oracles

Twocrypto-NG pools contain built-in oracles that are updated by the pool itself. All prices are quoted as the price of the coin at index 1 in terms of the coin at index 0.

:::vyper[`Twocrypto.vy`]

The source code for the `Twocrypto.vy` contract can be found on [GitHub](https://github.com/curvefi/twocrypto-ng/blob/173ff54ea2a77c067cf31132487a169ee00f896f/contracts/main/Twocrypto.vy). The contract is written in [Vyper](https://vyperlang.org/) version `0.4.3`. The oracle extrapolation is done by the [`TwocryptoView`](../utility-contracts/views.md) contract.

The full pool reference, including the ABI, is on the [Twocrypto](twocrypto.md) page.

:::

<DocCardGrid>
  <DocCard title="price_oracle" link="#price_oracle" linkText="Jump to section">

An exponential moving-average (EMA) price oracle with a periodicity determined by `ma_time`. It returns the price of the coin at index 1 with regard to the coin at index 0.

  </DocCard>
  <DocCard title="lp_price" link="#lp_price" linkText="Jump to section">

The price of the pool's LP token in terms of the coin at index 0, derived from the virtual price and the EMA price oracle.

  </DocCard>
</DocCardGrid>

:::tip

To get the reverse price (the price of the coin at index 0 in terms of the coin at index 1), divide `10**36` by `price_oracle()`.

:::

---

## Price Oracle

The price oracle is an exponential moving average of the pool's spot price. Each update blends the last stored spot price into the previous oracle value, weighted by the time passed since the last update:

$$\alpha = e^{-\frac{t - t_{\text{last}}}{\text{ma\_time}}}$$

$$P_{\text{oracle}} = \min\left(\max\left(P_{\text{last}}, \frac{P_{\text{scale}}}{2}\right), 2 \cdot P_{\text{scale}}\right) \cdot (1 - \alpha) + P_{\text{oracle, prev}} \cdot \alpha$$

| Variable | Description |
| -------- | ----------- |
| $t$ | Timestamp of the current block. All transactions in a block share it, so the oracle can only be updated once per block. |
| $t_{\text{last}}$ | `last_timestamp`: when the oracle was last updated. |
| $\text{ma\_time}$ | Raw averaging time stored in the pool: the averaging time in seconds divided by $\ln(2)$. |
| $P_{\text{last}}$ | `last_prices`: the spot price stored after the last operation. |
| $P_{\text{scale}}$ | `price_scale`: the price around which liquidity is concentrated. |
| $P_{\text{oracle, prev}}$ | The previously stored oracle value. |
| $\alpha$ | Weight of the previous oracle value. The longer since the last update, the smaller it is. |

The spot price fed into the average is capped to between half and twice `price_scale`, which limits how far a single manipulated price can move the oracle.

The stored oracle value is only updated when the pool's state changes. [`price_oracle`](#price_oracle) and [`lp_price`](#lp_price) apply the formula up to the current block when they are called, so they always return a current value.

---

## Updating Oracles

The pool's internal `tweak_price` function updates the price oracle and `last_prices`, and conditionally adjusts `price_scale`. It is called after:

- [`exchange`](twocrypto.md#exchange) and [`exchange_received`](twocrypto.md#exchange_received)
- [`add_liquidity`](twocrypto.md#add_liquidity), except for the first deposit into an empty pool
- [`remove_liquidity_one_coin`](twocrypto.md#remove_liquidity_one_coin) and [`remove_liquidity_fixed_out`](twocrypto.md#remove_liquidity_fixed_out)

It is not called by [`remove_liquidity`](twocrypto.md#remove_liquidity), since balanced withdrawals do not change the price.

The oracle is updated at most **once per block**, in the first of these operations in the block. `last_prices` is updated by every one of them. For a full description of `tweak_price`, including rebalancing, see the [Twocrypto](twocrypto.md#tweak_price) page.

<SourceCode>

```vyper
@internal
def tweak_price(
    A_gamma: uint256[2],
    _xp: uint256[N_COINS],
    D: uint256,
    vp_preop: uint256,
) -> uint256:
    """
    @notice Updates price_oracle, last_price and conditionally adjusts
            price_scale. This is called whenever there is an unbalanced
            liquidity operation: _exchange, add_liquidity, or
            remove_liquidity_fixed_out.
    @dev Contains main liquidity rebalancing logic, by tweaking `price_scale`.
    @param A_gamma Array of A and gamma parameters.
    @param _xp Array of current balances.
    @param D New D value.
    @param vp_preop Virtual price before the current operation.
    @return uint256 The new price_scale.
    """

    # ---------------------------- Read storage ------------------------------

    price_oracle: uint256 = self.cached_price_oracle
    last_prices: uint256 = self.last_prices
    price_scale: uint256 = self.cached_price_scale
    rebalancing_params: uint256[3] = self._unpack_3(self.packed_rebalancing_params)
    # Contains: adjustment_step_min, adjustment_step_max, ma_time. -----^
    is_ramping: bool = self._is_ramping() # store as we bump the timestamp below
    policy: Policy = self.POLICY


    # ------------------ Update Price Oracle if needed -----------------------

    last_timestamp: uint256 = self.last_timestamp
    alpha: uint256 = 0
    if last_timestamp < block.timestamp:  # 0th index is for price_oracle.

        #   The moving average price oracle is calculated using the last_price
        #      of the trade at the previous block, and the price oracle logged
        #              before that trade. This can happen only once per block.

        # ------------------ Calculate moving average params -----------------

        alpha = staticcall MATH.wad_exp(
            -convert(
                unsafe_div(
                    unsafe_sub(block.timestamp, last_timestamp) * 10**18,
                    rebalancing_params[2]  # <----------------------- ma_time.
                ),
                int256,
            )
        )

        # ---------------------------------------------- Update price oracles.

        # ----------------- We cap state price that goes into the EMA with
        #                                                 2 x price_scale.
        price_oracle = unsafe_div(
            min(max(last_prices, unsafe_div(price_scale, 2)), 2 * price_scale) * (10**18 - alpha) +
            price_oracle * alpha,  # ^-------- Cap (both ways) spot price into EMA.
            10**18
        )

        self.cached_price_oracle = price_oracle
        self.last_timestamp = block.timestamp

    #  `price_oracle` is used further on to calculate its vector distance from
    # price_scale. This distance is used to calculate the amount of adjustment
    # to be done to the price_scale.
    # ------------------------------------------------------------------------

    # Here we update the spot price, please notice that this value is unsafe
    # and can be manipulated.
    last_prices = unsafe_div(
        staticcall MATH.get_p(_xp, D, A_gamma) * price_scale,
        10**18
    )
    self.last_prices = last_prices

    # ---------- Update profit numbers without price adjustment first --------

    # `totalSupply` might change during this function call.
    total_supply: uint256 = self.totalSupply

    # ===== donation shares (time release + add_liquidity throttling) =====
    donation_shares: uint256 = self._donation_shares()

    # locked_supply contains LP shares and unreleased donations
    locked_supply: uint256 = total_supply - donation_shares

    old_virtual_price: uint256 = self.virtual_price
    xcp: uint256 = self._xcp(D, price_scale)

    virtual_price: uint256 = 10**18 * xcp // total_supply

    # The operation must not decrease VP against the fresh pre-operation state.
    # During ramps this baseline is recomputed with current A/gamma, so passive
    # curve-shape drift between calls is not attributed to the user operation.
    # Outside ramps, cached VP is also a valid accounting baseline and must not
    # decrease.
    assert (
        virtual_price >= vp_preop and
        (is_ramping or virtual_price >= old_virtual_price)
    ), "virtual price decreased"

    # xcp_profit follows growth of virtual price. It can go down during A/gamma
    # ramps because the curve shape changes between operations.
    #
    # lp_xcp_profit is the LP-protected xcp-profit threshold, baseline included.
    # Successful rebalances must preserve:
    #
    #   new_virtual_price >= lp_xcp_profit
    #
    # During ramping losses, current virtual_price may temporarily fall below
    # lp_xcp_profit. That only disables rebalancing until enough profit or
    # donation boost appears.
    #
    # Admin fees are booked immediately into token-denominated admin_balances
    # and removed from AMM-owned balances. VP and xcp_profit therefore observe
    # net-of-admin growth.
    #
    # `reserved_profit_fraction` keeps legacy gross-profit semantics:
    #
    #   gross profit before admin booking = gross_profit
    #   reserved bucket                  = gross_profit * reserved_profit_fraction
    #   rebalance bucket                 = gross_profit * (1 - reserved_profit_fraction)
    #   admin tokens                     = reserved bucket * admin_fee
    #   LP reserve                       = reserved bucket * (1 - admin_fee)
    #
    # Since admin tokens are already outside VP/xcp, xcp_profit sees only:
    #
    #   net_growth = gross_profit * (1 - reserved_profit_fraction * admin_fee)
    #
    # So each positive net xcp-profit delta is converted back to the LP part of
    # the legacy gross reserve:
    #
    #   net_lp_reserve_fraction =
    #       reserved_profit_fraction * (1 - admin_fee) /
    #       (1 - reserved_profit_fraction * admin_fee)
    #
    # This conversion does not account admin fees in VP units. Admin fees are
    # already token balances outside xcp_profit. It only maps the legacy gross
    # configured reserve onto net-of-admin xcp-profit growth.

    old_xcp_profit: uint256 = self.xcp_profit
    xcp_profit: uint256 = old_xcp_profit
    lp_xcp_profit: uint256 = self.lp_xcp_profit

    if virtual_price > old_virtual_price:
        xcp_profit += unsafe_sub(virtual_price, old_virtual_price)
        # Recovery up to PRECISION is excluded from lp profit.
        if xcp_profit > PRECISION:
            d_profit: uint256 = unsafe_sub(
                xcp_profit,
                max(old_xcp_profit, PRECISION)
            )
            reserved_fraction: uint256 = self.reserved_profit_fraction
            admin_fee: uint256 = self.admin_fee
            lp_xcp_profit += unsafe_div(
                d_profit * reserved_fraction * (FEE_PRECISION - admin_fee),
                FEE_PRECISION * FEE_PRECISION - reserved_fraction * admin_fee # admin_fee is <=0.9
            )
    else: # virtual_price <= old_virtual_price:
        vp_delta: uint256 = unsafe_sub(old_virtual_price, virtual_price)
        xcp_profit -= vp_delta
        if lp_xcp_profit > PRECISION and vp_delta <= unsafe_sub(lp_xcp_profit, PRECISION):
            lp_xcp_profit = unsafe_sub(lp_xcp_profit, vp_delta)
        else:
            lp_xcp_profit = PRECISION

    self.lp_xcp_profit = lp_xcp_profit # vp_threshold can't go below 1
    self.xcp_profit = xcp_profit

    # ------------ Rebalance liquidity if there's enough profits to adjust it:

    # user_supply < total_supply => vp_boosted > virtual_price
    # by not accounting for donation shares, virtual_price is boosted leading to rebalance trigger
    # this is approximate condition that preliminary indicates readiness for rebalancing
    vp_boosted: uint256 = 10**18 * xcp // locked_supply
    assert vp_boosted >= virtual_price, "negative donation"
    if (vp_boosted  > lp_xcp_profit) and (block.timestamp > last_timestamp):
        #                                  ^ only rebalance once per block (first tx)
        p_policy: uint256 = 0
        if policy != empty(Policy):
            p_policy = staticcall policy.get_price_scale()

        # We only adjust prices if the selected target is far enough from
        # price_scale. The external policy can override the target, but the
        # actuation still uses the same min/max step limiter as the native path.
        # Policy semantics:
        #   p_policy == 0           => use native target (price_oracle)
        #   otherwise               => policy steer target, clamped to 20%
        #                              oracle deviation and step-limited natively.
        # A hold target (p_policy == price_scale) remains a hold while
        # price_scale is inside the oracle band; otherwise the band wins.
        target_price: uint256 = price_oracle
        if p_policy > 0:
            policy_bound: uint256 = unsafe_div(price_oracle, 5)
            target_price = min(
                max(p_policy, unsafe_sub(price_oracle, policy_bound)),
                price_oracle + policy_bound,
            )

        norm: uint256 = unsafe_div(
            target_price * PRECISION, price_scale
        )
        if norm > 10**18:
            norm = unsafe_sub(norm, 10**18)
        else:
            norm = unsafe_sub(10**18, norm)

        # if norm/5 exceeds adjustment_step_max, cap with adjustment_step_max
        adjustment_step: uint256 = min(
            unsafe_div(norm, 5), rebalancing_params[1]
        )  #                        ^------ adjustment_step_max.

        p_new: uint256 = price_scale
        if adjustment_step > rebalancing_params[0]:
            #                     ^------ adjustment_step_min
            # Move toward the selected target using the unified native step limiter.
            p_new = unsafe_div(
                price_scale * unsafe_sub(norm, adjustment_step) +
                adjustment_step * target_price,
                norm # <---- norm is non-zero and gt adjustment_step; unsafe = safe.
            )

        if p_new != price_scale:
        # Either policy or native logic trigger rebalance:

            # ---------------- Update stale xp (using price_scale) with p_new.

            xp: uint256[N_COINS] = [
                _xp[0],
                unsafe_div(_xp[1] * p_new, price_scale)
            ]

            # ------------------------------------------ Update D with new xp.
            new_D: uint256 = staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, 0)
            # --------------------------------------------- Calculate new xcp.
            new_xcp: uint256 = self._xcp(new_D, p_new)
            new_virtual_price: uint256 = 10**18 * new_xcp // total_supply

            donation_shares_to_burn: uint256 = 0
            # burn donations to get to old vp, but not below lp_xcp_profit
            goal_vp: uint256 = max(lp_xcp_profit, virtual_price)
            if new_virtual_price < goal_vp:
                # new_virtual_price is lower than virtual_price.
                # We attempt to boost virtual_price by burning some donation shares
                # This will result in more frequent rebalances.
                #
                #   vp(0)      = xcp /  total_supply          # no burn  -> lowest vp
                #   vp(B)      = xcp / (total_supply – B)     # burn B   -> higher vp
                #
                # Goal: find the *smallest* B such that
                #        vp(B) -> virtual_price (pre-rebalance value)
                #          B   <= donation_shares

                # what would be total supply with (old) virtual_price and new_xcp
                tweaked_supply: uint256 = 10**18 * new_xcp // goal_vp
                assert tweaked_supply < total_supply, "tweaked supply must shrink"
                donation_shares_to_burn = min(
                    unsafe_sub(total_supply, tweaked_supply), # burn the difference between supplies
                    donation_shares # but not more than we can burn (lp shares donation)
                )
                # update virtual price with the tweaked total supply
                new_virtual_price = 10**18 * new_xcp // (total_supply - donation_shares_to_burn)
                # we thus burn some donation shares to compensate for virtual price drop

            if (
                new_virtual_price > 10**18 and
                new_virtual_price >= lp_xcp_profit
                # only rebalance when the LP-protected xcp threshold is preserved
            ):
                self.D = new_D
                self.virtual_price = new_virtual_price
                self.cached_price_scale = p_new

                if donation_shares_to_burn > 0:
                    # Invariant to hold immediately after the burn (measured after protection):
                    #   _donation_shares()' = _donation_shares() - donation_shares_to_burn
                    # We shoud carry forward self.last_donation_release_ts to satisfy the invariant

                    # Get pre-burn state:
                    shares_unlocked: uint256 = self._donation_shares(False)     # time‑unlocked, ignores protection
                    shares_available: uint256 = donation_shares                 # available after protection (computed above self._donation_shares(True))

                    # Invariant: shares_available_new = shares_available - donation_shares_to_burn
                    # Definition: shares_available = shares_unlocked * (1 - protection) [Note: (1 - protection) = shares_available / shares_unlocked]

                    # To reduce shares_available_new by donation_shares_to_burn (B), we should reduce the shares_unlocked_new proportionally:
                    # shares_available_new = shares_available - B = shares_unlocked * (1 - protection) - B = (shares_unlocked - B/(1 - protection)) * (1 - protection)
                    # => shares_unlocked_new = shares_unlocked - B/(1 - protection) = shares_unlocked - B * shares_unlocked / shares_available

                    shares_unlocked_new: uint256 = shares_unlocked - donation_shares_to_burn * shares_unlocked // shares_available

                    #  Definition: shares_unlocked_new = new_total * new_elapsed // donation_duration
                    #  => new_elapsed = shares_unlocked_new * donation_duration // new_total

                    new_total: uint256 = self.donation_shares - donation_shares_to_burn
                    new_elapsed: uint256 = 0
                    if new_total > 0 and shares_unlocked_new > 0:
                        new_elapsed = (shares_unlocked_new * self.donation_duration) // new_total

                    # Apply the burn: update the state and shift the release timestamp
                    self.donation_shares = new_total
                    self.totalSupply -= donation_shares_to_burn
                    self.last_donation_release_ts = block.timestamp - new_elapsed

                self._assert_balance(xp, new_D, A_gamma[1])

                self._update_policy_state(
                    xp,
                    p_new,
                    price_oracle,
                    last_prices,
                    new_virtual_price,
                    xcp_profit,
                    new_D,
                    True,
                )

                return p_new

    # If we end up here price_scale was not adjusted. So we update the state
    # with the virtual price and D we calculated before attempting a rebalance.
    self.D = D
    self.virtual_price = virtual_price
    self._assert_balance(_xp, D, A_gamma[1])

    self._update_policy_state(
        _xp,
        price_scale,
        price_oracle,
        last_prices,
        virtual_price,
        xcp_profit,
        D,
        True,
    )
    return price_scale
```

</SourceCode>

---

## Oracle Methods

### `price_oracle`
::::description[`Twocrypto.price_oracle() -> uint256: view`]

Getter for the price oracle: the EMA of the spot price of the coin at index 1 in terms of the coin at index 0, extrapolated to the current block by [`TwocryptoView.price_oracle`](../utility-contracts/views.md#price_oracle). Reverts if called while the pool is in a reentrant call.

Returns: price oracle (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

```vyper
cached_price_scale: uint256  # <------------------------ Internal price scale.
cached_price_oracle: uint256  # <------- Price target given by moving average.

@external
@view
@nonreentrant
def price_oracle() -> uint256:
    """
    @notice Returns the oracle price of the coin at index `k` w.r.t the coin
            at index 0.
    @dev The oracle is an exponential moving average, with a periodicity
         determined by `self.ma_time`. The aggregated prices are cached state
         prices (dy/dx) calculated AFTER the latest trade.
    @return uint256 Price oracle value of kth coin.
    """
    return staticcall VIEW.price_oracle(
        self.cached_price_oracle,
        self.cached_price_scale,
        self,
    )
```

</TabItem>
<TabItem value="TwocryptoView.vy" label="TwocryptoView.vy">

```vyper
@external
@view
def price_oracle(
    price_oracle: uint256,
    price_scale: uint256,
    swap: address,
) -> uint256:
    return self._price_oracle(
        price_oracle,
        price_scale,
        swap,
    )

@internal
@view
def _price_oracle(
    price_oracle: uint256,
    price_scale: uint256,
    swap: address,
) -> uint256:
    last_prices_timestamp: uint256 = staticcall Curve(swap).last_timestamp()
    if last_prices_timestamp < block.timestamp:
        ma_time: uint256 = self._unpack_3(staticcall Curve(swap).packed_rebalancing_params())[2]
        alpha: uint256 = staticcall (staticcall Curve(swap).MATH()).wad_exp(
            -convert(
                unsafe_sub(block.timestamp, last_prices_timestamp) * 10**18 // ma_time,
                int256,
            )
        )

        last_prices: uint256 = staticcall Curve(swap).last_prices()
        return (
            min(max(last_prices, unsafe_div(price_scale, 2)), price_scale * 2) * (10**18 - alpha) +
            price_oracle * alpha
        ) // 10**18

    return price_oracle

@internal
@pure
def _unpack_3(_packed: uint256) -> uint256[3]:
    """
    @notice Unpacks a uint256 into 3 integers (values must be <= 10**18)
    @param val The uint256 to unpack
    @return The unpacked uint256[3]
    """
    return [
        (_packed >> 128) & 18446744073709551615,
        (_packed >> 64) & 18446744073709551615,
        _packed & 18446744073709551615,
    ]
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> Twocrypto.price_oracle()
```

</Example>

::::

### `lp_price`
::::description[`Twocrypto.lp_price() -> uint256: view`]

Function to calculate the price of the LP token in terms of the coin at index 0, as `2 * virtual_price * sqrt(price_oracle)`. The virtual price is computed from the current `D`, `price_scale` and `totalSupply`, and the price oracle is extrapolated to the current block. The calculation is done by [`TwocryptoView.lp_price`](../utility-contracts/views.md#lp_price). Reverts if called while the pool is in a reentrant call.

Returns: LP token price (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

```vyper
@external
@view
@nonreentrant
def lp_price() -> uint256:
    """
    @notice Calculates the current price of the LP token w.r.t coin at the
            0th index
    @return uint256 LP price.
    """
    return staticcall VIEW.lp_price(
        self.cached_price_oracle,
        self.cached_price_scale,
        self,
    )
```

</TabItem>
<TabItem value="TwocryptoView.vy" label="TwocryptoView.vy">

```vyper
@external
@view
def lp_price(
    price_oracle: uint256,
    price_scale: uint256,
    swap: address,
) -> uint256:
    virtual_price: uint256 = 10**18 * self._xcp(
        staticcall Curve(swap).D(),
        price_scale,
    ) // staticcall Curve(swap).totalSupply()
    return 2 * virtual_price * isqrt(
        self._price_oracle(
            price_oracle,
            price_scale,
            swap,
        ) * 10**18
    ) // 10**18

@internal
@pure
def _xcp(D: uint256, price_scale: uint256) -> uint256:
    return D * PRECISION // N_COINS // isqrt(PRECISION * price_scale)

@internal
@view
def _price_oracle(
    price_oracle: uint256,
    price_scale: uint256,
    swap: address,
) -> uint256:
    last_prices_timestamp: uint256 = staticcall Curve(swap).last_timestamp()
    if last_prices_timestamp < block.timestamp:
        ma_time: uint256 = self._unpack_3(staticcall Curve(swap).packed_rebalancing_params())[2]
        alpha: uint256 = staticcall (staticcall Curve(swap).MATH()).wad_exp(
            -convert(
                unsafe_sub(block.timestamp, last_prices_timestamp) * 10**18 // ma_time,
                int256,
            )
        )

        last_prices: uint256 = staticcall Curve(swap).last_prices()
        return (
            min(max(last_prices, unsafe_div(price_scale, 2)), price_scale * 2) * (10**18 - alpha) +
            price_oracle * alpha
        ) // 10**18

    return price_oracle
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> Twocrypto.lp_price()
```

</Example>

::::

### `last_prices`
::::description[`Twocrypto.last_prices() -> uint256: view`]

Getter for the last spot price of the coin at index 1 in terms of the coin at index 0, stored after each operation that calls `tweak_price`. This value can be manipulated within a block and should not be used as an oracle.

Returns: last spot price (`uint256`).

<SourceCode>

```vyper
last_prices: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.last_prices()
```

</Example>

::::

### `last_timestamp`
::::description[`Twocrypto.last_timestamp() -> uint256: view`]

Getter for the timestamp of the last price oracle update.

Returns: timestamp (`uint256`).

<SourceCode>

```vyper
last_timestamp: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.last_timestamp()
```

</Example>

::::

### `ma_time`
::::description[`Twocrypto.ma_time() -> uint256: view`]

Getter for the averaging time of the price oracle in seconds. The pool stores and uses the raw value `ma_time / ln(2)`; this getter converts it back by multiplying with `0.694`, so off-by-one differences are possible. The raw value can be read from [`packed_rebalancing_params`](twocrypto.md#packed_rebalancing_params) and is changed via [`apply_new_parameters`](twocrypto.md#apply_new_parameters).

Returns: averaging time in seconds (`uint256`).

<SourceCode>

```vyper
@view
@external
def ma_time() -> uint256:
    """
    @notice Returns the current moving average time in seconds
    @dev To get time in seconds, the parameter is multipled by ln(2)
         One can expect off-by-one errors here.
    @return uint256 ma_time value.
    """
    return self._unpack_3(self.packed_rebalancing_params)[2] * 694 // 1000

@internal
@pure
def _unpack_3(_packed: uint256) -> uint256[3]:
    """
    @notice Unpacks a uint256 into 3 integers (values must be <= 10**18)
    @param val The uint256 to unpack
    @return uint256[3] A list of length 3 with unpacked integers
    """
    return [
        (_packed >> 128) & 18446744073709551615,
        (_packed >> 64) & 18446744073709551615,
        _packed & 18446744073709551615,
    ]
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.ma_time()
```

</Example>

::::

### `virtual_price`
::::description[`Twocrypto.virtual_price() -> uint256: view`]

Getter for the cached virtual price of the LP token, updated by every state-changing operation except [`remove_liquidity`](twocrypto.md#remove_liquidity). Not to be confused with [`get_virtual_price`](#get_virtual_price), which calculates it from the current state.

Returns: cached virtual price (`uint256`).

<SourceCode>

```vyper
virtual_price: public(uint256)  # <------ Cached (fast to read) virtual price.
#                          The cached `virtual_price` is also used internally.
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.virtual_price()
```

</Example>

::::

### `get_virtual_price`
::::description[`Twocrypto.get_virtual_price() -> uint256: view`]

Function to calculate the current virtual price of the LP token: `10**18 * xcp / totalSupply`, where `xcp` is derived from the stored `D` and `price_scale`. The total supply includes donation shares. Reverts if called while the pool is in a reentrant call.

Returns: virtual price (`uint256`).

<SourceCode>

```vyper
@external
@view
@nonreentrant
def get_virtual_price() -> uint256:
    """
    @notice Calculates the current virtual price of the pool LP token.
    @dev Not to be confused with `self.virtual_price` which is a cached
         virtual price.
    @return uint256 Virtual Price.
    """

    return 10**18 * self._xcp(self.D, self.cached_price_scale) // self.totalSupply

@internal
@pure
def _xcp(D: uint256, price_scale: uint256) -> uint256:
    # We compute xcp according to the formula in the whitepaper:

    # The following explanation relies on the assumption that the
    # balances have already been scaled by the price scale as shown
    # above.

    # The intuition behind this formula comes from the UniV2
    # whitepaper where the initial amount of LP tokens is set to
    # the geometric mean of the balances, in fact xcp stands for
    # x (balances) constant product.

    # Our invariant behaves in such a way that at the center of the
    # bonding curve:
    # (1) D(x, y) = D(x, x) = 2x.
    # In simple terms this mean that at the center the pool behaves exactly
    # like a constant sum AMM.
    # Here we want to treat the pool as a constant product AMM:
    # (2) xy = k (the constant product invariant).
    # (3) x^2 = k (because we are at the center of the curve where x = y).
    # (4) x = D / 2 (because D(x, y) = 2x in (1]).

    # For xp[0] the price scale is 1 (see whitepaper) so we can obtain
    # x[0] directly from [4]
    # For xp[1] the price scale is != 1 so we divide by the price scale
    # that has unit (coin0/coin1) to convert D (coin0) into xp[1] (coin1):
    # (5) x[1] = D / 2 / price_scale.

    # In the end we take the geometric average of the scaled balances:
    # xcp = sqrt(D // (N_COINS * 1) * D // (N_COINS * price_scale))
    # this is equivalent to D // N_COINS * sqrt(price_scale).
    return D * PRECISION // N_COINS // isqrt(PRECISION * price_scale)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.get_virtual_price()
```

</Example>

::::
