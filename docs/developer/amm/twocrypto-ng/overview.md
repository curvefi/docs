import DocCard, { DocCardGrid } from '@site/src/components/DocCard'

The **Twocrypto-NG contract infrastructure** represents an **optimized version of Curve Finance Crypto pools**.

:::deploy[Contract Source & Deployment]

Source code is available on [GitHub](https://github.com/curvefi/twocrypto-ng/tree/173ff54ea2a77c067cf31132487a169ee00f896f/contracts/main). The contracts are written in [Vyper](https://vyperlang.org/) version `0.4.3`.

The v3.1.0 contracts are deployed on :logos-ethereum: Ethereum at:

- Pool blueprint (`Twocrypto.vy`): [`0xC3004A797Bc575c996119877AAB4E53592800A60`](https://etherscan.io/address/0xC3004A797Bc575c996119877AAB4E53592800A60)
- `TwocryptoView.vy`: [`0xb472d2E89DF938f6b78a7C11B9318EA5bF0860af`](https://etherscan.io/address/0xb472d2E89DF938f6b78a7C11B9318EA5bF0860af)
- `TwocryptoMath.vy`: [`0xEEee569E9d3B17aBbE907C54398112840FCFD9b0`](https://etherscan.io/address/0xEEee569E9d3B17aBbE907C54398112840FCFD9b0)

:::

---


**The AMM infrastructure involves the following parts:**

<DocCardGrid>
  <DocCard title="AMM Blueprint Contract" link="./pools/twocrypto" linkText="Twocrypto.vy">

The AMM is a **2-coin, auto-rebalancing Cryptoswap implementation** (version 3.1.0). The **pool contract is an ERC20-compliant LP token**. The share of profits that goes to the admin is configurable per pool via `reserved_profit_fraction` and `admin_fee` (25% of fees by default).

  </DocCard>
  <DocCard title="CurveTwocryptoFactory.vy" icon="vyper" link="../../factory/twocrypto-ng/overview" linkText="CurveTwocryptoFactory.vy">

The Factory allows the permissionless deployment of liquidity pools and gauges. It can accommodate **multiple blueprints of the AMM** contract. The admin can implement parameter changes, change the fee recipient, and upgrade implementations.

  </DocCard>
  <DocCard title="Views Contract" link="./utility-contracts/views" linkText="TwocryptoView.vy">

Contains **view methods relevant for integrators** and users. Its address is embedded in the pool blueprint as an immutable and can be read from a pool via `VIEW()`.

  </DocCard>
  <DocCard title="Math Contract" link="./utility-contracts/math" linkText="TwocryptoMath.vy">

A contract which contains the **math functions used in the AMM**. Its address is embedded in the pool blueprint as an immutable and can be read from a pool via `MATH()`.

  </DocCard>
  <DocCard title="Liquidity Gauge Blueprint">

A liquidity gauge blueprint contract which deploys a liquidity gauge of a pool on Ethereum. On sidechains, gauges need to be deployed via the [`RootChainGaugeFactory`](../../gauges/xchain-gauges/root-gauge-factory.md).

  </DocCard>
</DocCardGrid>

---

## New Features

**New features over the regular two-coin CryptoSwap implementation:**

- New fee claiming approach
- [**`exchange_received`**](#exchange_received)
- [**Donations**](./pools/twocrypto.md#donation-mechanism) that unlock over time and fund rebalancing
- [**Fixed-output withdrawals**](./pools/twocrypto.md#remove_liquidity_fixed_out) via `remove_liquidity_fixed_out`
- An optional [**policy contract**](./pools/twocrypto.md#policy-contract) that can override the fee and steer `price_scale`
- An optional [**LP allowlist**](./pools/twocrypto.md#lp-allowlist) and [**post-deploy initialization**](./pools/twocrypto.md#pool-initialization)
- Overall gas optimizations


### Fee Claiming

Admin fees of a Curve pool are usually claimed through an external function, callable by anyone. **Twocrypto-NG does not have any external function to directly claim fees**. Instead, the admin share of every fee is set aside in coin balances (`admin_balances`) when the fee is charged. These balances are sent to the fee receiver set in the Factory by an internal function, which is called when liquidity is removed via `remove_liquidity_one_coin` or `remove_liquidity_fixed_out`, at most once every 24 hours.

<Dropdown title="`_claim_admin_fees()`">

```vyper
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
```

</Dropdown>

### `exchange_received`

This function **allows the exchange of tokens without actually transferring tokens in**, as the exchange is based on the change of the coins balances within the pool.
Users of this method are dex aggregators, arbitrageurs, or other users who **do not wish to grant approvals to the contract**. They can instead send tokens directly to the contract and call **`exchange_received()`**.

<Dropdown title="Transfer logic when using `exchange_received()`">

```vyper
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
```

</Dropdown>

---

:::example

Lets say a user wants to swap **`GOV-TOKEN↔USDC`** through an aggregator. For simplicity we assume, **`GOV-TOKEN↔USDT`** exchange is done via a uniswap pool, **`USDT↔USDC`** via a Curve pool.

``` mermaid
graph LR
u([USER]) --- p1[(UNISWAP)]
p1 -->|"3. transfer out/in"| p2[(CURVE)]
u -..-> |1. approve and transfer| a([AGGREGATOR])
a ==> |"2. exchange"| p1
a -.-|"4. exchange_received"| p2
p2 --> |5. transfer dy out| u
linkStyle 0 stroke-width:0, fill:none;
```


:::

1. User gives approval the `AGGREGATOR`, which then transfers tokens into the aggregator contract
2. Aggregator exchanges `GOV-TOKEN` for `USDT` using Uniswap
3. Transfers the `USDT` directly from Uniswap into the Curve pool
4. Perform a swap on the Curve pool (`USDT↔USDC`) via **`exchange_received`**
5. Transfer `USDC` to the user


:::info

This method saves aggregators one redundant ERC-20 transfer and eliminates the need to grant approval to a curve pool. Without this function, the aggregator would have to conduct an additional transaction, transferring USDT from the Uniswap pool to their aggregator contract after the exchange, and then sending it to the Curve pool for another exchange (USDT↔USDC).
However, with this method in place, the aggregator can transfer the output tokens directly into the next pool and perform an exchange.


:::
