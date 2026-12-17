# Twocrypto

A Twocrypto-NG pool holds **two non-pegged assets** and concentrates liquidity around an internal price (`price_scale`) that follows the market through an exponential moving average oracle. The LP token is an ERC-20 token built into the pool contract, so the pool and its LP token share the same address.

:::vyper[`Twocrypto.vy`]

The source code for the `Twocrypto.vy` contract can be found on [GitHub](https://github.com/curvefi/twocrypto-ng/blob/173ff54ea2a77c067cf31132487a169ee00f896f/contracts/main/Twocrypto.vy). The contract is written in [Vyper](https://vyperlang.org/) version `0.4.3`.

This is a **blueprint contract**. Pools are deployed from it via the [Factory](../../factory/twocrypto-ng/overview.md), and all methods documented below are called on those pools. The blueprint is deployed on :logos-ethereum: Ethereum at [`0xC3004A797Bc575c996119877AAB4E53592800A60`](https://etherscan.io/address/0xC3004A797Bc575c996119877AAB4E53592800A60).

The blueprint embeds the addresses of the [`TwocryptoView`](../utility-contracts/views.md) contract ([`0xb472d2E89DF938f6b78a7C11B9318EA5bF0860af`](https://etherscan.io/address/0xb472d2E89DF938f6b78a7C11B9318EA5bF0860af)) and the [`TwocryptoMath`](../utility-contracts/math.md) contract ([`0xEEee569E9d3B17aBbE907C54398112840FCFD9b0`](https://etherscan.io/address/0xEEee569E9d3B17aBbE907C54398112840FCFD9b0)) as immutables, so every pool deployed from it uses them. The constructor's `_math` and `_salt` arguments are ignored; they only keep the constructor compatible with the factory.

<ContractABI>

```json
[{"name":"Transfer","inputs":[{"name":"sender","type":"address","indexed":true},{"name":"receiver","type":"address","indexed":true},{"name":"value","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"Approval","inputs":[{"name":"owner","type":"address","indexed":true},{"name":"spender","type":"address","indexed":true},{"name":"value","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"TokenExchange","inputs":[{"name":"buyer","type":"address","indexed":true},{"name":"sold_id","type":"uint256","indexed":false},{"name":"tokens_sold","type":"uint256","indexed":false},{"name":"bought_id","type":"uint256","indexed":false},{"name":"tokens_bought","type":"uint256","indexed":false},{"name":"fee","type":"uint256","indexed":false},{"name":"price_scale","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"AddLiquidity","inputs":[{"name":"provider","type":"address","indexed":true},{"name":"receiver","type":"address","indexed":true},{"name":"token_amounts","type":"uint256[2]","indexed":false},{"name":"fee","type":"uint256","indexed":false},{"name":"token_supply","type":"uint256","indexed":false},{"name":"price_scale","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"Donation","inputs":[{"name":"donor","type":"address","indexed":true},{"name":"token_amounts","type":"uint256[2]","indexed":false}],"anonymous":false,"type":"event"},{"name":"RemoveLiquidity","inputs":[{"name":"provider","type":"address","indexed":true},{"name":"token_amounts","type":"uint256[2]","indexed":false},{"name":"token_supply","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"RemoveLiquidityOne","inputs":[{"name":"provider","type":"address","indexed":true},{"name":"token_amount","type":"uint256","indexed":false},{"name":"coin_index","type":"uint256","indexed":false},{"name":"coin_amount","type":"uint256","indexed":false},{"name":"approx_fee","type":"uint256","indexed":false},{"name":"packed_price_scale","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"RemoveLiquidityImbalance","inputs":[{"name":"provider","type":"address","indexed":true},{"name":"lp_token_amount","type":"uint256","indexed":false},{"name":"token_amounts","type":"uint256[2]","indexed":false},{"name":"approx_fee","type":"uint256","indexed":false},{"name":"price_scale","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"NewParameters","inputs":[{"name":"mid_fee","type":"uint256","indexed":false},{"name":"out_fee","type":"uint256","indexed":false},{"name":"fee_gamma","type":"uint256","indexed":false},{"name":"adjustment_step_min","type":"uint256","indexed":false},{"name":"adjustment_step_max","type":"uint256","indexed":false},{"name":"ma_time","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"RampAgamma","inputs":[{"name":"initial_A","type":"uint256","indexed":false},{"name":"future_A","type":"uint256","indexed":false},{"name":"initial_gamma","type":"uint256","indexed":false},{"name":"future_gamma","type":"uint256","indexed":false},{"name":"initial_time","type":"uint256","indexed":false},{"name":"future_time","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"StopRampA","inputs":[{"name":"current_A","type":"uint256","indexed":false},{"name":"current_gamma","type":"uint256","indexed":false},{"name":"time","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"ClaimAdminFee","inputs":[{"name":"admin","type":"address","indexed":true},{"name":"tokens","type":"uint256[2]","indexed":false}],"anonymous":false,"type":"event"},{"name":"SetDonationParameters","inputs":[{"name":"duration","type":"uint256","indexed":false},{"name":"donation_protection_period","type":"uint256","indexed":false},{"name":"donation_protection_lp_threshold","type":"uint256","indexed":false},{"name":"donation_shares_max_ratio","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"SetFeeParameters","inputs":[{"name":"reserved_profit_fraction","type":"uint256","indexed":false},{"name":"admin_fee","type":"uint256","indexed":false}],"anonymous":false,"type":"event"},{"name":"SetPolicyContract","inputs":[{"name":"policy","type":"address","indexed":false}],"anonymous":false,"type":"event"},{"name":"LPAllowlistChanged","inputs":[{"name":"user","type":"address","indexed":true},{"name":"allowed","type":"bool","indexed":false}],"anonymous":false,"type":"event"},{"stateMutability":"nonpayable","type":"function","name":"exchange","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dx","type":"uint256"},{"name":"min_dy","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"exchange","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dx","type":"uint256"},{"name":"min_dy","type":"uint256"},{"name":"receiver","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"exchange_received","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dx","type":"uint256"},{"name":"min_dy","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"exchange_received","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dx","type":"uint256"},{"name":"min_dy","type":"uint256"},{"name":"receiver","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"add_liquidity","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"min_mint_amount","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"add_liquidity","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"min_mint_amount","type":"uint256"},{"name":"receiver","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"add_liquidity","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"min_mint_amount","type":"uint256"},{"name":"receiver","type":"address"},{"name":"donation","type":"bool"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"remove_liquidity","inputs":[{"name":"amount","type":"uint256"},{"name":"min_amounts","type":"uint256[2]"}],"outputs":[{"name":"","type":"uint256[2]"}]},{"stateMutability":"nonpayable","type":"function","name":"remove_liquidity","inputs":[{"name":"amount","type":"uint256"},{"name":"min_amounts","type":"uint256[2]"},{"name":"receiver","type":"address"}],"outputs":[{"name":"","type":"uint256[2]"}]},{"stateMutability":"nonpayable","type":"function","name":"remove_liquidity_fixed_out","inputs":[{"name":"token_amount","type":"uint256"},{"name":"i","type":"uint256"},{"name":"amount_i","type":"uint256"},{"name":"min_amount_j","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"remove_liquidity_fixed_out","inputs":[{"name":"token_amount","type":"uint256"},{"name":"i","type":"uint256"},{"name":"amount_i","type":"uint256"},{"name":"min_amount_j","type":"uint256"},{"name":"receiver","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"remove_liquidity_one_coin","inputs":[{"name":"lp_token_amount","type":"uint256"},{"name":"i","type":"uint256"},{"name":"min_amount","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"remove_liquidity_one_coin","inputs":[{"name":"lp_token_amount","type":"uint256"},{"name":"i","type":"uint256"},{"name":"min_amount","type":"uint256"},{"name":"receiver","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"user_supply","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_withdraw_fixed_out","inputs":[{"name":"lp_token_amount","type":"uint256"},{"name":"i","type":"uint256"},{"name":"amount_i","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_withdraw_one_coin","inputs":[{"name":"lp_token_amount","type":"uint256"},{"name":"i","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"transferFrom","inputs":[{"name":"_from","type":"address"},{"name":"_to","type":"address"},{"name":"_value","type":"uint256"}],"outputs":[{"name":"","type":"bool"}]},{"stateMutability":"nonpayable","type":"function","name":"transfer","inputs":[{"name":"_to","type":"address"},{"name":"_value","type":"uint256"}],"outputs":[{"name":"","type":"bool"}]},{"stateMutability":"nonpayable","type":"function","name":"approve","inputs":[{"name":"_spender","type":"address"},{"name":"_value","type":"uint256"}],"outputs":[{"name":"","type":"bool"}]},{"stateMutability":"view","type":"function","name":"fee_receiver","inputs":[],"outputs":[{"name":"","type":"address"}]},{"stateMutability":"view","type":"function","name":"admin","inputs":[],"outputs":[{"name":"","type":"address"}]},{"stateMutability":"view","type":"function","name":"calc_token_amount","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"deposit","type":"bool"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"get_dy","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dx","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"get_dx","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dy","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"get_dx","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dy","type":"uint256"},{"name":"n_iter","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"lp_price","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"get_virtual_price","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"price_oracle","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"price_scale","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"fee","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_token_fee","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"xp","type":"uint256[2]"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_token_fee","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"xp","type":"uint256[2]"},{"name":"donation","type":"bool"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_token_fee","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"xp","type":"uint256[2]"},{"name":"donation","type":"bool"},{"name":"deposit","type":"bool"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"A","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"gamma","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"mid_fee","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"out_fee","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"fee_gamma","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"adjustment_step","inputs":[],"outputs":[{"name":"","type":"uint256[2]"}]},{"stateMutability":"view","type":"function","name":"ma_time","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"precisions","inputs":[],"outputs":[{"name":"","type":"uint256[2]"}]},{"stateMutability":"view","type":"function","name":"fee_calc","inputs":[{"name":"xp","type":"uint256[2]"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"nonpayable","type":"function","name":"ramp_A_gamma","inputs":[{"name":"future_A","type":"uint256"},{"name":"future_gamma","type":"uint256"},{"name":"future_time","type":"uint256"}],"outputs":[]},{"stateMutability":"nonpayable","type":"function","name":"stop_ramp_A_gamma","inputs":[],"outputs":[]},{"stateMutability":"nonpayable","type":"function","name":"apply_new_parameters","inputs":[{"name":"_new_mid_fee","type":"uint256"},{"name":"_new_out_fee","type":"uint256"},{"name":"_new_fee_gamma","type":"uint256"},{"name":"_new_adjustment_step_min","type":"uint256"},{"name":"_new_adjustment_step_max","type":"uint256"},{"name":"_new_ma_time","type":"uint256"}],"outputs":[]},{"stateMutability":"nonpayable","type":"function","name":"set_donation_parameters","inputs":[{"name":"duration","type":"uint256"},{"name":"protection_period","type":"uint256"},{"name":"protection_lp_threshold","type":"uint256"},{"name":"max_shares_ratio","type":"uint256"}],"outputs":[]},{"stateMutability":"nonpayable","type":"function","name":"initialize","inputs":[{"name":"reserved_profit_fraction","type":"uint256"},{"name":"admin_fee","type":"uint256"},{"name":"policy","type":"address"},{"name":"initial_price","type":"uint256"},{"name":"allowlist_add","type":"address[]"},{"name":"gamma","type":"uint256"}],"outputs":[]},{"stateMutability":"nonpayable","type":"function","name":"set_fee_parameters","inputs":[{"name":"reserved_profit_fraction","type":"uint256"},{"name":"admin_fee","type":"uint256"}],"outputs":[]},{"stateMutability":"nonpayable","type":"function","name":"set_policy_contract","inputs":[{"name":"policy","type":"address"}],"outputs":[]},{"stateMutability":"nonpayable","type":"function","name":"change_allowlist","inputs":[{"name":"add","type":"address[]"},{"name":"remove","type":"address[]"}],"outputs":[]},{"stateMutability":"view","type":"function","name":"MATH","inputs":[],"outputs":[{"name":"","type":"address"}]},{"stateMutability":"view","type":"function","name":"VIEW","inputs":[],"outputs":[{"name":"","type":"address"}]},{"stateMutability":"view","type":"function","name":"POLICY","inputs":[],"outputs":[{"name":"","type":"address"}]},{"stateMutability":"view","type":"function","name":"coins","inputs":[{"name":"arg0","type":"uint256"}],"outputs":[{"name":"","type":"address"}]},{"stateMutability":"view","type":"function","name":"factory","inputs":[],"outputs":[{"name":"","type":"address"}]},{"stateMutability":"view","type":"function","name":"last_prices","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"last_timestamp","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"initial_A_gamma","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"initial_A_gamma_time","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"future_A_gamma","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"future_A_gamma_time","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"donation_shares","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"donation_shares_max_ratio","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"donation_duration","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"last_donation_release_ts","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"donation_protection_expiry_ts","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"donation_protection_period","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"donation_protection_lp_threshold","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"balances","inputs":[{"name":"arg0","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"admin_balances","inputs":[{"name":"arg0","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"D","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"xcp_profit","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"lp_xcp_profit","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"virtual_price","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"packed_rebalancing_params","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"packed_fee_params","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"reserved_profit_fraction","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"admin_fee","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"name","inputs":[],"outputs":[{"name":"","type":"string"}]},{"stateMutability":"view","type":"function","name":"symbol","inputs":[],"outputs":[{"name":"","type":"string"}]},{"stateMutability":"view","type":"function","name":"decimals","inputs":[],"outputs":[{"name":"","type":"uint8"}]},{"stateMutability":"view","type":"function","name":"version","inputs":[],"outputs":[{"name":"","type":"string"}]},{"stateMutability":"view","type":"function","name":"balanceOf","inputs":[{"name":"arg0","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"allowance","inputs":[{"name":"arg0","type":"address"},{"name":"arg1","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"totalSupply","inputs":[],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"lp_allowlist","inputs":[{"name":"arg0","type":"address"}],"outputs":[{"name":"","type":"bool"}]},{"stateMutability":"nonpayable","type":"constructor","inputs":[{"name":"_name","type":"string"},{"name":"_symbol","type":"string"},{"name":"_coins","type":"address[2]"},{"name":"_math","type":"address"},{"name":"_salt","type":"bytes32"},{"name":"packed_precisions","type":"uint256"},{"name":"packed_gamma_A","type":"uint256"},{"name":"packed_fee_params","type":"uint256"},{"name":"packed_rebalancing_params","type":"uint256"},{"name":"initial_price","type":"uint256"}],"outputs":[]}]
```

</ContractABI>

:::

:::info[What's new in v3.1.0]

- **Donations**: liquidity can be added as a donation that unlocks over time and is used to fund rebalancing. See [Donation Mechanism](#donation-mechanism).
- **Admin fees in tokens**: the admin share of fees is set aside in coin balances (`admin_balances`) when fees are charged and sent to the fee receiver on single-sided withdrawals. See [Fees and Admin Fees](#fees-and-admin-fees).
- **New fee split**: `reserved_profit_fraction` and `admin_fee` are configurable per pool via [`set_fee_parameters`](#set_fee_parameters).
- **Rebalancing parameters**: `allowed_extra_profit` and `adjustment_step` are replaced by `adjustment_step_min` and `adjustment_step_max`.
- **Fixed-output withdrawals**: [`remove_liquidity_fixed_out`](#remove_liquidity_fixed_out) withdraws an exact amount of one coin plus the matching amount of the other.
- **Policy contract**: an optional external contract can override the fee and steer `price_scale`. See [Policy Contract](#policy-contract).
- **LP allowlist** and **post-deploy initialization** for pools that restrict who can provide liquidity. See [LP Allowlist](#lp-allowlist) and [Pool Initialization](#pool-initialization).
- The `xcp_oracle`, `xcp_ma_time`, `xcp_profit_a` and `last_xcp` methods are removed.

:::

---

## Pool Mechanics

### Internal Balances

All AMM math works on internal balances `xp`: coin balances scaled to 18 decimals, with the second coin also multiplied by `price_scale`. When the market price equals `price_scale`, the pool is balanced in these units. All prices are quoted as the price of the second coin (`coins(1)`) in terms of the first coin (`coins(0)`).

```vyper
@internal
@view
def _xp(
    balances: uint256[N_COINS],
    price_scale: uint256,
) -> uint256[N_COINS]:
    return [
        balances[0] * PRECISIONS[0],
        unsafe_div(balances[1] * PRECISIONS[1] * price_scale, PRECISION)
    ]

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

### Fees and Admin Fees

Swaps and imbalanced liquidity operations pay a dynamic fee that moves between `mid_fee` (balanced pool) and `out_fee` (imbalanced pool), shaped by `fee_gamma`. Fees use `10**10` precision. A [policy contract](#policy-contract) can override the fee. Balanced withdrawals via [`remove_liquidity`](#remove_liquidity) pay no fee.

Part of every fee is set aside for the admin: `fee * reserved_profit_fraction * admin_fee`. With the deployment defaults of `50%` for both parameters, the admin receives `25%` of fees. On swaps, this amount is moved from `balances` to `admin_balances` in the output coin. On liquidity operations, the fee is charged in LP tokens; its admin share is converted into a pro-rata slice of both coin balances and moved to `admin_balances`. Donations pay no admin fee.

`admin_balances` are excluded from the pool's accounting. They are sent to the factory's `fee_receiver` at the start of [`remove_liquidity_one_coin`](#remove_liquidity_one_coin) and [`remove_liquidity_fixed_out`](#remove_liquidity_fixed_out), at most once every 24 hours (`MIN_ADMIN_FEE_CLAIM_INTERVAL`). There is no separate method to claim them. Nothing is sent if no fee receiver is set or no fees have accrued.

```vyper
event ClaimAdminFee:
    admin: indexed(address)
    tokens: uint256[N_COINS]

MIN_ADMIN_FEE_CLAIM_INTERVAL: constant(uint256) = 86400

@internal
def _claim_admin_fees():
    """
    @notice Claims cached token-denominated admin fees to the factory receiver.
    """

    # --------------------- Check if fees can be claimed ---------------------

    # Disable fee claiming if:
    # 1. If time passed since last fee claim is less than
    #    MIN_ADMIN_FEE_CLAIM_INTERVAL.
    # 2. fee_receiver is not set.

    last_claim_time: uint256 = self.last_admin_fee_claim_timestamp
    fee_receiver: address = staticcall factory.fee_receiver()
    if (
        unsafe_sub(block.timestamp, last_claim_time) < MIN_ADMIN_FEE_CLAIM_INTERVAL or
        fee_receiver == empty(address)
    ):
        return

    admin_amounts: uint256[N_COINS] = self.admin_balances
    if admin_amounts[0] == 0 and admin_amounts[1] == 0:
        return

    self.last_admin_fee_claim_timestamp = block.timestamp

    for i: uint256 in range(N_COINS):
        if admin_amounts[i] > 0:
            self.admin_balances[i] = 0

            # Admin balances are already excluded from pool accounting, so
            # claiming transfers tokens without touching self.balances or D.
            assert extcall IERC20(coins[i]).transfer(
                fee_receiver,
                admin_amounts[i],
                default_return_value=True
            )

    log ClaimAdminFee(admin=fee_receiver, tokens=admin_amounts)

@internal
def _apply_admin_d_token_fee(
    local_balances: uint256[N_COINS],
    d_token_fee: uint256,
    fee_supply: uint256,
) -> uint256[N_COINS]:
    admin_d_token_fee: uint256 = unsafe_div(
        d_token_fee * self.reserved_profit_fraction * self.admin_fee,
        FEE_PRECISION * FEE_PRECISION
    )
    if admin_d_token_fee > 0:
        admin_amount: uint256 = 0
        for i: uint256 in range(N_COINS):
            admin_amount = unsafe_div(local_balances[i] * admin_d_token_fee, fee_supply)
            self.admin_balances[i] += admin_amount
            self.balances[i] -= admin_amount
            local_balances[i] -= admin_amount
    return local_balances
```

### Profits and Rebalancing

The pool tracks its value per LP token as the virtual price, which grows as fees accrue. `xcp_profit` follows the growth of the virtual price. `lp_xcp_profit` is the part of that growth reserved for LPs: every increase of `xcp_profit` above `10**18` raises it by `reserved_profit_fraction * (1 - admin_fee) / (1 - reserved_profit_fraction * admin_fee)` of the increase.

The rest of the profit can be spent on moving `price_scale` toward the price oracle, which re-concentrates liquidity around the market price but lowers the virtual price. A rebalance happens at most once per block, in the first operation of the block, and only if the virtual price after the move stays above both `10**18` and `lp_xcp_profit`. Unlocked [donation](#donation-mechanism) shares are burned first to cover the loss. See [`tweak_price`](#tweak_price) for details.

### Donation Mechanism

Anyone can add liquidity as a donation by calling [`add_liquidity`](#add_liquidity) with `donation = True` and `receiver` set to the zero address. A donation pays only the noise fee (`NOISE_FEE`, 0.1 bps). The LP tokens it mints are not given to anyone: they are added to `totalSupply` and tracked as `donation_shares`, so they raise the value of all other LP tokens only when they are burned.

- **Release**: donation shares unlock linearly over `donation_duration` (default: 7 days). When a new donation arrives before the previous one is fully unlocked, the release timestamp is moved so the already-unlocked amount stays the same.
- **Use**: when a rebalance would lower the virtual price, the pool burns up to the unlocked donation shares to keep the virtual price at its previous level (and at least `lp_xcp_profit`). This lets the pool rebalance more often.
- **Cap**: donation shares can make up at most `donation_shares_max_ratio` of the total supply (default: 10%).
- **Protection**: regular deposits extend `donation_protection_expiry_ts`, by `donation_protection_period` (default: 600 seconds) for a deposit of `donation_protection_lp_threshold` (default: 20%) of the supply, proportionally less for smaller deposits, up to `donation_protection_period` from now. Until it expires, fewer unlocked shares can be burned, decaying linearly to zero protection, and deposits pay an extra fee. This makes it unprofitable to deposit right before a rebalance to capture donations.

Donations are not possible in an empty pool. They bypass the [LP allowlist](#lp-allowlist).

```vyper
donation_shares: public(uint256)
donation_shares_max_ratio: public(uint256)
donation_duration: public(uint256)
last_donation_release_ts: public(uint256)
donation_protection_expiry_ts: public(uint256)
donation_protection_period: public(uint256)
donation_protection_lp_threshold: public(uint256)
donation_protection_extension_remainder: uint256

@internal
@view
def _donation_shares(_donation_protection: bool = True) -> uint256:
    """
    @notice Calculates the amount of donation shares that are unlocked and not under protection.
    @dev This function accounts for both time-based release and add_liquidity-based protection.
    """
    donation_shares: uint256 = self.donation_shares
    if donation_shares == 0:
        return 0

    # --- Time-based release of donation shares ---
    elapsed: uint256 = block.timestamp - self.last_donation_release_ts
    unlocked_shares: uint256 = min(donation_shares, unsafe_div(donation_shares * elapsed, self.donation_duration))

    if not _donation_protection:
        # if donation protection is disabled, return the total amount of unlocked donation shares
        # this is needed to calculate new timestamp for overlapping donations in add_liquidity
        # otherwise must always be called with donation_protection=True
        return unlocked_shares

    # --- Donation protection damping factor ---
    protection_factor: uint256 = 0
    expiry: uint256 = self.donation_protection_expiry_ts
    if expiry > block.timestamp:
        # unsafe_sub is safe due to if condition
        protection_factor = min(
            unsafe_div((unsafe_sub(expiry, block.timestamp) * PRECISION), self.donation_protection_period),
            PRECISION)

    return unsafe_div(unlocked_shares * (PRECISION - protection_factor), PRECISION)
```

### Policy Contract

A pool can have an optional external policy contract (`POLICY`), set by the admin. If set, the pool:

- asks it for the fee via `get_fee(xp)`. A non-zero result is used instead of the native dynamic fee, clamped between `MIN_FEE` and `MAX_FEE`; `0` falls back to the native fee.
- asks it for a target price via `get_price_scale()` when rebalancing. A non-zero result replaces the price oracle as the target, clamped to within 20% of the oracle; `0` uses the oracle. Rebalances still use the native step limits.
- pushes its state to it via `update_pool_state(...)` after every state change. The call must succeed after swaps, deposits and single-sided or fixed-output withdrawals. After [`remove_liquidity`](#remove_liquidity), it is best-effort and limited to 300,000 gas, so a failing policy cannot block balanced withdrawals; if the call fails, the transaction must have had at least 500,000 gas left before it.

```vyper
interface Policy:
    def get_fee(xp: uint256[N_COINS]) -> uint256: view
    def get_price_scale() -> uint256: view
    def update_pool_state(xp: uint256[N_COINS],
                            price_scale: uint256,
                            price_oracle: uint256,
                            last_prices: uint256,
                            virtual_price: uint256,
                            xcp_profit: uint256,
                            D: uint256,
                            oracle_timestamp: uint256): nonpayable

@internal
def _update_policy_state(
    xp: uint256[N_COINS],
    price_scale: uint256,
    price_oracle: uint256,
    last_prices: uint256,
    virtual_price: uint256,
    xcp_profit: uint256,
    D: uint256,
    must_succeed: bool,
):
    policy: Policy = self.POLICY
    if policy != empty(Policy):
        data: Bytes[292] = abi_encode(
            xp,
            price_scale,
            price_oracle,
            last_prices,
            virtual_price,
            xcp_profit,
            D,
            self.last_timestamp,
            method_id=method_id("update_pool_state(uint256[2],uint256,uint256,uint256,uint256,uint256,uint256,uint256)"),
        )
        if must_succeed:
            raw_call(policy.address, data, max_outsize=0, revert_on_failure=True)
        else:
            gas_before_policy_call: uint256 = msg.gas
            success: bool = raw_call(
                policy.address,
                data,
                max_outsize=0,
                gas=300_000,
                revert_on_failure=False,
            )
            if not success:
                # Best-effort updates may fail, but the caller must provide
                # enough gas that policy OOG cannot be forced while leaving
                # enough gas for the pool to finish the balanced withdrawal.
                assert gas_before_policy_call >= 500_000
```

---

## Exchange Methods

### `exchange`
::::description[`Twocrypto.exchange(i: uint256, j: uint256, dx: uint256, min_dy: uint256, receiver: address = msg.sender) -> uint256`]

Function to swap `dx` of coin `i` for coin `j`. The pool pulls the input coin from `msg.sender` with `transferFrom`, so the caller needs to have approved the pool beforehand. The amount actually received by the pool is used for the swap. Native ETH is not supported. The swap fee is charged on the output coin, and the call reverts with `"slippage"` if the output after fees is less than `min_dy`. After the swap, [`tweak_price`](#tweak_price) updates the price oracle and may rebalance the pool.

| Input      | Type      | Description |
| ---------- | --------- | ----------- |
| `i`        | `uint256` | Index of the input coin. |
| `j`        | `uint256` | Index of the output coin. |
| `dx`       | `uint256` | Amount of coin `i` to swap. |
| `min_dy`   | `uint256` | Minimum amount of coin `j` to receive. |
| `receiver` | `address` | Receiver of the output coin. Defaults to `msg.sender`. |

Returns: amount of coin `j` received (`uint256`).

Emits: `TokenExchange` event.

<SourceCode>

```vyper
event TokenExchange:
    buyer: indexed(address)
    sold_id: uint256
    tokens_sold: uint256
    bought_id: uint256
    tokens_bought: uint256
    fee: uint256
    price_scale: uint256

@external
@nonreentrant
def exchange(
    i: uint256,
    j: uint256,
    dx: uint256,
    min_dy: uint256,
    receiver: address = msg.sender
) -> uint256:
    """
    @notice Exchange using wrapped native token by default
    @param i Index value for the input coin
    @param j Index value for the output coin
    @param dx Amount of input coin being swapped in
    @param min_dy Minimum amount of output coin to receive
    @param receiver Address to send the output coin to. Default is msg.sender
    @return uint256 Amount of tokens at index j received by the `receiver
    """
    # _transfer_in updates self.balances here:
    dx_received: uint256 = self._transfer_in(
        i,
        dx,
        msg.sender,
        False
    )

    # No ERC20 token transfers occur here:
    out: uint256[3] = self._exchange(
        i,
        j,
        dx_received,
        min_dy,
    )

    # _transfer_out updates self.balances here. Update to state occurs before
    # external calls:
    self._transfer_out(j, out[0], receiver)

    # log:
    log TokenExchange(buyer=msg.sender, sold_id=i, tokens_sold=dx_received, bought_id=j, tokens_bought=out[0], fee=out[1], price_scale=out[2])

    return out[0]

@internal
def _transfer_in(
    _coin_idx: uint256,
    _dx: uint256,
    sender: address,
    expect_optimistic_transfer: bool,
) -> uint256:
    """
    @notice Transfers `_coin` from `sender` to `self` and calls `callback_sig`
            if it is not empty.
    @params _coin_idx uint256 Index of the coin to transfer in.
    @params dx amount of `_coin` to transfer into the pool.
    @params sender address to transfer `_coin` from.
    @params expect_optimistic_transfer bool True if pool expects user to transfer.
            This is only enabled for exchange_received.
    @return The amount of tokens received.
    """
    coin_balance: uint256 = staticcall IERC20(coins[_coin_idx]).balanceOf(self)

    if expect_optimistic_transfer:  # Only enabled in exchange_received:
        # it expects the caller of exchange_received to have sent tokens to
        # the pool before calling this method.

        # If someone donates extra tokens to the contract: acknowledge them.
        # We only want to know if there are dx amount of tokens. Anything extra,
        # we include. This is why we need to check if received_amounts (which
        # accounts for coin balances of the contract) is atleast dx.
        # If we checked for received_amounts == dx, an extra transfer without a
        # call to exchange_received will break the method.
        dx: uint256 = coin_balance - self.balances[_coin_idx] - self.admin_balances[_coin_idx]
        assert dx >= _dx, "!coins"

        # Adjust balances
        self.balances[_coin_idx] += dx

        return dx

    # ----------------------------------------------- ERC20 transferFrom flow.

    # EXTERNAL CALL
    assert extcall IERC20(coins[_coin_idx]).transferFrom(
        sender,
        self,
        _dx,
        default_return_value=True
    ), "!transferFrom"

    dx: uint256 = staticcall IERC20(coins[_coin_idx]).balanceOf(self) - coin_balance
    self.balances[_coin_idx] += dx
    return dx

@internal
def _transfer_out(_coin_idx: uint256, _amount: uint256, receiver: address):
    """
    @notice Transfer a single token from the pool to receiver.
    @params _coin_idx uint256 Index of the token to transfer out
    @params _amount Amount of token to transfer out
    @params receiver Address to send the tokens to
    """

    # Adjust balances before handling transfers:
    self.balances[_coin_idx] -= _amount

    # EXTERNAL CALL
    assert extcall IERC20(coins[_coin_idx]).transfer(
        receiver,
        _amount,
        default_return_value=True
    ), "!transfer"

@internal
def _exchange(
    i: uint256,
    j: uint256,
    dx_received: uint256,
    min_dy: uint256,
) -> uint256[3]:

    assert i != j, "same coin"
    assert dx_received > 0, "zero dx"

    A_gamma: uint256[2] = self._A_gamma()
    balances: uint256[N_COINS] = self.balances
    dy: uint256 = 0

    y: uint256 = balances[j]
    x0: uint256 = balances[i] - dx_received  # old xp[i]

    price_scale: uint256 = self.cached_price_scale
    xp: uint256[N_COINS] = self._xp(balances, price_scale)

    # ----------- Update invariant if A, gamma are undergoing ramps ---------

    if self._is_ramping():

        x0 *= PRECISIONS[i]

        if i > 0:
            x0 = unsafe_div(x0 * price_scale, PRECISION)

        x1: uint256 = xp[i]  # <------------------ Back up old value in xp ...
        xp[i] = x0                                                         # |
        self.D = staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, 0)   # |
        xp[i] = x1  # <-------------------------------------- ... and restore.

    # ----------------------- Calculate dy and fees --------------------------

    D: uint256 = self.D
    vp_preop: uint256 = 10**18 * self._xcp(D, price_scale) // self.totalSupply

    y_out: uint256[2] = staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp, D, j)
    dy = xp[j] - y_out[0]
    xp[j] -= dy
    dy -= 1

    if j > 0:
        dy = dy * PRECISION // price_scale
    dy //= PRECISIONS[j]

    fee: uint256 = unsafe_div(self._fee(xp) * dy, FEE_PRECISION)
    dy -= fee  # <--------------------- Subtract fee from the outgoing amount.
    assert dy >= min_dy, "slippage"
    y -= dy

    admin_fee_amount: uint256 = unsafe_div(
        fee * self.reserved_profit_fraction * self.admin_fee,
        FEE_PRECISION * FEE_PRECISION
    )
    if admin_fee_amount > 0:
        self.admin_balances[j] += admin_fee_amount
        self.balances[j] -= admin_fee_amount
        y -= admin_fee_amount

    y *= PRECISIONS[j]
    if j > 0:
        y = unsafe_div(y * price_scale, PRECISION)
    xp[j] = y  # <------------------------------------------------- Update xp.

    # ------ Tweak price_scale with good initial guess for newton_D ----------

    # Technically a swap wouldn't require to recompute D, however since we're taking
    # fees, we need to update D to reflect the new balances.
    D = staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, y_out[1])

    price_scale = self.tweak_price(A_gamma, xp, D, vp_preop)
    return [dy, fee, price_scale]

@internal
@view
def _fee(xp: uint256[N_COINS]) -> uint256:

    if self.POLICY != empty(Policy):
        fee: uint256 = staticcall self.POLICY.get_fee(xp)
        if fee != 0:
            # if policy returns 0 we fallback to pool's internal logic
            return min(MAX_FEE, max(MIN_FEE, fee))

    # unpack mid_fee, out_fee, fee_gamma
    fee_params: uint256[3] = self._unpack_3(self.packed_fee_params)

    # warm up variable with sum of balances
    B: uint256 = xp[0] + xp[1]

    # balance indicator that goes from 10**18 (perfect pool balance) to 0 (very imbalanced, 100:1 and worse)
    # N^N * (xp[0] * xp[1]) / (xp[0] + xp[1])**2
    B = PRECISION * N_COINS**N_COINS * xp[0] // B * xp[1] // B

    # regulate slope using fee_gamma
    # fee_gamma * balance_term / (fee_gamma * balance_term + 1 - balance_term)
    B = fee_params[2] * B // (unsafe_div(fee_params[2] * B, 10**18)  + 10**18 - B)

    # mid_fee * B + out_fee * (1 - B)
    fee: uint256 = unsafe_div(fee_params[0] * B + fee_params[1] * (10**18 - B), 10**18)
    return min(MAX_FEE, max(MIN_FEE, fee))

@internal
@view
def _A_gamma() -> uint256[2]:
    t1: uint256 = self.future_A_gamma_time

    A_gamma_1: uint256 = self.future_A_gamma
    gamma1: uint256 = A_gamma_1 & 2**128 - 1
    A1: uint256 = A_gamma_1 >> 128

    if block.timestamp < t1:

        # --------------- Handle ramping up and down of A --------------------

        A_gamma_0: uint256 = self.initial_A_gamma
        t0: uint256 = self.initial_A_gamma_time

        t1 -= t0
        t0 = block.timestamp - t0
        t2: uint256 = t1 - t0

        A1 = ((A_gamma_0 >> 128) * t2 + A1 * t0) // t1
        gamma1 = ((A_gamma_0 & 2**128 - 1) * t2 + gamma1 * t0) // t1

    return [A1, gamma1]

@internal
@view
def _is_ramping() -> bool:
    """
    @notice Checks if A and gamma are ramping.
    @return bool True if A and/or gamma are ramping, False otherwise.
    """
    return self.future_A_gamma_time > self.last_timestamp
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.exchange(0, 1, 1000000000000000000, 0)
>>> Twocrypto.exchange(0, 1, 1000000000000000000, 0, '0x989AEb4d175e16225E39E87d0D97A3360524AD80')
```

</Example>

::::

### `exchange_received`
::::description[`Twocrypto.exchange_received(i: uint256, j: uint256, dx: uint256, min_dy: uint256, receiver: address = msg.sender) -> uint256`]

Function to swap coin `i` for coin `j` after the input coins have already been sent to the pool. The pool does not call `transferFrom`. Instead, it treats its surplus of coin `i` (its token balance minus `balances(i)` and `admin_balances(i)`) as the input, which must be at least `dx`; the whole surplus is swapped. This saves a token transfer for aggregators and zaps.

:::warning
Send the coins and call `exchange_received` in the same transaction. Otherwise, anyone can swap the surplus coins for themselves.
:::

| Input      | Type      | Description |
| ---------- | --------- | ----------- |
| `i`        | `uint256` | Index of the input coin. |
| `j`        | `uint256` | Index of the output coin. |
| `dx`       | `uint256` | Minimum amount of coin `i` sent to the pool. |
| `min_dy`   | `uint256` | Minimum amount of coin `j` to receive. |
| `receiver` | `address` | Receiver of the output coin. Defaults to `msg.sender`. |

Returns: amount of coin `j` received (`uint256`).

Emits: `TokenExchange` event.

<SourceCode>

```vyper
event TokenExchange:
    buyer: indexed(address)
    sold_id: uint256
    tokens_sold: uint256
    bought_id: uint256
    tokens_bought: uint256
    fee: uint256
    price_scale: uint256

@external
@nonreentrant
def exchange_received(
    i: uint256,
    j: uint256,
    dx: uint256,
    min_dy: uint256,
    receiver: address = msg.sender,
) -> uint256:
    """
    @notice Exchange: but user must transfer dx amount of coin[i] tokens to pool first.
            Pool will not call transferFrom and will only check if a surplus of
            coins[i] is greater than or equal to `dx`.
    @dev Use-case is to reduce the number of redundant ERC20 token
         transfers in zaps. Primarily for dex-aggregators/arbitrageurs/searchers.
         Note for users: please transfer + exchange_received in 1 tx.
    @param i Index value for the input coin
    @param j Index value for the output coin
    @param dx Amount of input coin being swapped in
    @param min_dy Minimum amount of output coin to receive
    @param receiver Address to send the output coin to
    @return uint256 Amount of tokens at index j received by the `receiver`
    """
    # _transfer_in updates self.balances here:
    dx_received: uint256 = self._transfer_in(
        i,
        dx,
        msg.sender,
        True  # <---- expect_optimistic_transfer is set to True here.
    )

    # No ERC20 token transfers occur here:
    out: uint256[3] = self._exchange(
        i,
        j,
        dx_received,
        min_dy,
    )

    # _transfer_out updates self.balances here. Update to state occurs before
    # external calls:
    self._transfer_out(j, out[0], receiver)

    # log:
    log TokenExchange(buyer=msg.sender, sold_id=i, tokens_sold=dx_received, bought_id=j, tokens_bought=out[0], fee=out[1], price_scale=out[2])

    return out[0]

@internal
def _transfer_in(
    _coin_idx: uint256,
    _dx: uint256,
    sender: address,
    expect_optimistic_transfer: bool,
) -> uint256:
    """
    @notice Transfers `_coin` from `sender` to `self` and calls `callback_sig`
            if it is not empty.
    @params _coin_idx uint256 Index of the coin to transfer in.
    @params dx amount of `_coin` to transfer into the pool.
    @params sender address to transfer `_coin` from.
    @params expect_optimistic_transfer bool True if pool expects user to transfer.
            This is only enabled for exchange_received.
    @return The amount of tokens received.
    """
    coin_balance: uint256 = staticcall IERC20(coins[_coin_idx]).balanceOf(self)

    if expect_optimistic_transfer:  # Only enabled in exchange_received:
        # it expects the caller of exchange_received to have sent tokens to
        # the pool before calling this method.

        # If someone donates extra tokens to the contract: acknowledge them.
        # We only want to know if there are dx amount of tokens. Anything extra,
        # we include. This is why we need to check if received_amounts (which
        # accounts for coin balances of the contract) is atleast dx.
        # If we checked for received_amounts == dx, an extra transfer without a
        # call to exchange_received will break the method.
        dx: uint256 = coin_balance - self.balances[_coin_idx] - self.admin_balances[_coin_idx]
        assert dx >= _dx, "!coins"

        # Adjust balances
        self.balances[_coin_idx] += dx

        return dx

    # ----------------------------------------------- ERC20 transferFrom flow.

    # EXTERNAL CALL
    assert extcall IERC20(coins[_coin_idx]).transferFrom(
        sender,
        self,
        _dx,
        default_return_value=True
    ), "!transferFrom"

    dx: uint256 = staticcall IERC20(coins[_coin_idx]).balanceOf(self) - coin_balance
    self.balances[_coin_idx] += dx
    return dx

@internal
def _transfer_out(_coin_idx: uint256, _amount: uint256, receiver: address):
    """
    @notice Transfer a single token from the pool to receiver.
    @params _coin_idx uint256 Index of the token to transfer out
    @params _amount Amount of token to transfer out
    @params receiver Address to send the tokens to
    """

    # Adjust balances before handling transfers:
    self.balances[_coin_idx] -= _amount

    # EXTERNAL CALL
    assert extcall IERC20(coins[_coin_idx]).transfer(
        receiver,
        _amount,
        default_return_value=True
    ), "!transfer"

@internal
def _exchange(
    i: uint256,
    j: uint256,
    dx_received: uint256,
    min_dy: uint256,
) -> uint256[3]:

    assert i != j, "same coin"
    assert dx_received > 0, "zero dx"

    A_gamma: uint256[2] = self._A_gamma()
    balances: uint256[N_COINS] = self.balances
    dy: uint256 = 0

    y: uint256 = balances[j]
    x0: uint256 = balances[i] - dx_received  # old xp[i]

    price_scale: uint256 = self.cached_price_scale
    xp: uint256[N_COINS] = self._xp(balances, price_scale)

    # ----------- Update invariant if A, gamma are undergoing ramps ---------

    if self._is_ramping():

        x0 *= PRECISIONS[i]

        if i > 0:
            x0 = unsafe_div(x0 * price_scale, PRECISION)

        x1: uint256 = xp[i]  # <------------------ Back up old value in xp ...
        xp[i] = x0                                                         # |
        self.D = staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, 0)   # |
        xp[i] = x1  # <-------------------------------------- ... and restore.

    # ----------------------- Calculate dy and fees --------------------------

    D: uint256 = self.D
    vp_preop: uint256 = 10**18 * self._xcp(D, price_scale) // self.totalSupply

    y_out: uint256[2] = staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp, D, j)
    dy = xp[j] - y_out[0]
    xp[j] -= dy
    dy -= 1

    if j > 0:
        dy = dy * PRECISION // price_scale
    dy //= PRECISIONS[j]

    fee: uint256 = unsafe_div(self._fee(xp) * dy, FEE_PRECISION)
    dy -= fee  # <--------------------- Subtract fee from the outgoing amount.
    assert dy >= min_dy, "slippage"
    y -= dy

    admin_fee_amount: uint256 = unsafe_div(
        fee * self.reserved_profit_fraction * self.admin_fee,
        FEE_PRECISION * FEE_PRECISION
    )
    if admin_fee_amount > 0:
        self.admin_balances[j] += admin_fee_amount
        self.balances[j] -= admin_fee_amount
        y -= admin_fee_amount

    y *= PRECISIONS[j]
    if j > 0:
        y = unsafe_div(y * price_scale, PRECISION)
    xp[j] = y  # <------------------------------------------------- Update xp.

    # ------ Tweak price_scale with good initial guess for newton_D ----------

    # Technically a swap wouldn't require to recompute D, however since we're taking
    # fees, we need to update D to reflect the new balances.
    D = staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, y_out[1])

    price_scale = self.tweak_price(A_gamma, xp, D, vp_preop)
    return [dy, fee, price_scale]
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.exchange_received(0, 1, 1000000000000000000, 0)
```

</Example>

::::

### `get_dy`
::::description[`Twocrypto.get_dy(i: uint256, j: uint256, dx: uint256) -> uint256: view`]

Function to calculate the amount of coin `j` received for swapping `dx` of coin `i`, including fees. The calculation is done by [`TwocryptoView.get_dy`](../utility-contracts/views.md#get_dy).

| Input | Type      | Description |
| ----- | --------- | ----------- |
| `i`   | `uint256` | Index of the input coin. |
| `j`   | `uint256` | Index of the output coin. |
| `dx`  | `uint256` | Amount of coin `i` to swap. |

Returns: amount of coin `j` received (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

```vyper
@external
@view
def get_dy(i: uint256, j: uint256, dx: uint256) -> uint256:
    """
    @notice Get amount of coin[j] tokens received for swapping in dx amount of coin[i]
    @dev Includes fee.
    @param i index of input token. Check pool.coins(i) to get coin address at ith index
    @param j index of output token
    @param dx amount of input coin[i] tokens
    @return uint256 Exact amount of output j tokens for dx amount of i input tokens.
    """
    return staticcall VIEW.get_dy(i, j, dx, self)
```

</TabItem>
<TabItem value="TwocryptoView.vy" label="TwocryptoView.vy">

```vyper
@external
@view
def get_dy(
    i: uint256, j: uint256, dx: uint256, swap: address
) -> uint256:

    dy: uint256 = 0
    xp: uint256[N_COINS] = empty(uint256[N_COINS])

    # dy = (get_y(x + dx) - y) * (1 - fee)
    dy, xp = self._get_dy_nofee(i, j, dx, swap)
    dy -= staticcall Curve(swap).fee_calc(xp) * dy // FEE_PRECISION

    return dy

@internal
@view
def _get_dy_nofee(
    i: uint256, j: uint256, dx: uint256, swap: address
) -> (uint256, uint256[N_COINS]):

    assert i != j and i < N_COINS and j < N_COINS, "coin index out of range"
    assert dx > 0, "do not exchange 0 coins"

    math: Math = staticcall Curve(swap).MATH()

    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    precisions: uint256[N_COINS] = empty(uint256[N_COINS])
    price_scale: uint256 = 0
    D: uint256 = 0
    token_supply: uint256 = 0
    A: uint256 = 0
    gamma: uint256 = 0

    xp, D, token_supply, price_scale, A, gamma, precisions = self._prep_calc(swap)

    # adjust xp with input dx
    xp[i] += dx
    xp = [
        xp[0] * precisions[0],
        xp[1] * price_scale * precisions[1] // PRECISION
    ]

    y_out: uint256[2] = staticcall math.get_y(A, gamma, xp, D, j)
    assert y_out[0] < xp[j], "unsafe value for y"
    dy: uint256 = xp[j] - y_out[0] - 1
    xp[j] = y_out[0]
    if j > 0:
        dy = dy * PRECISION // price_scale
    dy //= precisions[j]

    return dy, xp

@internal
@view
def _prep_calc(swap: address) -> (
    uint256[N_COINS],
    uint256,
    uint256,
    uint256,
    uint256,
    uint256,
    uint256[N_COINS]
):

    precisions: uint256[N_COINS] = staticcall Curve(swap).precisions()
    token_supply: uint256 = staticcall Curve(swap).totalSupply()
    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    for k: uint256 in range(N_COINS):
        xp[k] = staticcall Curve(swap).balances(k)

    price_scale: uint256 = staticcall Curve(swap).price_scale()

    A: uint256 = staticcall Curve(swap).A()
    gamma: uint256 = staticcall Curve(swap).gamma()
    D: uint256 = self._calc_D_ramp(
        A, gamma, xp, precisions, price_scale, swap
    )

    return xp, D, token_supply, price_scale, A, gamma, precisions

@internal
@view
def _calc_D_ramp(
    A: uint256,
    gamma: uint256,
    xp: uint256[N_COINS],
    precisions: uint256[N_COINS],
    price_scale: uint256,
    swap: address
) -> uint256:

    math: Math = staticcall Curve(swap).MATH()
    D: uint256 = staticcall Curve(swap).D()
    if staticcall Curve(swap).future_A_gamma_time() > staticcall Curve(swap).last_timestamp():
        _xp: uint256[N_COINS] = xp
        _xp[0] *= precisions[0]
        _xp[1] = _xp[1] * price_scale * precisions[1] // PRECISION
        D = staticcall math.newton_D(A, gamma, _xp, 0)

    return D
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> Twocrypto.get_dy(0, 1, 1000000000000000000)
```

</Example>

::::

### `get_dx`
::::description[`Twocrypto.get_dx(i: uint256, j: uint256, dy: uint256, n_iter: uint256 = 5) -> uint256: view`]

Function to estimate the amount of coin `i` needed to receive `dy` of coin `j`, including fees. The result is an approximation that gets closer with more iterations. The calculation is done by [`TwocryptoView.get_dx`](../utility-contracts/views.md#get_dx).

| Input    | Type      | Description |
| -------- | --------- | ----------- |
| `i`      | `uint256` | Index of the input coin. |
| `j`      | `uint256` | Index of the output coin. |
| `dy`     | `uint256` | Amount of coin `j` to receive. |
| `n_iter` | `uint256` | Number of iterations (maximum `100`). Defaults to `5`. |

Returns: approximate amount of coin `i` needed (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

```vyper
@external
@view
def get_dx(i: uint256, j: uint256, dy: uint256, n_iter: uint256 = 5) -> uint256:
    """
    @notice Get amount of coin[i] tokens to input for swapping out dy amount
            of coin[j]
    @dev This is an approximate method, and returns estimates close to the input
         amount. Expensive to call on-chain.
    @param i index of input token. Check pool.coins(i) to get coin address at
           ith index
    @param j index of output token
    @param dy amount of input coin[j] tokens received
    @param n_iter number of iterations to run
    @return uint256 Approximate amount of input i tokens to get dy amount of j tokens.
    """
    return staticcall VIEW.get_dx(i, j, dy, self, n_iter)
```

</TabItem>
<TabItem value="TwocryptoView.vy" label="TwocryptoView.vy">

```vyper
@view
@external
def get_dx(
    i: uint256, j: uint256, dy: uint256, swap: address, n_iter: uint256 = 5
) -> uint256:

    dx: uint256 = 0
    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    fee_dy: uint256 = 0
    _dy: uint256 = dy

    # for more precise dx (but never exact), increase num loops
    for k: uint256 in range(n_iter, bound=100):
        dx, xp = self._get_dx_fee(i, j, _dy, swap)
        fee_dy = staticcall Curve(swap).fee_calc(xp) * _dy // FEE_PRECISION
        _dy = dy + fee_dy + 1

    return dx

@internal
@view
def _get_dx_fee(
    i: uint256, j: uint256, dy: uint256, swap: address
) -> (uint256, uint256[N_COINS]):

    # here, dy must include fees (and 1 wei offset)

    assert i != j and i < N_COINS and j < N_COINS, "coin index out of range"
    assert dy > 0, "do not exchange out 0 coins"

    math: Math = staticcall Curve(swap).MATH()

    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    precisions: uint256[N_COINS] = empty(uint256[N_COINS])
    price_scale: uint256 = 0
    D: uint256 = 0
    token_supply: uint256 = 0
    A: uint256 = 0
    gamma: uint256 = 0

    xp, D, token_supply, price_scale, A, gamma, precisions = self._prep_calc(swap)

    # adjust xp with output dy. dy contains fee element, which we handle later
    # (hence this internal method is called _get_dx_fee)
    xp[j] -= dy
    xp = [xp[0] * precisions[0], xp[1] * price_scale * precisions[1] // PRECISION]

    x_out: uint256[2] = staticcall math.get_y(A, gamma, xp, D, i)
    dx: uint256 = x_out[0] - xp[i]
    xp[i] = x_out[0]

    if i > 0:
        dx = dx * PRECISION // price_scale
    dx //= precisions[i]

    return dx, xp

@internal
@view
def _prep_calc(swap: address) -> (
    uint256[N_COINS],
    uint256,
    uint256,
    uint256,
    uint256,
    uint256,
    uint256[N_COINS]
):

    precisions: uint256[N_COINS] = staticcall Curve(swap).precisions()
    token_supply: uint256 = staticcall Curve(swap).totalSupply()
    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    for k: uint256 in range(N_COINS):
        xp[k] = staticcall Curve(swap).balances(k)

    price_scale: uint256 = staticcall Curve(swap).price_scale()

    A: uint256 = staticcall Curve(swap).A()
    gamma: uint256 = staticcall Curve(swap).gamma()
    D: uint256 = self._calc_D_ramp(
        A, gamma, xp, precisions, price_scale, swap
    )

    return xp, D, token_supply, price_scale, A, gamma, precisions

@internal
@view
def _calc_D_ramp(
    A: uint256,
    gamma: uint256,
    xp: uint256[N_COINS],
    precisions: uint256[N_COINS],
    price_scale: uint256,
    swap: address
) -> uint256:

    math: Math = staticcall Curve(swap).MATH()
    D: uint256 = staticcall Curve(swap).D()
    if staticcall Curve(swap).future_A_gamma_time() > staticcall Curve(swap).last_timestamp():
        _xp: uint256[N_COINS] = xp
        _xp[0] *= precisions[0]
        _xp[1] = _xp[1] * price_scale * precisions[1] // PRECISION
        D = staticcall math.newton_D(A, gamma, _xp, 0)

    return D
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> Twocrypto.get_dx(0, 1, 1000000000000000000)
```

</Example>

::::

---

## Adding and Removing Liquidity

### `add_liquidity`
::::description[`Twocrypto.add_liquidity(amounts: uint256[2], min_mint_amount: uint256, receiver: address = msg.sender, donation: bool = False) -> uint256`]

Function to add liquidity in any proportion of the two coins. The coins are pulled from `msg.sender` with `transferFrom`. Imbalanced deposits pay a fee, charged by minting fewer LP tokens; the admin share of it is moved to `admin_balances`. The call reverts with `"slippage"` if fewer than `min_mint_amount` LP tokens are minted. Except for the first deposit, [`tweak_price`](#tweak_price) then updates the price oracle and may rebalance the pool.

- **Allowlist**: if the [LP allowlist](#lp-allowlist) is enabled, `msg.sender` must be on it (not `receiver`).
- **Donations**: with `donation = True`, `receiver` must be the zero address, and the LP tokens are added to the pool's donation shares instead of being minted. Only the noise fee is charged, the allowlist is not checked, and the donation shares may not exceed `donation_shares_max_ratio` of the supply. See [Donation Mechanism](#donation-mechanism).
- **Donation protection**: regular deposits extend the donation protection period and, while it is active, pay an extra fee proportional to the remaining protection time and the donation shares.
- **First deposit**: `10**4` LP tokens (`MINIMUM_LIQUIDITY`) are minted to the pool itself and never withdrawable. A pool that requires [initialization](#pool-initialization) rejects deposits with `"!init"` until it is initialized.

| Input             | Type         | Description |
| ----------------- | ------------ | ----------- |
| `amounts`         | `uint256[2]` | Amounts of each coin to add. |
| `min_mint_amount` | `uint256`    | Minimum amount of LP tokens to mint. |
| `receiver`        | `address`    | Receiver of the LP tokens. Defaults to `msg.sender`. Must be the zero address for donations. |
| `donation`        | `bool`       | Whether the liquidity is a donation. Defaults to `False`. |

Returns: amount of LP tokens minted, or added to donation shares (`uint256`).

Emits: `AddLiquidity` event, plus a `Transfer` event for regular deposits or a `Donation` event for donations.

<SourceCode>

```vyper
event AddLiquidity:
    provider: indexed(address)
    receiver: indexed(address)
    token_amounts: uint256[N_COINS]
    fee: uint256
    token_supply: uint256
    price_scale: uint256

event Donation:
    donor: indexed(address)
    token_amounts: uint256[N_COINS]

MINIMUM_LIQUIDITY: constant(uint256) = 10**4

@external
@nonreentrant
def add_liquidity(
    amounts: uint256[N_COINS],
    min_mint_amount: uint256,
    receiver: address = msg.sender,
    donation: bool = False
) -> uint256:
    """
    @notice Adds liquidity into the pool.
    @param amounts Amounts of each coin to add.
    @param min_mint_amount Minimum amount of LP to mint.
    @param receiver Address to send the LP tokens to. Default is msg.sender
    @param donation Whether the liquidity is an unrecoverable donation, if True receiver is ignored.
    @return uint256 Amount of LP tokens issued (to receiver or donation buffer).
    """

    assert amounts[0] + amounts[1] > 0, "!amounts"

    if not donation and self.lp_allowlist[empty(address)]:
        # self.lp_allowlist[empty(address)] is the flag for whether the allowlist is enabled.
        assert self.lp_allowlist[msg.sender], "!wl"
    # --------------------- Get prices, balances -----------------------------

    old_balances: uint256[N_COINS] = self.balances

    ########################## TRANSFER IN <-------

    amounts_received: uint256[N_COINS] = empty(uint256[N_COINS])
    # This variable will contain the old balances + the amounts received.
    balances: uint256[N_COINS] = self.balances
    for i: uint256 in range(N_COINS):
        if amounts[i] > 0:
            # Updates self.balances here:
            amounts_received[i] = self._transfer_in(
                i,
                amounts[i],
                msg.sender,
                False,  # <--------------------- Disable optimistic transfers.
            )
            balances[i] += amounts_received[i]

    price_scale: uint256 = self.cached_price_scale
    xp: uint256[N_COINS] = self._xp(balances, price_scale)
    old_xp: uint256[N_COINS] = self._xp(old_balances, price_scale)

    # -------------------- Empty pool case
    if self.D == 0:
        assert not donation  # dev: "donation not allowed on empty pool"
        assert self.deploy_eoa == empty(address), "!init" # also check if pool needs to be initialized

    # -------------------- Calculate LP tokens to mint -----------------------

    A_gamma: uint256[2] = self._A_gamma()
    old_D: uint256 = self._get_D(A_gamma, old_xp)
    D: uint256 = staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, 0)

    token_supply: uint256 = self.totalSupply
    vp_preop: uint256 = self.virtual_price
    if old_D > 0:
        vp_preop = 10**18 * self._xcp(old_D, price_scale) // token_supply

    d_token: uint256 = 0
    if old_D > 0:
        d_token = token_supply * D // old_D - token_supply
    else:
        d_token = self._xcp(D, price_scale)  # <----- Making initial virtual price equal to 1.

    assert d_token > 0, "nothing minted"

    d_token_fee: uint256 = 0
    if old_D > 0:
        d_token_fee = (
            self._calc_token_fee(amounts_received, xp, donation, True) * d_token // FEE_PRECISION + 1
        ) # for donations - we only take NOISE_FEE (check _calc_token_fee)
        d_token -= d_token_fee

        if not donation:
            if d_token_fee > 0 and self.reserved_profit_fraction > 0 and self.admin_fee > 0:
                # Convert the admin's share of the LP haircut into a pro-rata
                # token balance using the no-fee supply basis.
                fee_supply: uint256 = token_supply + d_token + d_token_fee
                local_balances: uint256[N_COINS] = self._apply_admin_d_token_fee(
                    balances,
                    d_token_fee,
                    fee_supply,
                )
                xp = self._xp(local_balances, price_scale)
                D = staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, 0)

        if donation:
            assert receiver == empty(address), "nonzero receiver"
            new_donation_shares: uint256 = self.donation_shares + d_token
            assert new_donation_shares * PRECISION // (token_supply + d_token) <= self.donation_shares_max_ratio, "donation above cap!"

            # When adding donation, if the previous one hasn't been fully released we preserve
            # the currently unlocked donation [given by `self._donation_shares()`] by updating
            # `self.last_donation_release_ts` as if a single virtual donation of size `new_donation_shares`
            # was made in past and linearly unlocked reaching `self._donation_shares()` at the current time.

            # We want the following equality to hold:
            # self._donation_shares() = new_donation_shares * (new_elapsed / self.donation_duration)
            # We can rearrange this to find the new elapsed time (imitating one large virtual donation):
            # => new_elapsed = self._donation_shares() * self.donation_duration / new_donation_shares
            # edge case: if self.donation_shares = 0, then self._donation_shares() is 0
            # and new_elapsed = 0, thus initializing last_donation_release_ts = block.timestamp
            new_elapsed: uint256 = self._donation_shares(False) * self.donation_duration // new_donation_shares

            # Additional observations:
            # new_elapsed = (old_pool * old_elapsed / D) * D / new_pool = old_elapsed * (old_pool / new_pool)
            # => new_elapsed is always smaller than old_elapsed
            # and self.last_donation_release_ts is carried forward propotionally to new donation size.
            self.last_donation_release_ts = block.timestamp - new_elapsed

            # Credit donation: we don't explicitly mint lp tokens, but increase total supply
            self.donation_shares = new_donation_shares
            self.totalSupply += d_token
            log Donation(donor=msg.sender, token_amounts=amounts_received)
        else:
            # --- Donation Protection & LP Spam Penalty ---
            # Extend protection to shield against donation extraction via sandwich attacks.
            # A penalty is applied for extending the protection to disincentivize spamming.
            relative_lp_add: uint256 = d_token * PRECISION // (token_supply + d_token)
            if relative_lp_add > 0 and self.donation_shares > 0:  # sub-precision additions are expensive to stack
                # Extend protection period
                protection_period: uint256 = self.donation_protection_period
                lp_threshold: uint256 = self.donation_protection_lp_threshold
                # relative_lp_add <= PRECISION, protection_period < 30 days,
                # and remainder < lp_threshold <= PRECISION.
                raw_extension: uint256 = unsafe_add(
                    unsafe_mul(relative_lp_add, protection_period),
                    self.donation_protection_extension_remainder
                )
                extension_seconds: uint256 = unsafe_div(raw_extension, lp_threshold)
                current_expiry: uint256 = max(self.donation_protection_expiry_ts, block.timestamp)
                max_expiry: uint256 = unsafe_add(block.timestamp, protection_period)
                uncapped_expiry: uint256 = unsafe_add(current_expiry, extension_seconds)
                if uncapped_expiry >= max_expiry:
                    self.donation_protection_expiry_ts = max_expiry
                    self.donation_protection_extension_remainder = 0
                else:
                    self.donation_protection_expiry_ts = uncapped_expiry
                    self.donation_protection_extension_remainder = raw_extension % lp_threshold

            # Regular liquidity addition
            self.mint(receiver, d_token)

        price_scale = self.tweak_price(A_gamma, xp, D, vp_preop)

    else:

        # instantiating an empty pool:
        assert d_token > MINIMUM_LIQUIDITY # dev: "initial liquidity too low"

        # The first deposit skips tweak_price, so check the committed state here.
        self._assert_balance(xp, D, A_gamma[1])

        self.D = D
        self.virtual_price = 10**18
        self.xcp_profit = 10**18
        self.lp_xcp_profit = 10**18

        self.mint(self, MINIMUM_LIQUIDITY)
        d_token -= MINIMUM_LIQUIDITY
        self.mint(receiver, d_token)
        self._update_policy_state(
            xp,
            price_scale,
            self.cached_price_oracle,
            self.last_prices,
            self.virtual_price,
            self.xcp_profit,
            self.D,
            True,
        )
    assert d_token >= min_mint_amount, "slippage"

    # ---------------------------------------------- Log and claim admin fees.

    log AddLiquidity(
        provider=msg.sender,
        receiver=receiver,
        token_amounts=amounts_received,
        fee=d_token_fee,
        token_supply=self.totalSupply,
        price_scale=price_scale
    )

    return d_token

@internal
def _transfer_in(
    _coin_idx: uint256,
    _dx: uint256,
    sender: address,
    expect_optimistic_transfer: bool,
) -> uint256:
    """
    @notice Transfers `_coin` from `sender` to `self` and calls `callback_sig`
            if it is not empty.
    @params _coin_idx uint256 Index of the coin to transfer in.
    @params dx amount of `_coin` to transfer into the pool.
    @params sender address to transfer `_coin` from.
    @params expect_optimistic_transfer bool True if pool expects user to transfer.
            This is only enabled for exchange_received.
    @return The amount of tokens received.
    """
    coin_balance: uint256 = staticcall IERC20(coins[_coin_idx]).balanceOf(self)

    if expect_optimistic_transfer:  # Only enabled in exchange_received:
        # it expects the caller of exchange_received to have sent tokens to
        # the pool before calling this method.

        # If someone donates extra tokens to the contract: acknowledge them.
        # We only want to know if there are dx amount of tokens. Anything extra,
        # we include. This is why we need to check if received_amounts (which
        # accounts for coin balances of the contract) is atleast dx.
        # If we checked for received_amounts == dx, an extra transfer without a
        # call to exchange_received will break the method.
        dx: uint256 = coin_balance - self.balances[_coin_idx] - self.admin_balances[_coin_idx]
        assert dx >= _dx, "!coins"

        # Adjust balances
        self.balances[_coin_idx] += dx

        return dx

    # ----------------------------------------------- ERC20 transferFrom flow.

    # EXTERNAL CALL
    assert extcall IERC20(coins[_coin_idx]).transferFrom(
        sender,
        self,
        _dx,
        default_return_value=True
    ), "!transferFrom"

    dx: uint256 = staticcall IERC20(coins[_coin_idx]).balanceOf(self) - coin_balance
    self.balances[_coin_idx] += dx
    return dx

@internal
@view
def _calc_token_fee(amounts: uint256[N_COINS],
                    xp: uint256[N_COINS],
                    donation: bool = False,
                    deposit: bool = False,
                    from_view: bool = False) -> uint256:

    if donation:
        # Donation fees are 0, but NOISE_FEE is required for numerical stability
        return NOISE_FEE

    surplus_amounts: uint256[N_COINS] = amounts
    if from_view and deposit:
        # When quoting deposits from the view path, liquidity has not yet been
        # added to balances in storage.
        surplus_amounts = [0, 0]

    # the ratio of the balances before the liquidity operation
    # balances[0] / balances[1] (adjusted for fixed precisions)
    balances_ratio: uint256 = (self.balances[0] - surplus_amounts[0]) * PRECISIONS[0] * PRECISION // ((self.balances[1] - surplus_amounts[1]) * PRECISIONS[1])
    # We calculate the fee based on the impact on the spot balances.
    # For this reason here (AND ONLY HERE) we use the balances ratio and not
    # the price_scale in self._xp().
    amounts = self._xp(amounts, balances_ratio)

    # fee = sum(amounts_i - avg(amounts)) * fee' / sum(amounts)
    # fee' = _fee(xp) * N_COINS / (4 * (N_COINS - 1)) = _fee(xp)/2 (for N_COINS=2)
    fee: uint256 = unsafe_div(
        unsafe_mul(self._fee(xp), N_COINS),
        unsafe_mul(4, unsafe_sub(N_COINS, 1))
    )

    S: uint256 = 0
    for _x: uint256 in amounts:
        S += _x

    avg: uint256 = unsafe_div(S, N_COINS)
    Sdiff: uint256 = 0

    for _x: uint256 in amounts:
        if _x > avg:
            Sdiff += unsafe_sub(_x, avg)
        else:
            Sdiff += unsafe_sub(avg, _x)

    lp_spam_penalty_fee: uint256 = 0
    if deposit:
        # Penalty fee for spamming add_liquidity into the pool
        current_expiry: uint256 = self.donation_protection_expiry_ts
        if current_expiry > block.timestamp:
            # The penalty is proportional to the remaining protection time and the current pool fee.
            protection_factor: uint256 = min(
                unsafe_div(unsafe_sub(current_expiry, block.timestamp) * PRECISION, self.donation_protection_period),
                PRECISION
                )
            # Penalty is also proportional to donation shares amount relative to max donations ratio.
            lp_spam_penalty_fee = min(
                fee, # it can't be larger than fee
                unsafe_div(
                    protection_factor * fee * self.donation_shares // self.totalSupply,
                    self.donation_shares_max_ratio # unsafe div because ratio > 0
                    )
            )
    return fee * Sdiff // S + NOISE_FEE + lp_spam_penalty_fee

@internal
def _apply_admin_d_token_fee(
    local_balances: uint256[N_COINS],
    d_token_fee: uint256,
    fee_supply: uint256,
) -> uint256[N_COINS]:
    admin_d_token_fee: uint256 = unsafe_div(
        d_token_fee * self.reserved_profit_fraction * self.admin_fee,
        FEE_PRECISION * FEE_PRECISION
    )
    if admin_d_token_fee > 0:
        admin_amount: uint256 = 0
        for i: uint256 in range(N_COINS):
            admin_amount = unsafe_div(local_balances[i] * admin_d_token_fee, fee_supply)
            self.admin_balances[i] += admin_amount
            self.balances[i] -= admin_amount
            local_balances[i] -= admin_amount
    return local_balances

@internal
@view
def _donation_shares(_donation_protection: bool = True) -> uint256:
    """
    @notice Calculates the amount of donation shares that are unlocked and not under protection.
    @dev This function accounts for both time-based release and add_liquidity-based protection.
    """
    donation_shares: uint256 = self.donation_shares
    if donation_shares == 0:
        return 0

    # --- Time-based release of donation shares ---
    elapsed: uint256 = block.timestamp - self.last_donation_release_ts
    unlocked_shares: uint256 = min(donation_shares, unsafe_div(donation_shares * elapsed, self.donation_duration))

    if not _donation_protection:
        # if donation protection is disabled, return the total amount of unlocked donation shares
        # this is needed to calculate new timestamp for overlapping donations in add_liquidity
        # otherwise must always be called with donation_protection=True
        return unlocked_shares

    # --- Donation protection damping factor ---
    protection_factor: uint256 = 0
    expiry: uint256 = self.donation_protection_expiry_ts
    if expiry > block.timestamp:
        # unsafe_sub is safe due to if condition
        protection_factor = min(
            unsafe_div((unsafe_sub(expiry, block.timestamp) * PRECISION), self.donation_protection_period),
            PRECISION)

    return unsafe_div(unlocked_shares * (PRECISION - protection_factor), PRECISION)

@internal
@view
def _get_D(A_gamma: uint256[2], xp: uint256[N_COINS]) -> uint256:
    # Normally we need self.D, however, if A and/or gamma are ramping,
    # we need to recalculate D using the current A and gamma values.
    if self._is_ramping():
        # ongoing ramping, recalculate D
        return staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, 0)
    else:
        # not ramping, use self.D from storage
        return self.D

@internal
@pure
def _assert_balance(xp: uint256[N_COINS], D: uint256, gamma: uint256):
    # Post-operation guard: the state we commit must be one that
    # TwocryptoMath.get_y can still trade from. Three conditions:
    #   1. D is inside get_y's range [1e17, 1e33].
    #   2. The two scaled balances are within 1_000:1 of each other (tighter
    #      than math's 10_000:1 Newton guard, which stays the hard limit).
    #   3. Each balance is within `upper` times its balanced amount D/2, in
    #      either direction. This is get_y's own input check (K0_i against
    #      lim_mul): 100x up to gamma 2e16, shrinking to about 10x at
    #      MAX_GAMMA.
    # A single assert keeps the blueprint under the contract size limit.

    # Bounds for condition 3, scaled by 1e18 (1e18 = balanced).
    upper: uint256 = 100 * 10**18  # 100x
    if gamma > 2 * 10**16:
        upper = unsafe_div(2 * 10**36, gamma)  # 100x * 2e16 / gamma; gamma > 0 here
    lower: uint256 = unsafe_div(10**36, upper)  # 1 / upper; upper > 1e19

    # Each balance as a multiple of its balanced amount D/2 (1e18 = balanced).
    # D == 0 gives 0, and a zero balance gives 0: both fail `lower`.
    rel_0: uint256 = unsafe_div(2 * 10**18 * xp[0], D)
    rel_1: uint256 = unsafe_div(2 * 10**18 * xp[1], D)

    assert (
        D >= 10**17 and D <= 10**33 and  # 1
        unsafe_div(max(xp[0], xp[1]), min(xp[0], xp[1])) < 1_000 and  # 2
        rel_0 >= lower and rel_0 <= upper and  # 3
        rel_1 >= lower and rel_1 <= upper
    ), "!balance"

@internal
def mint(_to: address, _value: uint256) -> bool:
    """
    @dev Mint an amount of the token and assigns it to an account.
         This encapsulates the modification of balances such that the
         proper events are emitted.
    @param _to The account that will receive the created tokens.
    @param _value The amount that will be created.
    @return bool Success.
    """
    self.totalSupply += _value
    self.balanceOf[_to] += _value

    log Transfer(sender=empty(address), receiver=_to, value=_value)
    return True
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.add_liquidity([1000000000000000000, 1000000000000000000], 0)
>>> Twocrypto.add_liquidity([1000000000000000000, 0], 0, '0x989AEb4d175e16225E39E87d0D97A3360524AD80')
>>> Twocrypto.add_liquidity([1000000000000000000, 0], 0, '0x0000000000000000000000000000000000000000', True)
```

</Example>

::::

### `remove_liquidity`
::::description[`Twocrypto.remove_liquidity(amount: uint256, min_amounts: uint256[2], receiver: address = msg.sender) -> uint256[2]`]

Function to burn `amount` LP tokens and withdraw both coins in proportion to the pool's balances. No fees are charged, and the method makes no calls to the math contract, so it keeps working even if the invariant math fails. This makes it the safest way to exit the pool. Donation shares count toward the total supply, so they cannot be withdrawn.

| Input         | Type         | Description |
| ------------- | ------------ | ----------- |
| `amount`      | `uint256`    | Amount of LP tokens to burn. |
| `min_amounts` | `uint256[2]` | Minimum amounts of each coin to receive. |
| `receiver`    | `address`    | Receiver of the coins. Defaults to `msg.sender`. |

Returns: amounts of each coin received (`uint256[2]`).

Emits: `RemoveLiquidity` and `Transfer` events.

<SourceCode>

```vyper
event RemoveLiquidity:
    provider: indexed(address)
    token_amounts: uint256[N_COINS]
    token_supply: uint256

@external
@nonreentrant
def remove_liquidity(
    amount: uint256,
    min_amounts: uint256[N_COINS],
    receiver: address = msg.sender,
) -> uint256[N_COINS]:
    """
    @notice This withdrawal method is very safe, does no complex math since
            tokens are withdrawn in balanced proportions. No fees are charged.
    @dev This function intentionally does not rely on any external call to the
            the math contract to make sure that failures in the invariant don't
            prevent users from withdrawing their funds.
    @param amount Amount of LP tokens to burn
    @param min_amounts Minimum amounts of tokens to withdraw
    @param receiver Address to send the withdrawn tokens to
    @return uint256[N_COINS] Amount of pool tokens received by the `receiver`
    """


    # -------------------------------------------------------- Burn LP tokens.

    # We cache the total supply to avoid multiple SLOADs. It is important to do
    # this before the burnFrom call, as the burnFrom call will reduce the supply.
    total_supply: uint256 = self.totalSupply
    self.burnFrom(msg.sender, amount)

    withdraw_amounts: uint256[N_COINS] = empty(uint256[N_COINS])
    D: uint256 = self.D # no ramping adjustment to preserve safety of balanced removal

    for i: uint256 in range(N_COINS):
        # Withdraws slightly less -> favors LPs already
        withdraw_amounts[i] = self.balances[i] * amount // total_supply

        assert withdraw_amounts[i] >= min_amounts[i], "slippage"

    # Reduce D proportionally to the amount of tokens leaving. Since withdrawals
    # are balanced, this is a simple subtraction.
    self.D = D - unsafe_div(D * amount, total_supply)

    # ---------------------------------- Transfers ---------------------------

    for i: uint256 in range(N_COINS):
        # _transfer_out updates self.balances here. Update to state occurs
        # before external calls:
        self._transfer_out(i, withdraw_amounts[i], receiver)

    if amount > 0 and self.POLICY != empty(Policy):
        price_scale: uint256 = self.cached_price_scale
        self._update_policy_state(
            self._xp(self.balances, price_scale),
            price_scale,
            self.cached_price_oracle,
            self.last_prices,
            self.virtual_price,
            self.xcp_profit,
            self.D,
            False,
        )

    # We intentionally use the unadjusted `amount` here as the amount of lp
    # tokens burnt is `amount`, regardless of the rounding error.
    log RemoveLiquidity(provider=msg.sender, token_amounts=withdraw_amounts, token_supply=total_supply - amount)

    return withdraw_amounts

@internal
def _transfer_out(_coin_idx: uint256, _amount: uint256, receiver: address):
    """
    @notice Transfer a single token from the pool to receiver.
    @params _coin_idx uint256 Index of the token to transfer out
    @params _amount Amount of token to transfer out
    @params receiver Address to send the tokens to
    """

    # Adjust balances before handling transfers:
    self.balances[_coin_idx] -= _amount

    # EXTERNAL CALL
    assert extcall IERC20(coins[_coin_idx]).transfer(
        receiver,
        _amount,
        default_return_value=True
    ), "!transfer"

@internal
def burnFrom(_to: address, _value: uint256) -> bool:
    """
    @dev Burn an amount of the token from a given account.
    @param _to The account whose tokens will be burned.
    @param _value The amount that will be burned.
    @return bool Success.
    """
    self.totalSupply -= _value
    self.balanceOf[_to] -= _value

    log Transfer(sender=_to, receiver=empty(address), value=_value)
    return True
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.remove_liquidity(1000000000000000000, [0, 0])
```

</Example>

::::

### `remove_liquidity_one_coin`
::::description[`Twocrypto.remove_liquidity_one_coin(lp_token_amount: uint256, i: uint256, min_amount: uint256, receiver: address = msg.sender) -> uint256`]

Function to burn `lp_token_amount` LP tokens and withdraw only coin `i`. This is [`remove_liquidity_fixed_out`](#remove_liquidity_fixed_out) with the amount of the other coin fixed at `0`. A fee reduces the amount received; its admin share is moved to `admin_balances`. Afterwards, [`tweak_price`](#tweak_price) updates the price oracle and may rebalance the pool. Accrued admin fees are sent to the fee receiver first (see [Fees and Admin Fees](#fees-and-admin-fees)).

| Input             | Type      | Description |
| ----------------- | --------- | ----------- |
| `lp_token_amount` | `uint256` | Amount of LP tokens to burn. |
| `i`               | `uint256` | Index of the coin to withdraw. |
| `min_amount`      | `uint256` | Minimum amount of coin `i` to receive. |
| `receiver`        | `address` | Receiver of the coins. Defaults to `msg.sender`. |

Returns: amount of coin `i` received (`uint256`).

Emits: `RemoveLiquidityOne` and `Transfer` events, and a `ClaimAdminFee` event if admin fees are sent.

<SourceCode>

```vyper
event RemoveLiquidityOne:
    provider: indexed(address)
    token_amount: uint256
    coin_index: uint256
    coin_amount: uint256
    approx_fee: uint256
    packed_price_scale: uint256

@external
@nonreentrant
def remove_liquidity_one_coin(
    lp_token_amount: uint256,
    i: uint256,
    min_amount: uint256,
    receiver: address = msg.sender
) -> uint256:
    """
    @notice Withdraw liquidity in a single coin.
    @param lp_token_amount Amount of LP tokens to burn.
    @param i Index of the coin to withdraw.
    @param min_amount Minimum amount of coin[i] to withdraw.
    @param receiver Address to send the withdrawn tokens to
    @return Amount of coin[i] tokens received by the `receiver`
    """
    return self._remove_liquidity_fixed_out(
        lp_token_amount,
        1 - i, # Here we flip i because we want to constrain the other coin to be zero.
        0, # We set the amount of coin[1 - i] to be withdrawn to 0.
        min_amount,
        receiver,
    )

@internal
def _remove_liquidity_fixed_out(
    token_amount: uint256,
    i: uint256,
    amount_i: uint256,
    min_amount_j: uint256,
    receiver: address,
) -> uint256:

    self._claim_admin_fees()

    A_gamma: uint256[2] = self._A_gamma()

    # Amount of coin[j] withdrawn.
    dy: uint256 = 0
    # New value of D after the withdrawal.
    D: uint256 = 0
    # New scaled balances after the withdrawal.
    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    approx_fee: uint256 = 0

    # ------------------------------------------------------------------------

    dy, D, xp, approx_fee = self._calc_withdraw_fixed_out(
        A_gamma,
        token_amount,
        i,
        amount_i,
    )

    assert dy >= min_amount_j, "slippage"

    price_scale_preop: uint256 = self.cached_price_scale
    D_preop: uint256 = self._get_D(A_gamma, self._xp(self.balances, price_scale_preop))
    vp_preop: uint256 = 10**18 * self._xcp(D_preop, price_scale_preop) // self.totalSupply

    j: uint256 = 1 - i
    d_token_fee: uint256 = approx_fee * token_amount // FEE_PRECISION + 1

    if d_token_fee > 0 and self.reserved_profit_fraction > 0 and self.admin_fee > 0:
        # Fixed-out withdrawal fees are charged in LP-token units by reducing
        # the effective D burned. Convert the admin's share of that retained
        # LP fee into a balanced slice of post-withdraw token balances.
        fee_supply: uint256 = self.totalSupply - token_amount + d_token_fee
        local_balances: uint256[N_COINS] = self.balances
        local_balances[i] -= amount_i
        local_balances[j] -= dy
        local_balances = self._apply_admin_d_token_fee(
            local_balances,
            d_token_fee,
            fee_supply,
        )
        xp = self._xp(local_balances, price_scale_preop)
        D = staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, 0)

    # ---------------------------- State Updates -----------------------------

    self.burnFrom(msg.sender, token_amount)

    price_scale: uint256 = self.tweak_price(A_gamma, xp, D, vp_preop)

    if amount_i != 0:
        # one-sided withdrawals call with amount_i = 0, save extcall here
        self._transfer_out(i, amount_i, receiver)

    self._transfer_out(j, dy, receiver)

    token_amounts: uint256[N_COINS] = empty(uint256[N_COINS])
    token_amounts[i] = amount_i
    token_amounts[j] = dy

    if amount_i == 0:
        log RemoveLiquidityOne(
            provider=msg.sender,
            token_amount=token_amount,
            coin_index=j,
            coin_amount=dy,
            approx_fee=d_token_fee, # LP units, not coins!
            packed_price_scale=price_scale
        )
    else:
        log RemoveLiquidityImbalance(
            provider=msg.sender,
            lp_token_amount=token_amount,
            token_amounts=token_amounts,
            approx_fee=d_token_fee, # LP units
            price_scale=price_scale
        )

    return dy

@internal
@view
def _calc_withdraw_fixed_out(
    A_gamma: uint256[2],
    lp_token_amount: uint256,
    i: uint256,
    amount_i: uint256,
) -> (uint256, uint256, uint256[N_COINS], uint256):
    """
    Withdraws specified number of LP tokens while amount of coin `i` is also specified
    """

    token_supply: uint256 = self.totalSupply
    assert lp_token_amount <= token_supply, "!amount"

    # Since N_COINS = 2, we don't need to check if i < N_COINS
    # because j = 1 - i will underflow for any i > 1
    j: uint256 = 1 - i

    balances: uint256[N_COINS] = self.balances

    # -------------------------- Calculate D0 and xp -------------------------

    price_scale: uint256 = self.cached_price_scale
    xp: uint256[N_COINS] = self._xp(balances, price_scale)
    D: uint256 = self._get_D(A_gamma, xp)

    # We adjust D not to take into account any donated amount. Donations
    # should never be withdrawable by the LPs.

    # ------------------------------ Amounts calc ----------------------------
    dD: uint256 = unsafe_div(lp_token_amount * D, token_supply)
    xp_new: uint256[N_COINS] = xp

    price_scales: uint256[N_COINS] = [PRECISION * PRECISIONS[0], price_scale * PRECISIONS[1]]

    # amountsp (amounts * p) is the dx and dy amounts that the user will receive
    # after the withdrawal scaled for the price scale (p).
    amountsp: uint256[N_COINS] = empty(uint256[N_COINS])
    # This withdrawal method fixes the amount of token i to be withdrawn,
    # this is why here we don't compute amountsp[i] but we give it as a
    # constraint (after appropriate scaling).
    amountsp[i] = unsafe_div(amount_i * price_scales[i] + PRECISION - 1, PRECISION)
    xp_new[i] -= amountsp[i]

    # We compute the position on the y axis after a withdrawal of dD with the constraint
    # that xp_new[i] has been reduced by amountsp[i]. This is the new position on the curve
    # after the withdrawal without applying fees.
    y: uint256 = (staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp_new, D - dD, j))[0] + 1
    amountsp[j] = xp[j] - y
    xp_new[j] = y

    # _calc_token_fee expects unscaled amounts and without decimals
    # adjustments.
    amounts: uint256[N_COINS] = empty(uint256[N_COINS])
    amounts[i] = amount_i
    if i == 0:
        amounts[1] = amountsp[1] * PRECISION // PRECISIONS[1] // price_scale
    else:
        amounts[0] = amountsp[0] // PRECISIONS[0]

    assert amounts[0] + amounts[1] > 0, "!tokens"
    # The only way to compute the fees is to simulate a withdrawal as we have done
    # above and then rewind and apply the fees.
    approx_fee: uint256 = self._calc_token_fee(amounts, xp_new)
    dD -= dD * approx_fee // FEE_PRECISION + 1

    # Same reasoning as before except now we're charging fees.
    y = (staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp_new, D - dD, j))[0] + 1
    # We descale y to obtain the amount dy in balances and not scaled balances.
    dy: uint256 = (xp[j] - y) * PRECISION // price_scales[j]
    xp_new[j] = y

    return dy, D - dD, xp_new, approx_fee

