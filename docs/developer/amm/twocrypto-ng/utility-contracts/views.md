# TwocryptoView

The `TwocryptoView` contract contains view-only methods that quote swaps and liquidity operations for Twocrypto-NG pools. They can be gas-inefficient when called from smart contracts. Every method takes the address of the pool (`swap`) as an argument and reads the pool's state, so one deployment serves all pools.

Pools call this contract through their immutable `VIEW` address for their own [`get_dy`](../pools/twocrypto.md#get_dy), [`get_dx`](../pools/twocrypto.md#get_dx), [`calc_token_amount`](../pools/twocrypto.md#calc_token_amount), [`price_oracle`](../pools/twocrypto.md#price_oracle) and [`lp_price`](../pools/twocrypto.md#lp_price) methods. The invariant math comes from the pool's [`MATH`](math.md) contract.

:::vyper[`TwocryptoView.vy`]

The source code for the `TwocryptoView.vy` contract can be found on [GitHub](https://github.com/curvefi/twocrypto-ng/blob/173ff54ea2a77c067cf31132487a169ee00f896f/contracts/main/TwocryptoView.vy). The contract is written in [Vyper](https://vyperlang.org/) version `0.4.3`.

The contract is deployed on :logos-ethereum: Ethereum at [`0xb472d2E89DF938f6b78a7C11B9318EA5bF0860af`](https://etherscan.io/address/0xb472d2E89DF938f6b78a7C11B9318EA5bF0860af).

<ContractABI>

```json
[{"stateMutability":"view","type":"function","name":"lp_price","inputs":[{"name":"price_oracle","type":"uint256"},{"name":"price_scale","type":"uint256"},{"name":"swap","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"price_oracle","inputs":[{"name":"price_oracle","type":"uint256"},{"name":"price_scale","type":"uint256"},{"name":"swap","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"get_dy","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dx","type":"uint256"},{"name":"swap","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"get_dx","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dy","type":"uint256"},{"name":"swap","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"get_dx","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dy","type":"uint256"},{"name":"swap","type":"address"},{"name":"n_iter","type":"uint256"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_withdraw_one_coin","inputs":[{"name":"token_amount","type":"uint256"},{"name":"i","type":"uint256"},{"name":"swap","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_token_amount","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"deposit","type":"bool"},{"name":"swap","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_token_amount","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"deposit","type":"bool"},{"name":"swap","type":"address"},{"name":"donation","type":"bool"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_fee_get_dy","inputs":[{"name":"i","type":"uint256"},{"name":"j","type":"uint256"},{"name":"dx","type":"uint256"},{"name":"swap","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_fee_token_amount","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"deposit","type":"bool"},{"name":"swap","type":"address"}],"outputs":[{"name":"","type":"uint256"}]},{"stateMutability":"view","type":"function","name":"calc_fee_token_amount","inputs":[{"name":"amounts","type":"uint256[2]"},{"name":"deposit","type":"bool"},{"name":"swap","type":"address"},{"name":"donation","type":"bool"}],"outputs":[{"name":"","type":"uint256"}]}]
```

</ContractABI>

:::

:::info

All methods recompute `D` with the current `A` and `gamma` while the pool is ramping, the same way the pool does. In the examples below, `pool` stands for the address of a Twocrypto-NG v3.1.0 pool.

:::

---

## Exchange Methods

### `get_dy`
::::description[`TwocryptoView.get_dy(i: uint256, j: uint256, dx: uint256, swap: address) -> uint256: view`]

Function to calculate the amount of coin `j` received for swapping `dx` of coin `i`, including the swap fee. The fee is the pool's dynamic fee ([`fee_calc`](../pools/twocrypto.md#fee_calc)) at the balances after the swap.

| Input  | Type      | Description |
| ------ | --------- | ----------- |
| `i`    | `uint256` | Index of the input coin. |
| `j`    | `uint256` | Index of the output coin. |
| `dx`   | `uint256` | Amount of coin `i` to swap. |
| `swap` | `address` | Pool address. |

Returns: amount of coin `j` received (`uint256`).

<SourceCode>

<Tabs>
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
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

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

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> TwocryptoView.get_dy(0, 1, 1000000000000000000, pool)
```

</Example>

::::

### `get_dx`
::::description[`TwocryptoView.get_dx(i: uint256, j: uint256, dy: uint256, swap: address, n_iter: uint256 = 5) -> uint256: view`]

Function to calculate the amount of coin `i` needed to receive `dy` of coin `j`, including the swap fee. The result is an approximation: the method solves for the input needed to receive `dy` plus the fee, recomputes the fee at the resulting balances and repeats this `n_iter` times. More iterations give a closer estimate, but the result is never exact.

| Input    | Type      | Description |
| -------- | --------- | ----------- |
| `i`      | `uint256` | Index of the input coin. |
| `j`      | `uint256` | Index of the output coin. |
| `dy`     | `uint256` | Amount of coin `j` to receive. |
| `swap`   | `address` | Pool address. |
| `n_iter` | `uint256` | Number of iterations (maximum `100`). Defaults to `5`. |

Returns: approximate amount of coin `i` needed (`uint256`).

<SourceCode>

<Tabs>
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
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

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

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> TwocryptoView.get_dx(0, 1, 1000000000000000000, pool)
>>> TwocryptoView.get_dx(0, 1, 1000000000000000000, pool, 10)
```

</Example>

::::

### `calc_fee_get_dy`
::::description[`TwocryptoView.calc_fee_get_dy(i: uint256, j: uint256, dx: uint256, swap: address) -> uint256: view`]

Function to calculate the fee charged when swapping `dx` of coin `i` for coin `j`, in units of coin `j`. This is the amount subtracted from the output in [`get_dy`](#get_dy).

| Input  | Type      | Description |
| ------ | --------- | ----------- |
| `i`    | `uint256` | Index of the input coin. |
| `j`    | `uint256` | Index of the output coin. |
| `dx`   | `uint256` | Amount of coin `i` to swap. |
| `swap` | `address` | Pool address. |

Returns: fee in coin `j` (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="TwocryptoView.vy" label="TwocryptoView.vy">

```vyper
@external
@view
def calc_fee_get_dy(i: uint256, j: uint256, dx: uint256, swap: address
) -> uint256:

    dy: uint256 = 0
    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    dy, xp = self._get_dy_nofee(i, j, dx, swap)

    return (staticcall Curve(swap).fee_calc(xp)) * dy // FEE_PRECISION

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
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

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

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> TwocryptoView.calc_fee_get_dy(0, 1, 1000000000000000000, pool)
```

</Example>

::::

---

## Liquidity Methods

### `calc_token_amount`
::::description[`TwocryptoView.calc_token_amount(amounts: uint256[2], deposit: bool, swap: address, donation: bool = False) -> uint256: view`]

Function to calculate the LP tokens minted for a deposit, or the LP tokens burned for a withdrawal of `amounts`, including fees.

- **Deposit** (`deposit = True`): the fee is subtracted from the minted amount. If `donation` is `True`, the quote is for a [donation](../pools/twocrypto.md#donations), where only the noise fee is charged. The returned amount is then added to the pool's donation shares instead of being minted to the caller.
- **Withdrawal** (`deposit = False`): the fee is added to the amount of LP tokens burned.
- **Empty pool**: for the first deposit, the quote is the initial supply minus the `10**4` LP tokens (`MINIMUM_LIQUIDITY`) locked in the pool, and `0` if it would not exceed that amount. Donations return `0`, since the pool rejects them until it holds liquidity.

| Input      | Type         | Description |
| ---------- | ------------ | ----------- |
| `amounts`  | `uint256[2]` | Amounts of each coin to deposit or withdraw. |
| `deposit`  | `bool`       | `True` for a deposit, `False` for a withdrawal. |
| `swap`     | `address`    | Pool address. |
| `donation` | `bool`       | Whether the deposit is a donation. Defaults to `False`. |

Returns: amount of LP tokens minted or burned (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="TwocryptoView.vy" label="TwocryptoView.vy">

```vyper
MINIMUM_LIQUIDITY: constant(uint256) = 10**4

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

@internal
@pure
def _xcp(D: uint256, price_scale: uint256) -> uint256:
    return D * PRECISION // N_COINS // isqrt(PRECISION * price_scale)
```

</TabItem>
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

```vyper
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

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> TwocryptoView.calc_token_amount([1000000000000000000, 1000000000000000000], True, pool)
>>> TwocryptoView.calc_token_amount([1000000000000000000, 0], True, pool, True)
>>> TwocryptoView.calc_token_amount([1000000000000000000, 1000000000000000000], False, pool)
```

</Example>

::::

### `calc_fee_token_amount`
::::description[`TwocryptoView.calc_fee_token_amount(amounts: uint256[2], deposit: bool, swap: address, donation: bool = False) -> uint256: view`]

Function to calculate the fee, in LP tokens, charged for depositing or withdrawing `amounts`. This is the amount subtracted from or added to the result of [`calc_token_amount`](#calc_token_amount). Returns `0` for the first deposit into an empty pool.

| Input      | Type         | Description |
| ---------- | ------------ | ----------- |
| `amounts`  | `uint256[2]` | Amounts of each coin to deposit or withdraw. |
| `deposit`  | `bool`       | `True` for a deposit, `False` for a withdrawal. |
| `swap`     | `address`    | Pool address. |
| `donation` | `bool`       | Whether the deposit is a donation. Defaults to `False`. |

Returns: fee in LP tokens (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="TwocryptoView.vy" label="TwocryptoView.vy">

```vyper
@view
@external
def calc_fee_token_amount(
    amounts: uint256[N_COINS], deposit: bool, swap: address, donation: bool = False
) -> uint256:

    d_token: uint256 = 0
    amountsp: uint256[N_COINS] = empty(uint256[N_COINS])
    xp: uint256[N_COINS] = empty(uint256[N_COINS])
    d_token, amountsp, xp = self._calc_dtoken_nofee(amounts, deposit, swap)
    if deposit and staticcall Curve(swap).D() == 0:
        return 0

    return (staticcall Curve(swap).calc_token_fee(amounts, xp, donation, deposit)) * d_token // FEE_PRECISION + 1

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

@internal
@pure
def _xcp(D: uint256, price_scale: uint256) -> uint256:
    return D * PRECISION // N_COINS // isqrt(PRECISION * price_scale)
```

</TabItem>
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

```vyper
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

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> TwocryptoView.calc_fee_token_amount([1000000000000000000, 0], True, pool)
```

</Example>

::::

### `calc_withdraw_one_coin`
::::description[`TwocryptoView.calc_withdraw_one_coin(token_amount: uint256, i: uint256, swap: address) -> uint256: view`]

Function to calculate the amount of coin `i` received for burning `token_amount` LP tokens in a single-coin withdrawal, including fees. The call is forwarded to the pool's own [`calc_withdraw_one_coin`](../pools/twocrypto.md#calc_withdraw_one_coin).

| Input          | Type      | Description |
| -------------- | --------- | ----------- |
| `token_amount` | `uint256` | Amount of LP tokens to burn. |
| `i`            | `uint256` | Index of the coin to withdraw. |
| `swap`         | `address` | Pool address. |

Returns: amount of coin `i` received (`uint256`).

<SourceCode>

<Tabs>
<TabItem value="TwocryptoView.vy" label="TwocryptoView.vy">

```vyper
@view
@external
def calc_withdraw_one_coin(
    token_amount: uint256, i: uint256, swap: address
) -> uint256:
    return staticcall Curve(swap).calc_withdraw_one_coin(token_amount, i)
```

</TabItem>
<TabItem value="Twocrypto.vy" label="Twocrypto.vy">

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

</TabItem>
</Tabs>

</SourceCode>

<Example>

```shell
>>> TwocryptoView.calc_withdraw_one_coin(1000000000000000000, 0, pool)
```

</Example>

::::

---

## Oracle Methods

### `price_oracle`
::::description[`TwocryptoView.price_oracle(price_oracle: uint256, price_scale: uint256, swap: address) -> uint256: view`]

Function to calculate the current value of a pool's price oracle. The pool stores the oracle only when it updates it, which happens at most once per block. This function applies the moving average up to the current block: if time has passed since the pool's `last_timestamp`, the last spot price (capped to between half and twice `price_scale`) is blended into the stored oracle value with the weight `1 - e^(-dt / ma_time)`.

| Input          | Type      | Description |
| -------------- | --------- | ----------- |
| `price_oracle` | `uint256` | Stored (cached) price oracle of the pool. |
| `price_scale`  | `uint256` | Current price scale of the pool. |
| `swap`         | `address` | Pool address. |

The pool calls this method from its own [`price_oracle`](../pools/twocrypto.md#price_oracle), passing its internal `cached_price_oracle` and `cached_price_scale`. The stored oracle value is not public, so integrators should read the oracle from the pool instead of calling this method directly.

Returns: price oracle of the second coin in terms of the first coin (`uint256`).

<SourceCode>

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

</SourceCode>

<Example>

```shell
>>> TwocryptoView.price_oracle(price_oracle, price_scale, pool)
```

</Example>

::::

### `lp_price`
::::description[`TwocryptoView.lp_price(price_oracle: uint256, price_scale: uint256, swap: address) -> uint256: view`]

Function to calculate the price of the pool's LP token in terms of the first coin, as `2 * virtual_price * sqrt(price_oracle)`. The virtual price is computed from the pool's current `D`, the given `price_scale` and the LP token's `totalSupply`; the oracle is extrapolated to the current block as in [`price_oracle`](#price_oracle).

| Input          | Type      | Description |
| -------------- | --------- | ----------- |
| `price_oracle` | `uint256` | Stored (cached) price oracle of the pool. |
| `price_scale`  | `uint256` | Current price scale of the pool. |
| `swap`         | `address` | Pool address. |

The pool calls this method from its own [`lp_price`](../pools/twocrypto.md#lp_price), passing its internal `cached_price_oracle` and `cached_price_scale`; integrators should read the LP price from the pool.

Returns: LP token price (`uint256`).

<SourceCode>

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

</SourceCode>

<Example>

```shell
>>> TwocryptoView.lp_price(price_oracle, price_scale, pool)
```

</Example>

::::