@internal
@view
def _calc_token_fee(amounts: uint256[N_COINS],
                    xp: uint256[N_COINS],
                    donation: bool = False,
                    deposit: bool = False,
                    from_view: bool = False) -> uint256:

    if donation:
        # Donation fees are 0, but NOISE_FEE is required for numerical stability
        return NOISE_FEE

    surplus_amounts: uint256[N_COINS] = amounts
    if from_view and deposit:
        # When quoting deposits from the view path, liquidity has not yet been
        # added to balances in storage.
        surplus_amounts = [0, 0]

    # the ratio of the balances before the liquidity operation
    # balances[0] / balances[1] (adjusted for fixed precisions)
    balances_ratio: uint256 = (self.balances[0] - surplus_amounts[0]) * PRECISIONS[0] * PRECISION // ((self.balances[1] - surplus_amounts[1]) * PRECISIONS[1])
    # We calculate the fee based on the impact on the spot balances.
    # For this reason here (AND ONLY HERE) we use the balances ratio and not
    # the price_scale in self._xp().
    amounts = self._xp(amounts, balances_ratio)

    # fee = sum(amounts_i - avg(amounts)) * fee' / sum(amounts)
    # fee' = _fee(xp) * N_COINS / (4 * (N_COINS - 1)) = _fee(xp)/2 (for N_COINS=2)
    fee: uint256 = unsafe_div(
        unsafe_mul(self._fee(xp), N_COINS),
        unsafe_mul(4, unsafe_sub(N_COINS, 1))
    )

    S: uint256 = 0
    for _x: uint256 in amounts:
        S += _x

    avg: uint256 = unsafe_div(S, N_COINS)
    Sdiff: uint256 = 0

    for _x: uint256 in amounts:
        if _x > avg:
            Sdiff += unsafe_sub(_x, avg)
        else:
            Sdiff += unsafe_sub(avg, _x)

    lp_spam_penalty_fee: uint256 = 0
    if deposit:
        # Penalty fee for spamming add_liquidity into the pool
        current_expiry: uint256 = self.donation_protection_expiry_ts
        if current_expiry > block.timestamp:
            # The penalty is proportional to the remaining protection time and the current pool fee.
            protection_factor: uint256 = min(
                unsafe_div(unsafe_sub(current_expiry, block.timestamp) * PRECISION, self.donation_protection_period),
                PRECISION
                )
            # Penalty is also proportional to donation shares amount relative to max donations ratio.
            lp_spam_penalty_fee = min(
                fee, # it can't be larger than fee
                unsafe_div(
                    protection_factor * fee * self.donation_shares // self.totalSupply,
                    self.donation_shares_max_ratio # unsafe div because ratio > 0
                    )
            )
    return fee * Sdiff // S + NOISE_FEE + lp_spam_penalty_fee
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.remove_liquidity_one_coin(1000000000000000000, 0, 0)
```

</Example>

::::

### `remove_liquidity_fixed_out`
::::description[`Twocrypto.remove_liquidity_fixed_out(token_amount: uint256, i: uint256, amount_i: uint256, min_amount_j: uint256, receiver: address = msg.sender) -> uint256`]

Function to burn `token_amount` LP tokens and withdraw exactly `amount_i` of coin `i`, plus the amount of the other coin `j = 1 - i` that the remaining value buys, after fees. A fee is charged as in [`remove_liquidity_one_coin`](#remove_liquidity_one_coin), and accrued admin fees are sent to the fee receiver first.

The emitted event depends on `amount_i`: `RemoveLiquidityOne` if it is `0`, `RemoveLiquidityImbalance` otherwise. In both events, `approx_fee` is in LP tokens, not coins.

| Input          | Type      | Description |
| -------------- | --------- | ----------- |
| `token_amount` | `uint256` | Amount of LP tokens to burn. |
| `i`            | `uint256` | Index of the coin withdrawn in a fixed amount. |
| `amount_i`     | `uint256` | Exact amount of coin `i` to withdraw. |
| `min_amount_j` | `uint256` | Minimum amount of coin `j = 1 - i` to receive. |
| `receiver`     | `address` | Receiver of the coins. Defaults to `msg.sender`. |

Returns: amount of coin `j` received (`uint256`).

Emits: `RemoveLiquidityImbalance` or `RemoveLiquidityOne` event, `Transfer` event, and a `ClaimAdminFee` event if admin fees are sent.

<SourceCode>

```vyper
event RemoveLiquidityImbalance:
    provider: indexed(address)
    lp_token_amount: uint256
    token_amounts: uint256[N_COINS]
    approx_fee: uint256
    price_scale: uint256

event RemoveLiquidityOne:
    provider: indexed(address)
    token_amount: uint256
    coin_index: uint256
    coin_amount: uint256
    approx_fee: uint256
    packed_price_scale: uint256

@external
@nonreentrant
def remove_liquidity_fixed_out(
    token_amount: uint256,
    i: uint256,
    amount_i: uint256,
    min_amount_j: uint256,
    receiver: address = msg.sender
) -> uint256:
    """
    @notice Withdrawal where amount of token i is specified
    @param token_amount LP Token amount to burn
    @param i Index of the coin to withdraw
    @param amount_i exact amount of token i which will be withdrawn
    @param min_amount_j Minimum amount of token j=1-i to withdraw.
    @param receiver Address to send the withdrawn tokens to
    @return Amount of tokens at index j=1-i received by the `receiver`
    """
    return self._remove_liquidity_fixed_out(
        token_amount,
        i,
        amount_i,
        min_amount_j,
        receiver,
    )

@internal
def _remove_liquidity_fixed_out(
    token_amount: uint256,
    i: uint256,
    amount_i: uint256,
    min_amount_j: uint256,
    receiver: address,
) -> uint256:

    self._claim_admin_fees()

    A_gamma: uint256[2] = self._A_gamma()

    # Amount of coin[j] withdrawn.
    dy: uint256 = 0
    # New value of D after the withdrawal.
    D: uint256 = 0
    # New scaled balances after the withdrawal.
    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    approx_fee: uint256 = 0

    # ------------------------------------------------------------------------

    dy, D, xp, approx_fee = self._calc_withdraw_fixed_out(
        A_gamma,
        token_amount,
        i,
        amount_i,
    )

    assert dy >= min_amount_j, "slippage"

    price_scale_preop: uint256 = self.cached_price_scale
    D_preop: uint256 = self._get_D(A_gamma, self._xp(self.balances, price_scale_preop))
    vp_preop: uint256 = 10**18 * self._xcp(D_preop, price_scale_preop) // self.totalSupply

    j: uint256 = 1 - i
    d_token_fee: uint256 = approx_fee * token_amount // FEE_PRECISION + 1

    if d_token_fee > 0 and self.reserved_profit_fraction > 0 and self.admin_fee > 0:
        # Fixed-out withdrawal fees are charged in LP-token units by reducing
        # the effective D burned. Convert the admin's share of that retained
        # LP fee into a balanced slice of post-withdraw token balances.
        fee_supply: uint256 = self.totalSupply - token_amount + d_token_fee
        local_balances: uint256[N_COINS] = self.balances
        local_balances[i] -= amount_i
        local_balances[j] -= dy
        local_balances = self._apply_admin_d_token_fee(
            local_balances,
            d_token_fee,
            fee_supply,
        )
        xp = self._xp(local_balances, price_scale_preop)
        D = staticcall MATH.newton_D(A_gamma[0], A_gamma[1], xp, 0)

    # ---------------------------- State Updates -----------------------------

    self.burnFrom(msg.sender, token_amount)

    price_scale: uint256 = self.tweak_price(A_gamma, xp, D, vp_preop)

    if amount_i != 0:
        # one-sided withdrawals call with amount_i = 0, save extcall here
        self._transfer_out(i, amount_i, receiver)

    self._transfer_out(j, dy, receiver)

    token_amounts: uint256[N_COINS] = empty(uint256[N_COINS])
    token_amounts[i] = amount_i
    token_amounts[j] = dy

    if amount_i == 0:
        log RemoveLiquidityOne(
            provider=msg.sender,
            token_amount=token_amount,
            coin_index=j,
            coin_amount=dy,
            approx_fee=d_token_fee, # LP units, not coins!
            packed_price_scale=price_scale
        )
    else:
        log RemoveLiquidityImbalance(
            provider=msg.sender,
            lp_token_amount=token_amount,
            token_amounts=token_amounts,
            approx_fee=d_token_fee, # LP units
            price_scale=price_scale
        )

    return dy

@internal
@view
def _calc_withdraw_fixed_out(
    A_gamma: uint256[2],
    lp_token_amount: uint256,
    i: uint256,
    amount_i: uint256,
) -> (uint256, uint256, uint256[N_COINS], uint256):
    """
    Withdraws specified number of LP tokens while amount of coin `i` is also specified
    """

    token_supply: uint256 = self.totalSupply
    assert lp_token_amount <= token_supply, "!amount"

    # Since N_COINS = 2, we don't need to check if i < N_COINS
    # because j = 1 - i will underflow for any i > 1
    j: uint256 = 1 - i

    balances: uint256[N_COINS] = self.balances

    # -------------------------- Calculate D0 and xp -------------------------

    price_scale: uint256 = self.cached_price_scale
    xp: uint256[N_COINS] = self._xp(balances, price_scale)
    D: uint256 = self._get_D(A_gamma, xp)

    # We adjust D not to take into account any donated amount. Donations
    # should never be withdrawable by the LPs.

    # ------------------------------ Amounts calc ----------------------------
    dD: uint256 = unsafe_div(lp_token_amount * D, token_supply)
    xp_new: uint256[N_COINS] = xp

    price_scales: uint256[N_COINS] = [PRECISION * PRECISIONS[0], price_scale * PRECISIONS[1]]

    # amountsp (amounts * p) is the dx and dy amounts that the user will receive
    # after the withdrawal scaled for the price scale (p).
    amountsp: uint256[N_COINS] = empty(uint256[N_COINS])
    # This withdrawal method fixes the amount of token i to be withdrawn,
    # this is why here we don't compute amountsp[i] but we give it as a
    # constraint (after appropriate scaling).
    amountsp[i] = unsafe_div(amount_i * price_scales[i] + PRECISION - 1, PRECISION)
    xp_new[i] -= amountsp[i]

    # We compute the position on the y axis after a withdrawal of dD with the constraint
    # that xp_new[i] has been reduced by amountsp[i]. This is the new position on the curve
    # after the withdrawal without applying fees.
    y: uint256 = (staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp_new, D - dD, j))[0] + 1
    amountsp[j] = xp[j] - y
    xp_new[j] = y

    # _calc_token_fee expects unscaled amounts and without decimals
    # adjustments.
    amounts: uint256[N_COINS] = empty(uint256[N_COINS])
    amounts[i] = amount_i
    if i == 0:
        amounts[1] = amountsp[1] * PRECISION // PRECISIONS[1] // price_scale
    else:
        amounts[0] = amountsp[0] // PRECISIONS[0]

    assert amounts[0] + amounts[1] > 0, "!tokens"
    # The only way to compute the fees is to simulate a withdrawal as we have done
    # above and then rewind and apply the fees.
    approx_fee: uint256 = self._calc_token_fee(amounts, xp_new)
    dD -= dD * approx_fee // FEE_PRECISION + 1

    # Same reasoning as before except now we're charging fees.
    y = (staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp_new, D - dD, j))[0] + 1
    # We descale y to obtain the amount dy in balances and not scaled balances.
    dy: uint256 = (xp[j] - y) * PRECISION // price_scales[j]
    xp_new[j] = y

    return dy, D - dD, xp_new, approx_fee

@internal
def _claim_admin_fees():
    """
    @notice Claims cached token-denominated admin fees to the factory receiver.
    """

    # --------------------- Check if fees can be claimed ---------------------

    # Disable fee claiming if:
    # 1. If time passed since last fee claim is less than
    #    MIN_ADMIN_FEE_CLAIM_INTERVAL.
    # 2. fee_receiver is not set.

    last_claim_time: uint256 = self.last_admin_fee_claim_timestamp
    fee_receiver: address = staticcall factory.fee_receiver()
    if (
        unsafe_sub(block.timestamp, last_claim_time) < MIN_ADMIN_FEE_CLAIM_INTERVAL or
        fee_receiver == empty(address)
    ):
        return

    admin_amounts: uint256[N_COINS] = self.admin_balances
    if admin_amounts[0] == 0 and admin_amounts[1] == 0:
        return

    self.last_admin_fee_claim_timestamp = block.timestamp

    for i: uint256 in range(N_COINS):
        if admin_amounts[i] > 0:
            self.admin_balances[i] = 0

            # Admin balances are already excluded from pool accounting, so
            # claiming transfers tokens without touching self.balances or D.
            assert extcall IERC20(coins[i]).transfer(
                fee_receiver,
                admin_amounts[i],
                default_return_value=True
            )

    log ClaimAdminFee(admin=fee_receiver, tokens=admin_amounts)

@internal
def _apply_admin_d_token_fee(
    local_balances: uint256[N_COINS],
    d_token_fee: uint256,
    fee_supply: uint256,
) -> uint256[N_COINS]:
    admin_d_token_fee: uint256 = unsafe_div(
        d_token_fee * self.reserved_profit_fraction * self.admin_fee,
        FEE_PRECISION * FEE_PRECISION
    )
    if admin_d_token_fee > 0:
        admin_amount: uint256 = 0
        for i: uint256 in range(N_COINS):
            admin_amount = unsafe_div(local_balances[i] * admin_d_token_fee, fee_supply)
            self.admin_balances[i] += admin_amount
            self.balances[i] -= admin_amount
            local_balances[i] -= admin_amount
    return local_balances
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.remove_liquidity_fixed_out(1000000000000000000, 0, 300000000000000000, 0)
```

</Example>

::::

### `calc_token_amount`
::::description[`Twocrypto.calc_token_amount(amounts: uint256[2], deposit: bool) -> uint256: view`]

Function to calculate the LP tokens minted for depositing, or burned for withdrawing, `amounts` of coins, including fees. The calculation is done by [`TwocryptoView.calc_token_amount`](../utility-contracts/views.md#calc_token_amount). To quote a donation, call the `TwocryptoView` contract directly with `donation = True`.

| Input     | Type         | Description |
| --------- | ------------ | ----------- |
| `amounts` | `uint256[2]` | Amounts of each coin. |
| `deposit` | `bool`       | `True` for a deposit, `False` for a withdrawal. |

Returns: amount of LP tokens minted or burned (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

```vyper
@external
@view
def calc_token_amount(amounts: uint256[N_COINS], deposit: bool) -> uint256:
    """
    @notice Calculate LP tokens minted or to be burned for depositing or
            removing `amounts` of coins
    @dev Includes fee.
    @param amounts Amounts of tokens being deposited or withdrawn
    @param deposit True if it is a deposit action, False if withdrawn.
    @return uint256 Amount of LP tokens deposited or withdrawn.
    """
    return staticcall VIEW.calc_token_amount(amounts, deposit, self)
```

</TabItem>
<TabItem value="TwocryptoView.vy" label="TwocryptoView.vy">

```vyper
@view
@external
def calc_token_amount(
    amounts: uint256[N_COINS], deposit: bool, swap: address, donation: bool = False
) -> uint256:

    d_token: uint256 = 0
    amountsp: uint256[N_COINS] = empty(uint256[N_COINS])
    xp: uint256[N_COINS] = empty(uint256[N_COINS])

    d_token, amountsp, xp = self._calc_dtoken_nofee(amounts, deposit, swap)
    if deposit and staticcall Curve(swap).D() == 0:
        # Donation adds are rejected by the pool until regular liquidity exists.
        if donation:
            return 0
        if d_token <= MINIMUM_LIQUIDITY:
            return 0
        return d_token - MINIMUM_LIQUIDITY
    fee: uint256 = staticcall Curve(swap).calc_token_fee(amounts, xp, donation, deposit)
    if deposit:
        d_token -= fee * d_token // FEE_PRECISION + 1
    else:
        d_token += fee * d_token // FEE_PRECISION + 1

    return d_token

@internal
@view
def _calc_dtoken_nofee(
    amounts: uint256[N_COINS], deposit: bool, swap: address
) -> (uint256, uint256[N_COINS], uint256[N_COINS]):

    math: Math = staticcall Curve(swap).MATH()

    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    precisions: uint256[N_COINS] = empty(uint256[N_COINS])
    price_scale: uint256 = 0
    D0: uint256 = 0
    token_supply: uint256 = 0
    A: uint256 = 0
    gamma: uint256 = 0

    xp, D0, token_supply, price_scale, A, gamma, precisions = self._prep_calc(swap)

    amountsp: uint256[N_COINS] = amounts
    if deposit:
        for k: uint256 in range(N_COINS):
            xp[k] += amounts[k]
    else:
        for k: uint256 in range(N_COINS):
            xp[k] -= amounts[k]

    xp = [
        xp[0] * precisions[0],
        xp[1] * price_scale * precisions[1] // PRECISION
    ]
    amountsp = [
        amountsp[0]* precisions[0],
        amountsp[1] * price_scale * precisions[1] // PRECISION
    ]

    D: uint256 = staticcall math.newton_D(A, gamma, xp, 0)
    d_token: uint256 = 0
    if D0 == 0:
        assert deposit
        d_token = self._xcp(D, price_scale)
    else:
        d_token = token_supply * D // D0

        if deposit:
            d_token -= token_supply
        else:
            d_token = token_supply - d_token

    return d_token, amountsp, xp
```

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> Twocrypto.calc_token_amount([1000000000000000000, 1000000000000000000], True)
```

</Example>

::::

### `calc_withdraw_one_coin`
::::description[`Twocrypto.calc_withdraw_one_coin(lp_token_amount: uint256, i: uint256) -> uint256: view`]

Function to calculate the amount of coin `i` received for burning `lp_token_amount` LP tokens with [`remove_liquidity_one_coin`](#remove_liquidity_one_coin), including fees.

| Input             | Type      | Description |
| ----------------- | --------- | ----------- |
| `lp_token_amount` | `uint256` | Amount of LP tokens to burn. |
| `i`               | `uint256` | Index of the coin to withdraw. |

Returns: amount of coin `i` received (`uint256`).

<SourceCode>

```vyper
@view
@external
def calc_withdraw_one_coin(lp_token_amount: uint256, i: uint256) -> uint256:
    """
    @notice Calculate how much of coin[i] will be received when withdrawing liquidity in a single coin.
    @dev This function uses the logic from _calc_withdraw_fixed_out by setting amount_i to 0.
        This forces the withdrawal to be entirely in the other coin.
    @param lp_token_amount LP Token amount to burn.
    @param i index of the token to be withdrawn
    @return uint256 Amount of coin[i] tokens received for burning token_amount LP tokens.
    """
    return self._calc_withdraw_fixed_out(
        self._A_gamma(),
        lp_token_amount,
        1 - i, # Here we flip i because we want to constrain the other coin to be zero.
        0, # We set the amount of coin[1 - i] to be withdrawn to 0.
    )[0]

@internal
@view
def _calc_withdraw_fixed_out(
    A_gamma: uint256[2],
    lp_token_amount: uint256,
    i: uint256,
    amount_i: uint256,
) -> (uint256, uint256, uint256[N_COINS], uint256):
    """
    Withdraws specified number of LP tokens while amount of coin `i` is also specified
    """

    token_supply: uint256 = self.totalSupply
    assert lp_token_amount <= token_supply, "!amount"

    # Since N_COINS = 2, we don't need to check if i < N_COINS
    # because j = 1 - i will underflow for any i > 1
    j: uint256 = 1 - i

    balances: uint256[N_COINS] = self.balances

    # -------------------------- Calculate D0 and xp -------------------------

    price_scale: uint256 = self.cached_price_scale
    xp: uint256[N_COINS] = self._xp(balances, price_scale)
    D: uint256 = self._get_D(A_gamma, xp)

    # We adjust D not to take into account any donated amount. Donations
    # should never be withdrawable by the LPs.

    # ------------------------------ Amounts calc ----------------------------
    dD: uint256 = unsafe_div(lp_token_amount * D, token_supply)
    xp_new: uint256[N_COINS] = xp

    price_scales: uint256[N_COINS] = [PRECISION * PRECISIONS[0], price_scale * PRECISIONS[1]]

    # amountsp (amounts * p) is the dx and dy amounts that the user will receive
    # after the withdrawal scaled for the price scale (p).
    amountsp: uint256[N_COINS] = empty(uint256[N_COINS])
    # This withdrawal method fixes the amount of token i to be withdrawn,
    # this is why here we don't compute amountsp[i] but we give it as a
    # constraint (after appropriate scaling).
    amountsp[i] = unsafe_div(amount_i * price_scales[i] + PRECISION - 1, PRECISION)
    xp_new[i] -= amountsp[i]

    # We compute the position on the y axis after a withdrawal of dD with the constraint
    # that xp_new[i] has been reduced by amountsp[i]. This is the new position on the curve
    # after the withdrawal without applying fees.
    y: uint256 = (staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp_new, D - dD, j))[0] + 1
    amountsp[j] = xp[j] - y
    xp_new[j] = y

    # _calc_token_fee expects unscaled amounts and without decimals
    # adjustments.
    amounts: uint256[N_COINS] = empty(uint256[N_COINS])
    amounts[i] = amount_i
    if i == 0:
        amounts[1] = amountsp[1] * PRECISION // PRECISIONS[1] // price_scale
    else:
        amounts[0] = amountsp[0] // PRECISIONS[0]

    assert amounts[0] + amounts[1] > 0, "!tokens"
    # The only way to compute the fees is to simulate a withdrawal as we have done
    # above and then rewind and apply the fees.
    approx_fee: uint256 = self._calc_token_fee(amounts, xp_new)
    dD -= dD * approx_fee // FEE_PRECISION + 1

    # Same reasoning as before except now we're charging fees.
    y = (staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp_new, D - dD, j))[0] + 1
    # We descale y to obtain the amount dy in balances and not scaled balances.
    dy: uint256 = (xp[j] - y) * PRECISION // price_scales[j]
    xp_new[j] = y

    return dy, D - dD, xp_new, approx_fee
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.calc_withdraw_one_coin(1000000000000000000, 0)
```

</Example>

::::

### `calc_withdraw_fixed_out`
::::description[`Twocrypto.calc_withdraw_fixed_out(lp_token_amount: uint256, i: uint256, amount_i: uint256) -> uint256: view`]

Function to calculate the amount of coin `1 - i` received for burning `lp_token_amount` LP tokens with [`remove_liquidity_fixed_out`](#remove_liquidity_fixed_out) while withdrawing exactly `amount_i` of coin `i`, including fees.

| Input             | Type      | Description |
| ----------------- | --------- | ----------- |
| `lp_token_amount` | `uint256` | Amount of LP tokens to burn. |
| `i`               | `uint256` | Index of the coin withdrawn in a fixed amount. |
| `amount_i`        | `uint256` | Exact amount of coin `i` to withdraw. |

Returns: amount of coin `1 - i` received (`uint256`).

<SourceCode>

```vyper
@view
@external
def calc_withdraw_fixed_out(lp_token_amount: uint256, i: uint256, amount_i: uint256) -> uint256:
    """
    @notice Calculate the amounts of coin[1-i] that will be received for burning the lp
    tokens while specifying the amount of coin[i] to be withdrawn.
    @param lp_token_amount LP Token amount to burn.
    @param i index of the token for which the withdrawal amount is specified.
    @param amount_i exact amount of token i which will be withdrawn.
    @return uint256 Amount of token 1-i received for burning token_amount LP tokens.
    """
    return self._calc_withdraw_fixed_out(
        self._A_gamma(),
        lp_token_amount,
        i,
        amount_i,
    )[0]

@internal
@view
def _calc_withdraw_fixed_out(
    A_gamma: uint256[2],
    lp_token_amount: uint256,
    i: uint256,
    amount_i: uint256,
) -> (uint256, uint256, uint256[N_COINS], uint256):
    """
    Withdraws specified number of LP tokens while amount of coin `i` is also specified
    """

    token_supply: uint256 = self.totalSupply
    assert lp_token_amount <= token_supply, "!amount"

    # Since N_COINS = 2, we don't need to check if i < N_COINS
    # because j = 1 - i will underflow for any i > 1
    j: uint256 = 1 - i

    balances: uint256[N_COINS] = self.balances

    # -------------------------- Calculate D0 and xp -------------------------

    price_scale: uint256 = self.cached_price_scale
    xp: uint256[N_COINS] = self._xp(balances, price_scale)
    D: uint256 = self._get_D(A_gamma, xp)

    # We adjust D not to take into account any donated amount. Donations
    # should never be withdrawable by the LPs.

    # ------------------------------ Amounts calc ----------------------------
    dD: uint256 = unsafe_div(lp_token_amount * D, token_supply)
    xp_new: uint256[N_COINS] = xp

    price_scales: uint256[N_COINS] = [PRECISION * PRECISIONS[0], price_scale * PRECISIONS[1]]

    # amountsp (amounts * p) is the dx and dy amounts that the user will receive
    # after the withdrawal scaled for the price scale (p).
    amountsp: uint256[N_COINS] = empty(uint256[N_COINS])
    # This withdrawal method fixes the amount of token i to be withdrawn,
    # this is why here we don't compute amountsp[i] but we give it as a
    # constraint (after appropriate scaling).
    amountsp[i] = unsafe_div(amount_i * price_scales[i] + PRECISION - 1, PRECISION)
    xp_new[i] -= amountsp[i]

    # We compute the position on the y axis after a withdrawal of dD with the constraint
    # that xp_new[i] has been reduced by amountsp[i]. This is the new position on the curve
    # after the withdrawal without applying fees.
    y: uint256 = (staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp_new, D - dD, j))[0] + 1
    amountsp[j] = xp[j] - y
    xp_new[j] = y

    # _calc_token_fee expects unscaled amounts and without decimals
    # adjustments.
    amounts: uint256[N_COINS] = empty(uint256[N_COINS])
    amounts[i] = amount_i
    if i == 0:
        amounts[1] = amountsp[1] * PRECISION // PRECISIONS[1] // price_scale
    else:
        amounts[0] = amountsp[0] // PRECISIONS[0]

    assert amounts[0] + amounts[1] > 0, "!tokens"
    # The only way to compute the fees is to simulate a withdrawal as we have done
    # above and then rewind and apply the fees.
    approx_fee: uint256 = self._calc_token_fee(amounts, xp_new)
    dD -= dD * approx_fee // FEE_PRECISION + 1

    # Same reasoning as before except now we're charging fees.
    y = (staticcall MATH.get_y(A_gamma[0], A_gamma[1], xp_new, D - dD, j))[0] + 1
    # We descale y to obtain the amount dy in balances and not scaled balances.
    dy: uint256 = (xp[j] - y) * PRECISION // price_scales[j]
    xp_new[j] = y

    return dy, D - dD, xp_new, approx_fee
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.calc_withdraw_fixed_out(1000000000000000000, 0, 300000000000000000)
```

</Example>

::::

### `calc_token_fee`
::::description[`Twocrypto.calc_token_fee(amounts: uint256[2], xp: uint256[2], donation: bool = False, deposit: bool = False) -> uint256: view`]

Function to calculate the fee rate charged on a liquidity operation of `amounts`, with `10**10` precision. The fee is half the dynamic fee at `xp`, scaled by how imbalanced `amounts` are relative to the pool's current balances, plus the noise fee. Deposits during active donation protection pay an additional penalty. Donations pay only the noise fee. This method is used by the `TwocryptoView` contract; when quoting a deposit, it treats `amounts` as not yet added to the pool.

| Input      | Type         | Description |
| ---------- | ------------ | ----------- |
| `amounts`  | `uint256[2]` | Amounts of each coin (unscaled). |
| `xp`       | `uint256[2]` | Internal balances of the pool after the operation. |
| `donation` | `bool`       | Whether the operation is a donation. Defaults to `False`. |
| `deposit`  | `bool`       | Whether the operation is a deposit. Defaults to `False`. |

Returns: fee rate (`uint256`).

<SourceCode>

```vyper
NOISE_FEE: constant(uint256) = FEE_PRECISION * 1 // 10 // 10_000  # <---------------------------- 0.1 BPS.

@external
@view
def calc_token_fee(
    amounts: uint256[N_COINS], xp: uint256[N_COINS], donation: bool = False, deposit: bool = False
) -> uint256:
    """
    @notice Returns the fee charged on the given amounts for add_liquidity.
    @param amounts The amounts of coins being added to the pool (unscaled).
    @param xp The current balances of the pool multiplied by coin precisions.
    @param donation Whether the liquidity is a donation, if True only NOISE_FEE is charged.
    @param deposit Whether the liquidity is a deposit.
    @return uint256 Fee charged.
    """
    # last True is for from_view
    return self._calc_token_fee(amounts, xp, donation, deposit, True)

@internal
@view
def _calc_token_fee(amounts: uint256[N_COINS],
                    xp: uint256[N_COINS],
                    donation: bool = False,
                    deposit: bool = False,
                    from_view: bool = False) -> uint256:

    if donation:
        # Donation fees are 0, but NOISE_FEE is required for numerical stability
        return NOISE_FEE

    surplus_amounts: uint256[N_COINS] = amounts
    if from_view and deposit:
        # When quoting deposits from the view path, liquidity has not yet been
        # added to balances in storage.
        surplus_amounts = [0, 0]

    # the ratio of the balances before the liquidity operation
    # balances[0] / balances[1] (adjusted for fixed precisions)
    balances_ratio: uint256 = (self.balances[0] - surplus_amounts[0]) * PRECISIONS[0] * PRECISION // ((self.balances[1] - surplus_amounts[1]) * PRECISIONS[1])
    # We calculate the fee based on the impact on the spot balances.
    # For this reason here (AND ONLY HERE) we use the balances ratio and not
    # the price_scale in self._xp().
    amounts = self._xp(amounts, balances_ratio)

    # fee = sum(amounts_i - avg(amounts)) * fee' / sum(amounts)
    # fee' = _fee(xp) * N_COINS / (4 * (N_COINS - 1)) = _fee(xp)/2 (for N_COINS=2)
    fee: uint256 = unsafe_div(
        unsafe_mul(self._fee(xp), N_COINS),
        unsafe_mul(4, unsafe_sub(N_COINS, 1))
    )

    S: uint256 = 0
    for _x: uint256 in amounts:
        S += _x

    avg: uint256 = unsafe_div(S, N_COINS)
    Sdiff: uint256 = 0

    for _x: uint256 in amounts:
        if _x > avg:
            Sdiff += unsafe_sub(_x, avg)
        else:
            Sdiff += unsafe_sub(avg, _x)

    lp_spam_penalty_fee: uint256 = 0
    if deposit:
        # Penalty fee for spamming add_liquidity into the pool
        current_expiry: uint256 = self.donation_protection_expiry_ts
        if current_expiry > block.timestamp:
            # The penalty is proportional to the remaining protection time and the current pool fee.
            protection_factor: uint256 = min(
                unsafe_div(unsafe_sub(current_expiry, block.timestamp) * PRECISION, self.donation_protection_period),
                PRECISION
                )
            # Penalty is also proportional to donation shares amount relative to max donations ratio.
            lp_spam_penalty_fee = min(
                fee, # it can't be larger than fee
                unsafe_div(
                    protection_factor * fee * self.donation_shares // self.totalSupply,
                    self.donation_shares_max_ratio # unsafe div because ratio > 0
                    )
            )
    return fee * Sdiff // S + NOISE_FEE + lp_spam_penalty_fee

@internal
@view
def _fee(xp: uint256[N_COINS]) -> uint256:

    if self.POLICY != empty(Policy):
        fee: uint256 = staticcall self.POLICY.get_fee(xp)
        if fee != 0:
            # if policy returns 0 we fallback to pool's internal logic
            return min(MAX_FEE, max(MIN_FEE, fee))

    # unpack mid_fee, out_fee, fee_gamma
    fee_params: uint256[3] = self._unpack_3(self.packed_fee_params)

    # warm up variable with sum of balances
    B: uint256 = xp[0] + xp[1]

    # balance indicator that goes from 10**18 (perfect pool balance) to 0 (very imbalanced, 100:1 and worse)
    # N^N * (xp[0] * xp[1]) / (xp[0] + xp[1])**2
    B = PRECISION * N_COINS**N_COINS * xp[0] // B * xp[1] // B

    # regulate slope using fee_gamma
    # fee_gamma * balance_term / (fee_gamma * balance_term + 1 - balance_term)
    B = fee_params[2] * B // (unsafe_div(fee_params[2] * B, 10**18)  + 10**18 - B)

    # mid_fee * B + out_fee * (1 - B)
    fee: uint256 = unsafe_div(fee_params[0] * B + fee_params[1] * (10**18 - B), 10**18)
    return min(MAX_FEE, max(MIN_FEE, fee))
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.calc_token_fee([1000000000000000000, 0], [2000000000000000000000, 1999000000000000000000])
```

</Example>

::::

---

## Donations

The donation mechanism is described in [Donation Mechanism](#donation-mechanism). Donations are made with [`add_liquidity`](#add_liquidity).

### `donation_shares`
::::description[`Twocrypto.donation_shares() -> uint256: view`]

Getter for the total donation shares: LP tokens added to `totalSupply` by donations and not yet burned. This includes both locked and unlocked shares.

Returns: donation shares (`uint256`).

<SourceCode>

```vyper
donation_shares: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.donation_shares()
```

</Example>

::::

### `user_supply`
::::description[`Twocrypto.user_supply() -> uint256: view`]

Getter for the LP token supply held by users: `totalSupply` minus `donation_shares`. It includes the `MINIMUM_LIQUIDITY` tokens held by the pool itself.

Returns: LP tokens not held as donation shares (`uint256`).

<SourceCode>

```vyper
@external
@view
def user_supply() -> uint256:
    """
    @notice Returns the amount of LP tokens that are not locked in donations.
    @return uint256 Amount of LP tokens that are not locked in donations.
    """
    return self.totalSupply - self.donation_shares
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.user_supply()
```

</Example>

::::

### `donation_shares_max_ratio`
::::description[`Twocrypto.donation_shares_max_ratio() -> uint256: view`]

Getter for the maximum share of the total supply that donation shares can make up, with `10**18` precision. Donations that would exceed it revert with `"donation above cap!"`. Set at deployment to `10%` and changeable via [`set_donation_parameters`](#set_donation_parameters).

Returns: maximum donation share ratio (`uint256`).

<SourceCode>

```vyper
donation_shares_max_ratio: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.donation_shares_max_ratio()
```

</Example>

::::

### `donation_duration`
::::description[`Twocrypto.donation_duration() -> uint256: view`]

Getter for the time in seconds over which donation shares unlock linearly. Set at deployment to 7 days and changeable via [`set_donation_parameters`](#set_donation_parameters).

Returns: donation release duration in seconds (`uint256`).

<SourceCode>

```vyper
donation_duration: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.donation_duration()
```

</Example>

::::

### `last_donation_release_ts`
::::description[`Twocrypto.last_donation_release_ts() -> uint256: view`]

Getter for the reference timestamp from which donation shares unlock. The unlocked amount is `donation_shares * (block.timestamp - last_donation_release_ts) / donation_duration`, capped at `donation_shares`. The timestamp is moved when donations are added or burned, so that the unlocked amount is preserved.

Returns: timestamp (`uint256`).

<SourceCode>

```vyper
last_donation_release_ts: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.last_donation_release_ts()
```

</Example>

::::

### `donation_protection_expiry_ts`
::::description[`Twocrypto.donation_protection_expiry_ts() -> uint256: view`]

Getter for the timestamp at which donation protection ends. Until then, the share of unlocked donation shares that can be burned is reduced by the protection factor `min((expiry - now) / donation_protection_period, 1)`, and deposits pay the extra protection fee. Regular deposits extend it.

Returns: timestamp (`uint256`).

<SourceCode>

```vyper
donation_protection_expiry_ts: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.donation_protection_expiry_ts()
```

</Example>

::::

### `donation_protection_period`
::::description[`Twocrypto.donation_protection_period() -> uint256: view`]

Getter for the donation protection period in seconds: the maximum time protection can extend into the future, and the time over which the protection factor decays from `1` to `0`. Set at deployment to 600 seconds and changeable via [`set_donation_parameters`](#set_donation_parameters).

Returns: protection period in seconds (`uint256`).

<SourceCode>

```vyper
donation_protection_period: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.donation_protection_period()
```

</Example>

::::

### `donation_protection_lp_threshold`
::::description[`Twocrypto.donation_protection_lp_threshold() -> uint256: view`]

Getter for the relative deposit size, with `10**18` precision, that extends donation protection by a full `donation_protection_period`. A deposit that adds `x` of the LP supply extends it by `donation_protection_period * x / donation_protection_lp_threshold`. Set at deployment to `20%` and changeable via [`set_donation_parameters`](#set_donation_parameters).

Returns: LP threshold (`uint256`).

<SourceCode>

```vyper
donation_protection_lp_threshold: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.donation_protection_lp_threshold()
```

</Example>

::::

### `set_donation_parameters`
::::description[`Twocrypto.set_donation_parameters(duration: uint256, protection_period: uint256, protection_lp_threshold: uint256, max_shares_ratio: uint256)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the factory that deployed the pool, returned by [`admin`](#admin).
:::

Function to set the donation release duration and the donation protection parameters. All values must be non-zero. `duration` must be less than 365 days, `protection_period` less than 30 days, and `protection_lp_threshold` and `max_shares_ratio` at most `10**18`.

| Input                     | Type      | Description |
| ------------------------- | --------- | ----------- |
| `duration`                | `uint256` | New `donation_duration` in seconds. |
| `protection_period`       | `uint256` | New `donation_protection_period` in seconds. |
| `protection_lp_threshold` | `uint256` | New `donation_protection_lp_threshold` (`10**18` precision). |
| `max_shares_ratio`        | `uint256` | New `donation_shares_max_ratio` (`10**18` precision). |

Emits: `SetDonationParameters` event.

<SourceCode>

```vyper
event SetDonationParameters:
    duration: uint256
    donation_protection_period: uint256
    donation_protection_lp_threshold: uint256
    donation_shares_max_ratio: uint256

@external
@nonreentrant
def set_donation_parameters(
    duration: uint256,
    protection_period: uint256,
    protection_lp_threshold: uint256,
    max_shares_ratio: uint256,
):
    """
    @notice Set donation duration and protection parameters.
    @param duration The new donation duration.
    @param protection_period The new donation protection period in seconds.
    @param protection_lp_threshold The new donation protection threshold with 10**18 precision.
    @param max_shares_ratio The new maximum donation shares ratio with 10**18 precision.
    """
    self._check_admin()
    assert duration > 0  # dev: "donation duration cannot be zero"
    assert duration < 365 * 86_400  # dev: "donation duration above maximum"
    # > 0 asserts are critical as unsafe_div is used throughout the code. Change cautiously!
    assert protection_period > 0  # dev: "donation protection period cannot be zero"
    assert protection_period < 30 * 86_400  # dev: "donation protection period above maximum"
    assert protection_lp_threshold > 0  # dev: "donation protection threshold cannot be zero"
    assert protection_lp_threshold <= PRECISION  # dev: "donation protection threshold above 1e18"
    assert max_shares_ratio > 0  # dev: "donation shares max ratio cannot be zero"
    assert max_shares_ratio <= PRECISION  # dev: "donation shares max ratio above 1e18"

    self.donation_duration = duration
    self.donation_protection_period = protection_period
    self.donation_protection_lp_threshold = protection_lp_threshold
    self.donation_protection_extension_remainder = 0
    self.donation_shares_max_ratio = max_shares_ratio

    log SetDonationParameters(
        duration=duration,
        donation_protection_period=protection_period,
        donation_protection_lp_threshold=protection_lp_threshold,
        donation_shares_max_ratio=max_shares_ratio
    )

@internal
@view
def _check_admin():
    assert msg.sender == staticcall factory.admin(), "only owner"
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.set_donation_parameters(604800, 600, 200000000000000000, 100000000000000000)
```

</Example>

::::

---

## Fees

### `fee`
::::description[`Twocrypto.fee() -> uint256: view`]

Getter for the current swap fee at the pool's balances, with `10**10` precision. Liquidity operations and swaps compute the fee on the balances after the operation, so the fee actually charged can differ.

Returns: current fee (`uint256`).

<SourceCode>

```vyper
@external
@view
def fee() -> uint256:
    """
    @notice Returns the fee charged by the pool at current state.
    @dev Not to be confused with the fee charged at liquidity action, since
         there the fee is calculated on `xp` AFTER liquidity is added or
         removed.
    @return uint256 fee bps.
    """
    return self._fee(self._xp(self.balances, self.cached_price_scale))

@internal
@view
def _fee(xp: uint256[N_COINS]) -> uint256:

    if self.POLICY != empty(Policy):
        fee: uint256 = staticcall self.POLICY.get_fee(xp)
        if fee != 0:
            # if policy returns 0 we fallback to pool's internal logic
            return min(MAX_FEE, max(MIN_FEE, fee))

    # unpack mid_fee, out_fee, fee_gamma
    fee_params: uint256[3] = self._unpack_3(self.packed_fee_params)

    # warm up variable with sum of balances
    B: uint256 = xp[0] + xp[1]

    # balance indicator that goes from 10**18 (perfect pool balance) to 0 (very imbalanced, 100:1 and worse)
    # N^N * (xp[0] * xp[1]) / (xp[0] + xp[1])**2
    B = PRECISION * N_COINS**N_COINS * xp[0] // B * xp[1] // B

    # regulate slope using fee_gamma
    # fee_gamma * balance_term / (fee_gamma * balance_term + 1 - balance_term)
    B = fee_params[2] * B // (unsafe_div(fee_params[2] * B, 10**18)  + 10**18 - B)

    # mid_fee * B + out_fee * (1 - B)
    fee: uint256 = unsafe_div(fee_params[0] * B + fee_params[1] * (10**18 - B), 10**18)
    return min(MAX_FEE, max(MIN_FEE, fee))
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.fee()
```

</Example>

::::

### `fee_calc`
::::description[`Twocrypto.fee_calc(xp: uint256[2]) -> uint256: view`]

Function to calculate the fee for the given internal balances, with `10**10` precision. Used by the `TwocryptoView` contract.

| Input | Type         | Description |
| ----- | ------------ | ----------- |
| `xp`  | `uint256[2]` | Internal balances. |

Returns: fee (`uint256`).

<SourceCode>

```vyper
@external
@view
def fee_calc(xp: uint256[N_COINS]) -> uint256:  # <----- For by view contract.
    """
    @notice Returns the fee charged by the pool at current state.
    @param xp The current balances of the pool multiplied by coin precisions.
    @return uint256 Fee value.
    """
    return self._fee(xp)

@internal
@view
def _fee(xp: uint256[N_COINS]) -> uint256:

    if self.POLICY != empty(Policy):
        fee: uint256 = staticcall self.POLICY.get_fee(xp)
        if fee != 0:
            # if policy returns 0 we fallback to pool's internal logic
            return min(MAX_FEE, max(MIN_FEE, fee))

    # unpack mid_fee, out_fee, fee_gamma
    fee_params: uint256[3] = self._unpack_3(self.packed_fee_params)

    # warm up variable with sum of balances
    B: uint256 = xp[0] + xp[1]

    # balance indicator that goes from 10**18 (perfect pool balance) to 0 (very imbalanced, 100:1 and worse)
    # N^N * (xp[0] * xp[1]) / (xp[0] + xp[1])**2
    B = PRECISION * N_COINS**N_COINS * xp[0] // B * xp[1] // B

    # regulate slope using fee_gamma
    # fee_gamma * balance_term / (fee_gamma * balance_term + 1 - balance_term)
    B = fee_params[2] * B // (unsafe_div(fee_params[2] * B, 10**18)  + 10**18 - B)

    # mid_fee * B + out_fee * (1 - B)
    fee: uint256 = unsafe_div(fee_params[0] * B + fee_params[1] * (10**18 - B), 10**18)
    return min(MAX_FEE, max(MIN_FEE, fee))
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.fee_calc([1000000000000000000000, 1000000000000000000000])
```

</Example>

::::

### `mid_fee`
::::description[`Twocrypto.mid_fee() -> uint256: view`]

Getter for the fee charged when the pool is perfectly balanced, with `10**10` precision.

Returns: mid fee (`uint256`).

<SourceCode>

```vyper
@view
@external
def mid_fee() -> uint256:
    """
    @notice Returns the current mid fee
    @return uint256 mid_fee value.
    """
    return self._unpack_3(self.packed_fee_params)[0]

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
>>> Twocrypto.mid_fee()
```

</Example>

::::

### `out_fee`
::::description[`Twocrypto.out_fee() -> uint256: view`]

Getter for the fee approached as the pool becomes imbalanced, with `10**10` precision.

Returns: out fee (`uint256`).

<SourceCode>

```vyper
@view
@external
def out_fee() -> uint256:
    """
    @notice Returns the current out fee
    @return uint256 out_fee value.
    """
    return self._unpack_3(self.packed_fee_params)[1]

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
>>> Twocrypto.out_fee()
```

</Example>

::::

### `fee_gamma`
::::description[`Twocrypto.fee_gamma() -> uint256: view`]

Getter for the parameter that controls how quickly the fee moves from `mid_fee` to `out_fee` as the pool becomes imbalanced, with `10**18` precision.

Returns: fee gamma (`uint256`).

<SourceCode>

```vyper
@view
@external
def fee_gamma() -> uint256:
    """
    @notice Returns the current fee gamma
    @return uint256 fee_gamma value.
    """
    return self._unpack_3(self.packed_fee_params)[2]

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
>>> Twocrypto.fee_gamma()
```

</Example>

::::

### `packed_fee_params`
::::description[`Twocrypto.packed_fee_params() -> uint256: view`]

Getter for the packed fee parameters: `mid_fee << 128 | out_fee << 64 | fee_gamma`.

Returns: packed fee parameters (`uint256`).

<SourceCode>

```vyper
packed_fee_params: public(uint256)  # <---- Packs mid_fee, out_fee, fee_gamma.

@internal
@pure
def _pack_3(x: uint256[3]) -> uint256:
    """
    @notice Packs 3 integers with values <= 10**18 into a uint256
    @param x The uint256[3] to pack
    @return uint256 Integer with packed values
    """
    return (x[0] << 128) | (x[1] << 64) | x[2]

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
>>> Twocrypto.packed_fee_params()
```

</Example>

::::

### `reserved_profit_fraction`
::::description[`Twocrypto.reserved_profit_fraction() -> uint256: view`]

Getter for the share of profits reserved from rebalancing, with `10**10` precision. The reserved part is split between the admin and LPs by `admin_fee`; the rest can be spent on rebalancing. Set at deployment to `50%`.

Returns: reserved profit fraction (`uint256`).

<SourceCode>

```vyper
reserved_profit_fraction: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.reserved_profit_fraction()
```

</Example>

::::

### `admin_fee`
::::description[`Twocrypto.admin_fee() -> uint256: view`]

Getter for the admin's share of the reserved profits, with `10**10` precision. The admin receives `reserved_profit_fraction * admin_fee` of each fee. Set at deployment to `50%`; the maximum is `90%`.

Returns: admin fee (`uint256`).

<SourceCode>

```vyper
admin_fee: public(uint256)
MAX_ADMIN_FEE: constant(uint256) = FEE_PRECISION * 9 // 10 # 90%
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.admin_fee()
```

</Example>

::::

### `admin_balances`
::::description[`Twocrypto.admin_balances(arg0: uint256) -> uint256: view`]

Getter for the admin fees accrued in coin `arg0` and not yet sent to the fee receiver. These amounts are held by the pool but excluded from `balances`.

| Input  | Type      | Description |
| ------ | --------- | ----------- |
| `arg0` | `uint256` | Coin index. |

Returns: accrued admin fees (`uint256`).

<SourceCode>

```vyper
admin_balances: public(uint256[N_COINS])
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.admin_balances(0)
```

</Example>

::::

### `fee_receiver`
::::description[`Twocrypto.fee_receiver() -> address: view`]

Getter for the receiver of admin fees, read from the factory.

Returns: fee receiver (`address`).

<SourceCode>

```vyper
@external
@view
def fee_receiver() -> address:
    """
    @notice Returns the address of the admin fee receiver.
    @return address Fee receiver.
    """
    return staticcall factory.fee_receiver()
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.fee_receiver()
```

</Example>

::::

### `set_fee_parameters`
::::description[`Twocrypto.set_fee_parameters(reserved_profit_fraction: uint256, admin_fee: uint256)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the factory that deployed the pool, returned by [`admin`](#admin).
:::

Function to set the reserved profit fraction and the admin fee. `reserved_profit_fraction` must be at most `10**10` (100%) and `admin_fee` at most `9 * 10**9` (90%).

| Input                      | Type      | Description |
| -------------------------- | --------- | ----------- |
| `reserved_profit_fraction` | `uint256` | New reserved profit fraction (`10**10` precision). |
| `admin_fee`                | `uint256` | New admin fee (`10**10` precision). |

Emits: `SetFeeParameters` event.

<SourceCode>

```vyper
event SetFeeParameters:
    reserved_profit_fraction: uint256
    admin_fee: uint256

@external
@nonreentrant
def set_fee_parameters(reserved_profit_fraction: uint256, admin_fee: uint256):
    """
    @notice Set reserved-vs-rebalance split and DAO-vs-LP split parameters.
    @param reserved_profit_fraction Gross profit share reserved from rebalancing, with 10**10 precision.
    @param admin_fee The DAO share of the reserved profit bucket, with 10**10 precision.
    """
    self._check_admin()
    self._set_fee_parameters(reserved_profit_fraction, admin_fee)

@internal
def _set_fee_parameters(reserved_profit_fraction: uint256, admin_fee: uint256):
    assert reserved_profit_fraction <= FEE_PRECISION  # dev: "reserved profit fraction above 1e10"
    assert admin_fee <= MAX_ADMIN_FEE  # dev: "admin fee above max"

    self.admin_fee = admin_fee
    self.reserved_profit_fraction = reserved_profit_fraction
    log SetFeeParameters(reserved_profit_fraction=reserved_profit_fraction, admin_fee=admin_fee)

@internal
@view
def _check_admin():
    assert msg.sender == staticcall factory.admin(), "only owner"
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.set_fee_parameters(5000000000, 5000000000)
```

</Example>

::::

---

## Price Scaling and Profits

### `tweak_price`

`tweak_price` is an internal function called after every swap, deposit and single-sided or fixed-output withdrawal. It:

1. updates the price oracle once per block with the last spot price, capped to between half and twice `price_scale`, using the weight `alpha = e^(-dt / ma_time)`.
2. stores the new spot price in `last_prices`.
3. computes the new virtual price and reverts with `"virtual price decreased"` if it is below the value before the operation (and, outside A/gamma ramps, below the cached `virtual_price`).
4. updates `xcp_profit` and `lp_xcp_profit`.
5. if the virtual price, computed without the unlocked donation shares in the supply, is above `lp_xcp_profit`, and this is the first operation in the block, tries to move `price_scale` toward the target price (the oracle, or the [policy](#policy-contract) target). The step is `|target / price_scale - 1| / 5`, capped at `adjustment_step_max`, and no move happens if it is not above `adjustment_step_min`. If the move lowers the virtual price, unlocked donation shares are burned to compensate. The move is applied only if the virtual price stays above `10**18` and `lp_xcp_profit`.
6. checks that the committed balances stay within the range the math contract can trade from (`"!balance"`) and pushes the state to the policy contract.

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

@internal
@pure
def _assert_balance(xp: uint256[N_COINS], D: uint256, gamma: uint256):
    # Post-operation guard: the state we commit must be one that
    # TwocryptoMath.get_y can still trade from. Three conditions:
    #   1. D is inside get_y's range [1e17, 1e33].
    #   2. The two scaled balances are within 1_000:1 of each other (tighter
    #      than math's 10_000:1 Newton guard, which stays the hard limit).
    #   3. Each balance is within `upper` times its balanced amount D/2, in
    #      either direction. This is get_y's own input check (K0_i against
    #      lim_mul): 100x up to gamma 2e16, shrinking to about 10x at
    #      MAX_GAMMA.
    # A single assert keeps the blueprint under the contract size limit.

    # Bounds for condition 3, scaled by 1e18 (1e18 = balanced).
    upper: uint256 = 100 * 10**18  # 100x
    if gamma > 2 * 10**16:
        upper = unsafe_div(2 * 10**36, gamma)  # 100x * 2e16 / gamma; gamma > 0 here
    lower: uint256 = unsafe_div(10**36, upper)  # 1 / upper; upper > 1e19

    # Each balance as a multiple of its balanced amount D/2 (1e18 = balanced).
    # D == 0 gives 0, and a zero balance gives 0: both fail `lower`.
    rel_0: uint256 = unsafe_div(2 * 10**18 * xp[0], D)
    rel_1: uint256 = unsafe_div(2 * 10**18 * xp[1], D)

    assert (
        D >= 10**17 and D <= 10**33 and  # 1
        unsafe_div(max(xp[0], xp[1]), min(xp[0], xp[1])) < 1_000 and  # 2
        rel_0 >= lower and rel_0 <= upper and  # 3
        rel_1 >= lower and rel_1 <= upper
    ), "!balance"
```

</SourceCode>

### `price_scale`
::::description[`Twocrypto.price_scale() -> uint256: view`]

Getter for the price scale: the price of the second coin in terms of the first coin around which liquidity is concentrated. Reverts if called while the pool is in a reentrant call.

Returns: price scale (`uint256`).

<SourceCode>

```vyper
@external
@view
@nonreentrant
def price_scale() -> uint256:
    """
    @notice Returns the price scale of the coin at index `k` w.r.t the coin
            at index 0.
    @dev Price scale determines the price band around which liquidity is
         concentrated.
    @return uint256 Price scale of coin.
    """
    return self.cached_price_scale
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.price_scale()
```

</Example>

::::

### `adjustment_step`
::::description[`Twocrypto.adjustment_step() -> uint256[2]: view`]

Getter for the minimum and maximum relative step by which `price_scale` can move in one rebalance, with `10**18` precision. A rebalance moves `price_scale` by `1/5` of its relative distance to the target, capped at the maximum; if that is not above the minimum, no rebalance happens.

Returns: `[adjustment_step_min, adjustment_step_max]` (`uint256[2]`).

<SourceCode>

```vyper
@view
@external
def adjustment_step() -> uint256[2]:
    """
    @notice Returns the current adjustment steps
    @return uint256 adjustment_steps values: [min, max].
    """
    rebalancing_params: uint256[3] = self._unpack_3(self.packed_rebalancing_params)
    return [rebalancing_params[0], rebalancing_params[1]]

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
>>> Twocrypto.adjustment_step()
```

</Example>

::::

### `packed_rebalancing_params`
::::description[`Twocrypto.packed_rebalancing_params() -> uint256: view`]

Getter for the packed rebalancing parameters: `adjustment_step_min << 128 | adjustment_step_max << 64 | ma_time`. The packed `ma_time` is the raw value (seconds divided by `ln(2)`).

Returns: packed rebalancing parameters (`uint256`).

<SourceCode>

```vyper
packed_rebalancing_params: public(uint256)  # <---------- Contains rebalancing
#               parameters adjustment_step_min, adjustment_step_max, and ma_time.

@internal
@pure
def _pack_3(x: uint256[3]) -> uint256:
    """
    @notice Packs 3 integers with values <= 10**18 into a uint256
    @param x The uint256[3] to pack
    @return uint256 Integer with packed values
    """
    return (x[0] << 128) | (x[1] << 64) | x[2]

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
>>> Twocrypto.packed_rebalancing_params()
```

</Example>

::::

### `xcp_profit`
::::description[`Twocrypto.xcp_profit() -> uint256: view`]

Getter for the cumulative growth of the virtual price, starting at `10**18`. It follows the virtual price up and down, and can decrease during A/gamma ramps.

Returns: xcp profit (`uint256`).

<SourceCode>

```vyper
xcp_profit: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.xcp_profit()
```

</Example>

::::

### `lp_xcp_profit`
::::description[`Twocrypto.lp_xcp_profit() -> uint256: view`]

Getter for the part of the virtual price growth reserved for LPs, starting at `10**18`. Rebalances are only applied if the virtual price after the rebalance is at least `lp_xcp_profit`. It decreases with the virtual price when the pool loses value, but never below `10**18`.

Returns: LP xcp profit threshold (`uint256`).

<SourceCode>

```vyper
lp_xcp_profit: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.lp_xcp_profit()
```

</Example>

::::

### `virtual_price`
::::description[`Twocrypto.virtual_price() -> uint256: view`]

Getter for the cached virtual price of the LP token, updated by every state-changing operation except [`remove_liquidity`](#remove_liquidity). Not to be confused with [`get_virtual_price`](#get_virtual_price), which calculates it from the current state.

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

---

## Oracles

### `price_oracle`
::::description[`Twocrypto.price_oracle() -> uint256: view`]

Getter for the price oracle: an exponential moving average of the spot price of the second coin in terms of the first coin. The pool stores it at most once per block; this method extrapolates it to the current block via [`TwocryptoView.price_oracle`](../utility-contracts/views.md#price_oracle). The spot prices fed into the average are capped to between half and twice `price_scale`. Reverts if called while the pool is in a reentrant call.

Returns: price oracle (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

```vyper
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

### `last_prices`
::::description[`Twocrypto.last_prices() -> uint256: view`]

Getter for the last spot price of the second coin in terms of the first coin, stored after each operation that calls `tweak_price`. This value can be manipulated within a block and should not be used as an oracle.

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

Getter for the averaging time of the price oracle in seconds. The pool stores and uses the raw value `ma_time / ln(2)`; this getter converts it back by multiplying with `0.694`, so off-by-one differences are possible. [`apply_new_parameters`](#apply_new_parameters) takes the raw value.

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

### `lp_price`
::::description[`Twocrypto.lp_price() -> uint256: view`]

Function to calculate the price of the LP token in terms of the first coin, as `2 * virtual_price * sqrt(price_oracle)`, using the current virtual price and the price oracle extrapolated to the current block. The calculation is done by [`TwocryptoView.lp_price`](../utility-contracts/views.md#lp_price). Reverts if called while the pool is in a reentrant call.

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

---

## Bonding Curve Parameters

`A` and `gamma` shape the bonding curve. They can be changed gradually by the admin with [`ramp_A_gamma`](#ramp_a_gamma). While a ramp is active, their current values are interpolated linearly between the initial and future values, and `D` is recalculated with the current values before each operation.

### `A`
::::description[`Twocrypto.A() -> uint256: view`]

Getter for the current amplification parameter, in the units used by the math contract: `A * N_COINS**N_COINS * 10000`. During a ramp, the value is interpolated.

Returns: A (`uint256`).

<SourceCode>

```vyper
@view
@external
def A() -> uint256:
    """
    @notice Returns the current pool amplification parameter.
    @return uint256 A param.
    """
    return self._A_gamma()[0]

@internal
@view
def _A_gamma() -> uint256[2]:
    t1: uint256 = self.future_A_gamma_time

    A_gamma_1: uint256 = self.future_A_gamma
    gamma1: uint256 = A_gamma_1 & 2**128 - 1
    A1: uint256 = A_gamma_1 >> 128

    if block.timestamp < t1:

        # --------------- Handle ramping up and down of A --------------------

        A_gamma_0: uint256 = self.initial_A_gamma
        t0: uint256 = self.initial_A_gamma_time

        t1 -= t0
        t0 = block.timestamp - t0
        t2: uint256 = t1 - t0

        A1 = ((A_gamma_0 >> 128) * t2 + A1 * t0) // t1
        gamma1 = ((A_gamma_0 & 2**128 - 1) * t2 + gamma1 * t0) // t1

    return [A1, gamma1]
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.A()
```

</Example>

::::

### `gamma`
::::description[`Twocrypto.gamma() -> uint256: view`]

Getter for the current `gamma` parameter, with `10**18` precision. During a ramp, the value is interpolated.

Returns: gamma (`uint256`).

<SourceCode>

```vyper
@view
@external
def gamma() -> uint256:
    """
    @notice Returns the current pool gamma parameter.
    @return uint256 gamma param.
    """
    return self._A_gamma()[1]

@internal
@view
def _A_gamma() -> uint256[2]:
    t1: uint256 = self.future_A_gamma_time

    A_gamma_1: uint256 = self.future_A_gamma
    gamma1: uint256 = A_gamma_1 & 2**128 - 1
    A1: uint256 = A_gamma_1 >> 128

    if block.timestamp < t1:

        # --------------- Handle ramping up and down of A --------------------

        A_gamma_0: uint256 = self.initial_A_gamma
        t0: uint256 = self.initial_A_gamma_time

        t1 -= t0
        t0 = block.timestamp - t0
        t2: uint256 = t1 - t0

        A1 = ((A_gamma_0 >> 128) * t2 + A1 * t0) // t1
        gamma1 = ((A_gamma_0 & 2**128 - 1) * t2 + gamma1 * t0) // t1

    return [A1, gamma1]
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.gamma()
```

</Example>

::::

### `D`
::::description[`Twocrypto.D() -> uint256: view`]

Getter for the stored invariant `D`. During an A/gamma ramp, operations recalculate it with the current parameters.

Returns: D (`uint256`).

<SourceCode>

```vyper
D: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.D()
```

</Example>

::::

### `initial_A_gamma`
::::description[`Twocrypto.initial_A_gamma() -> uint256: view`]

Getter for `A` and `gamma` at the start of the current or last ramp, packed as `A << 128 | gamma`.

Returns: packed initial A and gamma (`uint256`).

<SourceCode>

```vyper
initial_A_gamma: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.initial_A_gamma()
```

</Example>

::::

### `initial_A_gamma_time`
::::description[`Twocrypto.initial_A_gamma_time() -> uint256: view`]

Getter for the timestamp at which the current or last ramp started.

Returns: timestamp (`uint256`).

<SourceCode>

```vyper
initial_A_gamma_time: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.initial_A_gamma_time()
```

</Example>

::::

### `future_A_gamma`
::::description[`Twocrypto.future_A_gamma() -> uint256: view`]

Getter for the target `A` and `gamma` of the current or last ramp, packed as `A << 128 | gamma`.

Returns: packed future A and gamma (`uint256`).

<SourceCode>

```vyper
future_A_gamma: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.future_A_gamma()
```

</Example>

::::

### `future_A_gamma_time`
::::description[`Twocrypto.future_A_gamma_time() -> uint256: view`]

Getter for the timestamp at which the current or last ramp ends. It is `0` until the first ramp and is not reset after a ramp finishes.

Returns: timestamp (`uint256`).

<SourceCode>

```vyper
future_A_gamma_time: public(uint256)  # <------ Time when ramping is finished.
#         This value is 0 (default) when pool is first deployed, and only gets
#        populated by block.timestamp + future_time in `ramp_A_gamma` when the
#                      ramping process is initiated. After ramping is finished
#      (i.e. self.future_A_gamma_time < block.timestamp), the variable is left
#                                                            and not set to 0.
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.future_A_gamma_time()
```

</Example>

::::

### `ramp_A_gamma`
::::description[`Twocrypto.ramp_A_gamma(future_A: uint256, future_gamma: uint256, future_time: uint256)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the factory that deployed the pool, returned by [`admin`](#admin).
:::

Function to start a linear ramp of `A` and `gamma` from their current values to `future_A` and `future_gamma`, ending at `future_time`. The pool must have liquidity, no ramp may be active, and the ramp must last at least one day (`MIN_RAMP_TIME`). Each parameter can change by at most a factor of 10 (`MAX_PARAM_CHANGE`) and must stay within its bounds: `A` between `4000` and `40000000`, `gamma` between `10**10` and `199 * 10**15`.

| Input          | Type      | Description |
| -------------- | --------- | ----------- |
| `future_A`     | `uint256` | Target `A`. |
| `future_gamma` | `uint256` | Target `gamma`. |
| `future_time`  | `uint256` | Timestamp at which the ramp ends. |

Emits: `RampAgamma` event.

<SourceCode>

```vyper
event RampAgamma:
    initial_A: uint256
    future_A: uint256
    initial_gamma: uint256
    future_gamma: uint256
    initial_time: uint256
    future_time: uint256

MIN_RAMP_TIME: constant(uint256) = 86400
A_MULTIPLIER: constant(uint256) = 10000
MIN_A: constant(uint256) = N_COINS**N_COINS * A_MULTIPLIER // 10
MAX_A: constant(uint256) = N_COINS**N_COINS * A_MULTIPLIER * 1000
MAX_PARAM_CHANGE: constant(uint256) = 10
MIN_GAMMA: constant(uint256) = 10**10
MAX_GAMMA: constant(uint256) = 199 * 10**15 # 1.99 * 10**17

@external
@nonreentrant
def ramp_A_gamma(
    future_A: uint256, future_gamma: uint256, future_time: uint256
):
    """
    @notice Initialise Ramping A and gamma parameter values linearly.
    @dev Only accessible by factory admin, and only
    @param future_A The future A value.
    @param future_gamma The future gamma value.
    @param future_time The timestamp at which the ramping will end.
    """
    self._check_admin()
    assert self.D > 0  # dev: "pool has no liquidity"
    assert not self._is_ramping()  # dev: "ramp active"
    assert future_time > block.timestamp + MIN_RAMP_TIME - 1  # dev: "ramp time below minimum"

    A_gamma: uint256[2] = self._A_gamma()
    initial_A_gamma: uint256 = A_gamma[0] << 128
    initial_A_gamma = initial_A_gamma | A_gamma[1]

    assert future_A > MIN_A - 1  # dev: "A below minimum"
    assert future_A < MAX_A + 1  # dev: "A above maximum"
    assert future_gamma > MIN_GAMMA - 1  # dev: "gamma below minimum"
    assert future_gamma < MAX_GAMMA + 1  # dev: "gamma above maximum"

    ratio: uint256 = 10**18 * future_A // A_gamma[0]
    assert ratio < 10**18 * MAX_PARAM_CHANGE + 1  # dev: "A change too high"
    assert ratio > 10**18 // MAX_PARAM_CHANGE - 1  # dev: "A change too low"

    ratio = 10**18 * future_gamma // A_gamma[1]
    assert ratio < 10**18 * MAX_PARAM_CHANGE + 1  # dev: "gamma change too high"
    assert ratio > 10**18 // MAX_PARAM_CHANGE - 1  # dev: "gamma change too low"

    self.initial_A_gamma = initial_A_gamma
    self.initial_A_gamma_time = block.timestamp

    future_A_gamma: uint256 = future_A << 128
    future_A_gamma = future_A_gamma | future_gamma
    self.future_A_gamma_time = future_time
    self.future_A_gamma = future_A_gamma

    log RampAgamma(
        initial_A=A_gamma[0],
        future_A=future_A,
        initial_gamma=A_gamma[1],
        future_gamma=future_gamma,
        initial_time=block.timestamp,
        future_time=future_time
    )

@internal
@view
def _check_admin():
    assert msg.sender == staticcall factory.admin(), "only owner"
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.ramp_A_gamma(800000, 145000000000000, 1798761600)
```

</Example>

::::

### `stop_ramp_A_gamma`
::::description[`Twocrypto.stop_ramp_A_gamma()`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the factory that deployed the pool, returned by [`admin`](#admin).
:::

Function to stop an active ramp immediately, keeping the current interpolated `A` and `gamma`. Reverts if no ramp is active.

Emits: `StopRampA` event.

<SourceCode>

```vyper
event StopRampA:
    current_A: uint256
    current_gamma: uint256
    time: uint256

@external
@nonreentrant
def stop_ramp_A_gamma():
    """
    @notice Stop Ramping A and gamma parameters immediately.
    @dev Only accessible by factory admin.
    """
    self._check_admin()
    assert self._is_ramping()  # dev: "no ramp"

    A_gamma: uint256[2] = self._A_gamma()
    current_A_gamma: uint256 = A_gamma[0] << 128
    current_A_gamma = current_A_gamma | A_gamma[1]
    self.initial_A_gamma = current_A_gamma
    self.future_A_gamma = current_A_gamma
    self.initial_A_gamma_time = block.timestamp
    self.future_A_gamma_time = block.timestamp

    # ------ Now (block.timestamp < t1) is always False, so we return saved A.

    log StopRampA(current_A=A_gamma[0], current_gamma=A_gamma[1], time=block.timestamp)

@internal
@view
def _check_admin():
    assert msg.sender == staticcall factory.admin(), "only owner"
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.stop_ramp_A_gamma()
```

</Example>

::::

---

## Parameter Changes

### `apply_new_parameters`
::::description[`Twocrypto.apply_new_parameters(_new_mid_fee: uint256, _new_out_fee: uint256, _new_fee_gamma: uint256, _new_adjustment_step_min: uint256, _new_adjustment_step_max: uint256, _new_ma_time: uint256)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the factory that deployed the pool, returned by [`admin`](#admin).
:::

Function to set new fee and rebalancing parameters immediately. A parameter keeps its current value if the new value is out of range: `_new_mid_fee` below `MIN_FEE` (0.1 bps), `_new_out_fee` above `MAX_FEE` (100%), `_new_fee_gamma` of `10**18` or more, either adjustment step above `10**18`, or `_new_ma_time` of `872542` or more (7 days / `ln(2)`). The call reverts if `mid_fee` ends up above `out_fee`, `fee_gamma` is `0`, `_new_ma_time` is `86` or less, or `adjustment_step_min` ends up above `adjustment_step_max`. The event logs the values actually stored.

| Input                      | Type      | Description |
| -------------------------- | --------- | ----------- |
| `_new_mid_fee`             | `uint256` | New mid fee (`10**10` precision). |
| `_new_out_fee`             | `uint256` | New out fee (`10**10` precision). |
| `_new_fee_gamma`           | `uint256` | New fee gamma (`10**18` precision). |
| `_new_adjustment_step_min` | `uint256` | New minimum adjustment step (`10**18` precision). |
| `_new_adjustment_step_max` | `uint256` | New maximum adjustment step (`10**18` precision). |
| `_new_ma_time`             | `uint256` | New raw oracle averaging time: time in seconds divided by `ln(2)`. |

Emits: `NewParameters` event.

<SourceCode>

```vyper
event NewParameters:
    mid_fee: uint256
    out_fee: uint256
    fee_gamma: uint256
    adjustment_step_min: uint256
    adjustment_step_max: uint256
    ma_time: uint256

MIN_FEE: constant(uint256) = FEE_PRECISION * 1 // 10 // 10_000  # <-------------------------- 0.1 BPS.
MAX_FEE: constant(uint256) = FEE_PRECISION

@external
@nonreentrant
def apply_new_parameters(
    _new_mid_fee: uint256,
    _new_out_fee: uint256,
    _new_fee_gamma: uint256,
    _new_adjustment_step_min: uint256,
    _new_adjustment_step_max: uint256,
    _new_ma_time: uint256,
):
    """
    @notice Commit new parameters.
    @dev Only accessible by factory admin.
    @param _new_mid_fee The new mid fee.
    @param _new_out_fee The new out fee.
    @param _new_fee_gamma The new fee gamma.
    @param _new_adjustment_step_min The new minimum adjustment step.
    @param _new_adjustment_step_max The new maximum adjustment step.
    @param _new_ma_time The new ma time. ma_time is time_in_seconds/ln(2).
    """
    self._check_admin()

    # ----------------------------- Set fee params ---------------------------

    new_mid_fee: uint256 = _new_mid_fee
    new_out_fee: uint256 = _new_out_fee
    new_fee_gamma: uint256 = _new_fee_gamma

    current_fee_params: uint256[3] = self._unpack_3(self.packed_fee_params)

    if new_out_fee > MAX_FEE:
        new_out_fee = current_fee_params[1]

    if new_mid_fee < MIN_FEE:
        new_mid_fee = current_fee_params[0]
    assert new_mid_fee <= new_out_fee  # dev: "mid fee above out fee"

    if new_fee_gamma < 10**18:
        assert new_fee_gamma > 0  # dev: "fee gamma cannot be zero"
    else:
        new_fee_gamma = current_fee_params[2]

    self.packed_fee_params = self._pack_3([new_mid_fee, new_out_fee, new_fee_gamma])

    # ----------------- Set liquidity rebalancing parameters -----------------

    new_adjustment_step_min: uint256 = _new_adjustment_step_min
    new_adjustment_step_max: uint256 = _new_adjustment_step_max
    new_ma_time: uint256 = _new_ma_time

    current_rebalancing_params: uint256[3] = self._unpack_3(self.packed_rebalancing_params)

    if new_adjustment_step_min > 10**18:
        new_adjustment_step_min = current_rebalancing_params[0]

    if new_adjustment_step_max > 10**18:
        new_adjustment_step_max = current_rebalancing_params[1]

    if new_ma_time < 872542:  # <----- Calculated as: 7 * 24 * 60 * 60 / ln(2)
        assert new_ma_time > 86  # dev: "MA time below min value 60/ln(2)"
    else:
        new_ma_time = current_rebalancing_params[2]

    assert new_adjustment_step_min <= new_adjustment_step_max  # dev: "min adjustment above max"

    self.packed_rebalancing_params = self._pack_3(
        [new_adjustment_step_min, new_adjustment_step_max, new_ma_time]
    )

    # ---------------------------------- LOG ---------------------------------

    log NewParameters(
        mid_fee=new_mid_fee,
        out_fee=new_out_fee,
        fee_gamma=new_fee_gamma,
        adjustment_step_min=new_adjustment_step_min,
        adjustment_step_max=new_adjustment_step_max,
        ma_time=new_ma_time
    )

@internal
@view
def _check_admin():
    assert msg.sender == staticcall factory.admin(), "only owner"

@internal
@pure
def _pack_3(x: uint256[3]) -> uint256:
    """
    @notice Packs 3 integers with values <= 10**18 into a uint256
    @param x The uint256[3] to pack
    @return uint256 Integer with packed values
    """
    return (x[0] << 128) | (x[1] << 64) | x[2]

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
>>> Twocrypto.apply_new_parameters(5000000, 45000000, 230000000000000, 1000000000000, 5500000000000, 866)
```

</Example>

::::

---

## Policy

The policy mechanism is described in [Policy Contract](#policy-contract).

### `POLICY`
::::description[`Twocrypto.POLICY() -> address: view`]

Getter for the policy contract. The zero address means no policy is set.

Returns: policy contract (`address`).

<SourceCode>

```vyper
POLICY: public(Policy)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.POLICY()
```

</Example>

::::

### `set_policy_contract`
::::description[`Twocrypto.set_policy_contract(policy: address)`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the factory that deployed the pool, returned by [`admin`](#admin).
:::

Function to set or remove the policy contract. Pass the zero address to remove it. The policy cannot be one of the pool's coins. If a policy is set and the pool has liquidity, the pool's current state is pushed to it immediately.

| Input    | Type      | Description |
| -------- | --------- | ----------- |
| `policy` | `address` | New policy contract. |

Emits: `SetPolicyContract` event.

<SourceCode>

```vyper
event SetPolicyContract:
    policy: Policy

@external
@nonreentrant
def set_policy_contract(policy: Policy):
    """
    @notice Set the external policy contract.
    @param policy The new policy contract. Use empty(address) to disable.
    """
    self._check_admin()
    self._set_policy(policy)
    if policy != empty(Policy) and self.D > 0:
        # we do not push state if pool is empty
        self._update_policy_state(
            self._xp(self.balances, self.cached_price_scale),
            self.cached_price_scale,
            self.cached_price_oracle,
            self.last_prices,
            self.virtual_price,
            self.xcp_profit,
            self.D,
            True,
        )

@internal
def _set_policy(policy: Policy):
    assert policy.address != coins[0] and policy.address != coins[1]  # dev: "policy is coin"
    self.POLICY = policy
    log SetPolicyContract(policy=policy)

@internal
@view
def _check_admin():
    assert msg.sender == staticcall factory.admin(), "only owner"

@internal
def _update_policy_state(
    xp: uint256[N_COINS],
    price_scale: uint256,
    price_oracle: uint256,
    last_prices: uint256,
    virtual_price: uint256,
    xcp_profit: uint256,
    D: uint256,
    must_succeed: bool,
):
    policy: Policy = self.POLICY
    if policy != empty(Policy):
        data: Bytes[292] = abi_encode(
            xp,
            price_scale,
            price_oracle,
            last_prices,
            virtual_price,
            xcp_profit,
            D,
            self.last_timestamp,
            method_id=method_id("update_pool_state(uint256[2],uint256,uint256,uint256,uint256,uint256,uint256,uint256)"),
        )
        if must_succeed:
            raw_call(policy.address, data, max_outsize=0, revert_on_failure=True)
        else:
            gas_before_policy_call: uint256 = msg.gas
            success: bool = raw_call(
                policy.address,
                data,
                max_outsize=0,
                gas=300_000,
                revert_on_failure=False,
            )
            if not success:
                # Best-effort updates may fail, but the caller must provide
                # enough gas that policy OOG cannot be forced while leaving
                # enough gas for the pool to finish the balanced withdrawal.
                assert gas_before_policy_call >= 500_000
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.set_policy_contract('0x0000000000000000000000000000000000000000')
```

</Example>

::::

---

## LP Allowlist

A pool can restrict who can add liquidity. When the allowlist is enabled, [`add_liquidity`](#add_liquidity) reverts with `"!wl"` unless `msg.sender` is on it. Swaps, withdrawals and donations are not restricted. The enabled flag is stored at `lp_allowlist(0x0000000000000000000000000000000000000000)`.

### `lp_allowlist`
::::description[`Twocrypto.lp_allowlist(arg0: address) -> bool: view`]

Getter for whether `arg0` is on the LP allowlist. For the zero address, returns whether the allowlist is enabled.

| Input  | Type      | Description |
| ------ | --------- | ----------- |
| `arg0` | `address` | Address to check. |

Returns: whether the address is allowlisted, or whether the allowlist is enabled (`bool`).

<SourceCode>

```vyper
lp_allowlist: public(HashMap[address, bool])  # lp_allowlist(empty(address)) is the enabled flag
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.lp_allowlist('0x0000000000000000000000000000000000000000')
>>> Twocrypto.lp_allowlist('0x989AEb4d175e16225E39E87d0D97A3360524AD80')
```

</Example>

::::

### `change_allowlist`
::::description[`Twocrypto.change_allowlist(add: DynArray[address, 16], remove: DynArray[address, 16])`]

:::guard[Guarded Method]
This function is only callable by the `admin` of the factory that deployed the pool, returned by [`admin`](#admin).
:::

Function to add and remove up to 16 addresses each from the LP allowlist. Addresses in `remove` are processed first. The zero address in `remove` disables the allowlist; any non-zero address in `add` enables it, and the zero address in `add` is ignored. An `LPAllowlistChanged` event is emitted for every changed address, and once more at the end with the zero address and the final enabled state.

| Input    | Type                    | Description |
| -------- | ----------------------- | ----------- |
| `add`    | `DynArray[address, 16]` | Addresses to add. |
| `remove` | `DynArray[address, 16]` | Addresses to remove. |

Emits: `LPAllowlistChanged` events.

<SourceCode>

```vyper
event LPAllowlistChanged:
    user: indexed(address)
    allowed: bool

@external
@nonreentrant
def change_allowlist(add: DynArray[address, 16], remove: DynArray[address, 16]):
    """
    @notice Batch-update the LP allowlist.
    @dev The whitelist enabled flag is stored at `lp_allowlist[empty(address)]`.
         Entries in `remove` are cleared first, then entries in `add` are set.
         Any non-empty address in `add` enables the whitelist automatically.
         `empty(address)` in `add` is a no-op.
         `empty(address)` in `remove` disables the whitelist.
         The final enabled/disabled sentinel state is always logged once at the end.
    """
    self._check_admin()
    self._set_allowlist(add, remove)

@internal
def _set_allowlist(add: DynArray[address, 16], remove: DynArray[address, 16]):
    # The allowlist enabled flag is stored at `lp_allowlist[empty(address)]`.
    # `empty(address)` in `add` is ignored, while `empty(address)` in `remove`
    # disables the allowlist. After processing both arrays, we always emit the
    # final sentinel state once.
    for account: address in remove:
        if account == empty(address):
            self.lp_allowlist[empty(address)] = False
            continue

        self.lp_allowlist[account] = False
        log LPAllowlistChanged(user=account, allowed=False)

    for account: address in add:
        if account == empty(address):
            continue

        self.lp_allowlist[account] = True
        log LPAllowlistChanged(user=account, allowed=True)
        self.lp_allowlist[empty(address)] = True

    log LPAllowlistChanged(user=empty(address), allowed=self.lp_allowlist[empty(address)])

@internal
@view
def _check_admin():
    assert msg.sender == staticcall factory.admin(), "only owner"
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.change_allowlist(['0x989AEb4d175e16225E39E87d0D97A3360524AD80'], [])
>>> Twocrypto.change_allowlist([], ['0x0000000000000000000000000000000000000000'])
```

</Example>

::::

---

## Pool Initialization

A pool deployed with `gamma` set to the magic value `11111111111` requires initialization. The constructor stores the deploying account (`tx.origin`), and [`add_liquidity`](#add_liquidity) reverts with `"!init"` until [`initialize`](#initialize) has been called. This lets the deployer set the fee split, policy, initial price and allowlist before anyone can deposit.

### `initialize`
::::description[`Twocrypto.initialize(reserved_profit_fraction: uint256, admin_fee: uint256, policy: address, initial_price: uint256, allowlist_add: DynArray[address, 16], gamma: uint256)`]

:::guard[Guarded Method]
This function is only callable by the account that deployed the pool or by the `admin` of the factory, only once, and only before the pool has liquidity. It is only available for pools deployed with the magic `gamma` value.
:::

Function to initialize a pool: it replaces the magic `gamma` with the real value (keeping `A`), sets the fee split and the policy contract, sets the initial price scale and price oracle, and sets up the LP allowlist. The allowlist is enabled if `allowlist_add` contains any non-zero address. `initial_price` must be between `10**6` and `10**30`, exclusive.

| Input                      | Type                    | Description |
| -------------------------- | ----------------------- | ----------- |
| `reserved_profit_fraction` | `uint256`               | Reserved profit fraction (`10**10` precision). |
| `admin_fee`                | `uint256`               | Admin fee (`10**10` precision). |
| `policy`                   | `address`               | Policy contract, or the zero address for none. |
| `initial_price`            | `uint256`               | Initial price scale and price oracle. |
| `allowlist_add`            | `DynArray[address, 16]` | Addresses to add to the LP allowlist. |
| `gamma`                    | `uint256`               | The pool's `gamma`. |

Emits: `SetFeeParameters`, `SetPolicyContract` and `LPAllowlistChanged` events.

<SourceCode>

```vyper
deploy_eoa: address

@external
@nonreentrant
def initialize(
    reserved_profit_fraction: uint256,
    admin_fee: uint256,
    policy: Policy,
    initial_price: uint256,
    allowlist_add: DynArray[address, 16],
    gamma: uint256,
):
    """
    @notice One-time post-deploy initialization for init-required pools.
    @param reserved_profit_fraction Gross profit share reserved from rebalancing, with 10**10 precision.
    @param admin_fee The DAO share of the reserved profit bucket, with 10**10 precision.
    @param policy Optional policy contract to attach.
    @param initial_price Price scale and oracle seed to use before first liquidity.
    @param allowlist_add Initial LP allowlist entries. Any non-empty address
            enables the whitelist; `empty(address)` entries are ignored.
    @param gamma The pool's gamma, replacing the magic deployment gamma. A is kept.
    """

    # Access control: deployer or admin, only before liquidity is added.
    deploy_eoa: address = self.deploy_eoa
    assert deploy_eoa != empty(address)  # dev: "pool does not need initialization"
    assert self.D == 0  # dev: "pool already has liquidity"

    assert msg.sender == deploy_eoa or msg.sender == staticcall factory.admin()  # dev: "only deployer or admin"
    assert initial_price > 10**6 and initial_price < 10**30 # dev: "initial price out of bounds"
    assert gamma > MIN_GAMMA-1  # dev: "gamma below minimum"
    assert gamma < MAX_GAMMA+1  # dev: "gamma above maximum"

    # Keep A and set both ramp endpoints to the initial gamma.
    A_gamma: uint256 = (self.future_A_gamma >> 128 << 128) | gamma
    self.initial_A_gamma = A_gamma
    self.future_A_gamma = A_gamma
    self.initial_A_gamma_time = 0
    self.future_A_gamma_time = 0

    # Set fee params
    self._set_fee_parameters(reserved_profit_fraction, admin_fee)
    # Set policy
    self._set_policy(policy)
    self.cached_price_scale = initial_price
    self.cached_price_oracle = initial_price
    self.last_prices = initial_price

    # Start with the allowlist disabled; the helper enables it if at least one
    # non-empty address is provided in `allowlist_add`.
    self.lp_allowlist[empty(address)] = False
    empty_remove: DynArray[address, 16] = empty(DynArray[address, 16])
    self._set_allowlist(allowlist_add, empty_remove)

    # Reset deployment variable to deny further initialization
    self.deploy_eoa = empty(address)

@internal
def _set_fee_parameters(reserved_profit_fraction: uint256, admin_fee: uint256):
    assert reserved_profit_fraction <= FEE_PRECISION  # dev: "reserved profit fraction above 1e10"
    assert admin_fee <= MAX_ADMIN_FEE  # dev: "admin fee above max"

    self.admin_fee = admin_fee
    self.reserved_profit_fraction = reserved_profit_fraction
    log SetFeeParameters(reserved_profit_fraction=reserved_profit_fraction, admin_fee=admin_fee)

@internal
def _set_policy(policy: Policy):
    assert policy.address != coins[0] and policy.address != coins[1]  # dev: "policy is coin"
    self.POLICY = policy
    log SetPolicyContract(policy=policy)

@internal
def _set_allowlist(add: DynArray[address, 16], remove: DynArray[address, 16]):
    # The allowlist enabled flag is stored at `lp_allowlist[empty(address)]`.
    # `empty(address)` in `add` is ignored, while `empty(address)` in `remove`
    # disables the allowlist. After processing both arrays, we always emit the
    # final sentinel state once.
    for account: address in remove:
        if account == empty(address):
            self.lp_allowlist[empty(address)] = False
            continue

        self.lp_allowlist[account] = False
        log LPAllowlistChanged(user=account, allowed=False)

    for account: address in add:
        if account == empty(address):
            continue

        self.lp_allowlist[account] = True
        log LPAllowlistChanged(user=account, allowed=True)
        self.lp_allowlist[empty(address)] = True

    log LPAllowlistChanged(user=empty(address), allowed=self.lp_allowlist[empty(address)])

@deploy
def __init__(
    _name: String[64],
    _symbol: String[32],
    _coins: address[N_COINS],
    _math: address,  # not used, left for compatibility with legacy factory
    _salt: bytes32, # not used, left for compatibility with legacy factory
    packed_precisions: uint256,
    packed_gamma_A: uint256,
    packed_fee_params: uint256,
    packed_rebalancing_params: uint256,
    initial_price: uint256,
):

    # These immutable assignments are source-patched into the blueprint at
    # deploy time for deployments that embed periphery addresses.
    VIEW = Views(empty(address))
    MATH = Math(empty(address))
    self.POLICY = Policy(empty(address))

    # Gross profit bucket reserved from rebalancing and split between admin/LPs.
    self.reserved_profit_fraction = FEE_PRECISION * 50 // 100

    # Split between DAO and LPs of the admin/LP share of fees.
    self.admin_fee = FEE_PRECISION * 50 // 100

    factory = Factory(msg.sender)
    name = _name
    symbol = _symbol
    coins = _coins

    PRECISIONS = self._unpack_2(packed_precisions)  # <-- Precisions of coins.

    # --------------- Validate A and gamma parameters here and not in factory.
    gamma_A: uint256[2] = self._unpack_2(packed_gamma_A)  # gamma is at idx 0.

    if gamma_A[0] == 11111111111:
        # magic value that enables pool initialization by deployer (set whitelist, admin_fee, lpf)
        # tx.origin is accepted here because pools are deployed only via the Curve factory.
        self.deploy_eoa = tx.origin

    assert gamma_A[0] > MIN_GAMMA-1  # dev: "gamma below minimum"
    assert gamma_A[0] < MAX_GAMMA+1  # dev: "gamma above maximum"

    assert gamma_A[1] > MIN_A-1  # dev: "A below minimum"
    assert gamma_A[1] < MAX_A+1  # dev: "A above maximum"

    fee_params: uint256[3] = self._unpack_3(packed_fee_params)
    assert fee_params[0] > MIN_FEE - 1  # dev: "fee below minimum"
    assert fee_params[1] >= fee_params[0]  # dev: "mid fee above out fee"
    assert fee_params[1] < MAX_FEE + 1  # dev: "fee above maximum"

    # Factories check each rebalancing parameter's range but not their order
    # (legacy factories name the first two fields `allowed_extra_profit` and
    # `adjustment_step`). A step min above the step max would silently disable
    # rebalancing forever.
    rebalancing_params: uint256[3] = self._unpack_3(packed_rebalancing_params)
    assert rebalancing_params[0] <= rebalancing_params[1]  # dev: "min adjustment above max"

    self.initial_A_gamma = packed_gamma_A
    self.future_A_gamma = packed_gamma_A
    # ------------------------------------------------------------------------

    self.packed_rebalancing_params = packed_rebalancing_params  # <-- Contains
    #               rebalancing params: adjustment_step_min, adjustment_step_max,
    #                                                         and ma_exp_time.
    #               Note: legacy factories may still refer to the first two packed
    #               fields as `allowed_extra_profit` and `adjustment_step`.

    self.packed_fee_params = packed_fee_params  # <-------------- Contains Fee
    #                                  params: mid_fee, out_fee and fee_gamma.

    self.cached_price_scale = initial_price
    self.cached_price_oracle = initial_price
    self.last_prices = initial_price
    self.last_timestamp = block.timestamp

    self.donation_duration = 7 * 86400


    self.donation_protection_expiry_ts = 0
    self.donation_protection_period =  600   # decay of protection factor in seconds
    self.donation_protection_lp_threshold = 20 * PRECISION // 100  # 20%
    self.donation_protection_extension_remainder = 0
    self.donation_shares_max_ratio = 10 * PRECISION // 100  # 10%

    log Transfer(sender=empty(address), receiver=self, value=0)  # <------- Fire empty transfer from
    #                                       0x0 to self for indexers to catch.
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.initialize(5000000000, 5000000000, '0x0000000000000000000000000000000000000000', 1000000000000000000, [], 145000000000000)
```

</Example>

::::

---

## Contract Info Methods

### `admin`
::::description[`Twocrypto.admin() -> address: view`]

Getter for the pool admin, read from the factory. The admin can call all guarded methods on this page.

Returns: admin (`address`).

<SourceCode>

```vyper
@external
@view
def admin() -> address:
    """
    @notice Returns the address of the pool's admin.
    @return address Admin.
    """
    return staticcall factory.admin()
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.admin()
```

</Example>

::::

### `factory`
::::description[`Twocrypto.factory() -> address: view`]

Getter for the factory that deployed the pool.

Returns: factory (`address`).

<SourceCode>

```vyper
factory: public(immutable(Factory))
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.factory()
```

</Example>

::::

### `coins`
::::description[`Twocrypto.coins(arg0: uint256) -> address: view`]

Getter for the coin at index `arg0`.

| Input  | Type      | Description |
| ------ | --------- | ----------- |
| `arg0` | `uint256` | Coin index (`0` or `1`). |

Returns: coin (`address`).

<SourceCode>

```vyper
coins: public(immutable(address[N_COINS]))
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.coins(0)
```

</Example>

::::

### `balances`
::::description[`Twocrypto.balances(arg0: uint256) -> uint256: view`]

Getter for the pool's balance of coin `arg0`, excluding accrued admin fees.

| Input  | Type      | Description |
| ------ | --------- | ----------- |
| `arg0` | `uint256` | Coin index. |

Returns: coin balance (`uint256`).

<SourceCode>

```vyper
balances: public(uint256[N_COINS])
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.balances(0)
```

</Example>

::::

### `precisions`
::::description[`Twocrypto.precisions() -> uint256[2]: view`]

Getter for the multipliers that scale each coin's balance to 18 decimals (`10**(18 - decimals)`).

Returns: precisions (`uint256[2]`).

<SourceCode>

```vyper
PRECISIONS: immutable(uint256[N_COINS])

@view
@external
def precisions() -> uint256[N_COINS]:  # <-------------- For by view contract.
    """
    @notice Returns the precisions of each coin in the pool.
    @return uint256[3] precisions of coins.
    """
    return PRECISIONS
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.precisions()
```

</Example>

::::

### `MATH`
::::description[`Twocrypto.MATH() -> address: view`]

Getter for the [`TwocryptoMath`](../utility-contracts/math.md) contract used by the pool.

Returns: math contract (`address`).

<SourceCode>

```vyper
MATH: public(immutable(Math))
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.MATH()
'0xEEee569E9d3B17aBbE907C54398112840FCFD9b0'
```

</Example>

::::

### `VIEW`
::::description[`Twocrypto.VIEW() -> address: view`]

Getter for the [`TwocryptoView`](../utility-contracts/views.md) contract used by the pool.

Returns: view contract (`address`).

<SourceCode>

```vyper
VIEW: public(immutable(Views))
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.VIEW()
'0xb472d2E89DF938f6b78a7C11B9318EA5bF0860af'
```

</Example>

::::

### `version`
::::description[`Twocrypto.version() -> String[8]: view`]

Getter for the version of the pool implementation.

Returns: version (`String[8]`).

<SourceCode>

```vyper
version: public(constant(String[8])) = "v3.1.0"
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.version()
'v3.1.0'
```

</Example>

::::

---

## LP Token

The pool is also the ERC-20 LP token. Transfers to the pool itself or to the zero address revert with `"!receiver"`.

### `name`
::::description[`Twocrypto.name() -> String[64]: view`]

Getter for the name of the LP token, set at deployment.

Returns: name (`String[64]`).

<SourceCode>

```vyper
name: public(immutable(String[64]))
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.name()
```

</Example>

::::

### `symbol`
::::description[`Twocrypto.symbol() -> String[32]: view`]

Getter for the symbol of the LP token, set at deployment.

Returns: symbol (`String[32]`).

<SourceCode>

```vyper
symbol: public(immutable(String[32]))
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.symbol()
```

</Example>

::::

### `decimals`
::::description[`Twocrypto.decimals() -> uint8: view`]

Getter for the decimals of the LP token.

Returns: decimals (`uint8`).

<SourceCode>

```vyper
decimals: public(constant(uint8)) = 18
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.decimals()
18
```

</Example>

::::

### `totalSupply`
::::description[`Twocrypto.totalSupply() -> uint256: view`]

Getter for the total supply of the LP token, including donation shares. Donation shares are counted in the supply but not held by any account. See [`user_supply`](#user_supply).

Returns: total supply (`uint256`).

<SourceCode>

```vyper
totalSupply: public(uint256)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.totalSupply()
```

</Example>

::::

### `balanceOf`
::::description[`Twocrypto.balanceOf(arg0: address) -> uint256: view`]

Getter for the LP token balance of `arg0`.

| Input  | Type      | Description |
| ------ | --------- | ----------- |
| `arg0` | `address` | Account. |

Returns: LP token balance (`uint256`).

<SourceCode>

```vyper
balanceOf: public(HashMap[address, uint256])
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.balanceOf('0x989AEb4d175e16225E39E87d0D97A3360524AD80')
```

</Example>

::::

### `allowance`
::::description[`Twocrypto.allowance(arg0: address, arg1: address) -> uint256: view`]

Getter for the amount of LP tokens `arg1` may transfer on behalf of `arg0`.

| Input  | Type      | Description |
| ------ | --------- | ----------- |
| `arg0` | `address` | Owner. |
| `arg1` | `address` | Spender. |

Returns: allowance (`uint256`).

<SourceCode>

```vyper
allowance: public(HashMap[address, HashMap[address, uint256]])
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.allowance('0x989AEb4d175e16225E39E87d0D97A3360524AD80', '0x0000000000000000000000000000000000000001')
```

</Example>

::::

### `transfer`
::::description[`Twocrypto.transfer(_to: address, _value: uint256) -> bool`]

Function to transfer `_value` LP tokens from `msg.sender` to `_to`.

| Input    | Type      | Description |
| -------- | --------- | ----------- |
| `_to`    | `address` | Receiver. |
| `_value` | `uint256` | Amount to transfer. |

Returns: `True` on success (`bool`).

Emits: `Transfer` event.

<SourceCode>

```vyper
event Transfer:
    sender: indexed(address)
    receiver: indexed(address)
    value: uint256

@external
def transfer(_to: address, _value: uint256) -> bool:
    """
    @dev Transfer token for a specified address
    @param _to The address to transfer to.
    @param _value The amount to be transferred.
    @return bool True on successful transfer. Reverts otherwise.
    """
    self._transfer(msg.sender, _to, _value)
    return True

@internal
def _transfer(_from: address, _to: address, _value: uint256):
    assert _to not in [self, empty(address)], "!receiver"

    self.balanceOf[_from] -= _value
    self.balanceOf[_to] += _value

    log Transfer(sender=_from, receiver=_to, value=_value)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.transfer('0x989AEb4d175e16225E39E87d0D97A3360524AD80', 1000000000000000000)
```

</Example>

::::

### `transferFrom`
::::description[`Twocrypto.transferFrom(_from: address, _to: address, _value: uint256) -> bool`]

Function to transfer `_value` LP tokens from `_from` to `_to` using the caller's allowance. An allowance of `max_value(uint256)` is not decreased.

| Input    | Type      | Description |
| -------- | --------- | ----------- |
| `_from`  | `address` | Owner of the tokens. |
| `_to`    | `address` | Receiver. |
| `_value` | `uint256` | Amount to transfer. |

Returns: `True` on success (`bool`).

Emits: `Transfer` and `Approval` events.

<SourceCode>

```vyper
event Transfer:
    sender: indexed(address)
    receiver: indexed(address)
    value: uint256

event Approval:
    owner: indexed(address)
    spender: indexed(address)
    value: uint256

@external
def transferFrom(_from: address, _to: address, _value: uint256) -> bool:
    """
    @dev Transfer tokens from one address to another.
    @param _from address The address which you want to send tokens from
    @param _to address The address which you want to transfer to
    @param _value uint256 the amount of tokens to be transferred
    @return bool True on successul transfer. Reverts otherwise.
    """
    _allowance: uint256 = self.allowance[_from][msg.sender]
    if _allowance != max_value(uint256):
        self._approve(_from, msg.sender, _allowance - _value)

    self._transfer(_from, _to, _value)
    return True

@internal
def _approve(_owner: address, _spender: address, _value: uint256):
    self.allowance[_owner][_spender] = _value

    log Approval(owner=_owner, spender=_spender, value=_value)

@internal
def _transfer(_from: address, _to: address, _value: uint256):
    assert _to not in [self, empty(address)], "!receiver"

    self.balanceOf[_from] -= _value
    self.balanceOf[_to] += _value

    log Transfer(sender=_from, receiver=_to, value=_value)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.transferFrom('0x989AEb4d175e16225E39E87d0D97A3360524AD80', '0x0000000000000000000000000000000000000001', 1000000000000000000)
```

</Example>

::::

### `approve`
::::description[`Twocrypto.approve(_spender: address, _value: uint256) -> bool`]

Function to allow `_spender` to transfer up to `_value` LP tokens on behalf of `msg.sender`.

| Input      | Type      | Description |
| ---------- | --------- | ----------- |
| `_spender` | `address` | Spender. |
| `_value`   | `uint256` | Allowance. |

Returns: `True` on success (`bool`).

Emits: `Approval` event.

<SourceCode>

```vyper
event Approval:
    owner: indexed(address)
    spender: indexed(address)
    value: uint256

@external
def approve(_spender: address, _value: uint256) -> bool:
    """
    @notice Allow `_spender` to transfer up to `_value` amount
            of tokens from the caller's account.
    @param _spender The account permitted to spend up to `_value` amount of
                    caller's funds.
    @param _value The amount of tokens `_spender` is allowed to spend.
    @return bool Success
    """
    self._approve(msg.sender, _spender, _value)
    return True

@internal
def _approve(_owner: address, _spender: address, _value: uint256):
    self.allowance[_owner][_spender] = _value

    log Approval(owner=_owner, spender=_spender, value=_value)
```

</SourceCode>

<Example>

```shell
>>> Twocrypto.approve('0x0000000000000000000000000000000000000001', 1000000000000000000)
```

</Example>

::::
