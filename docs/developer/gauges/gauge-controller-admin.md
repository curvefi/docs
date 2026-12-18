# GaugeControllerAdmin

The `GaugeControllerAdmin` is the `admin` of the [`GaugeController`](./gauge-controller.md). Every admin action on the `GaugeController` (adding gauges, adding gauge types, changing type or gauge weights, transferring ownership) goes through this contract.

The contract has two fixed roles, both set at deployment and immutable:

- **`dao`**: the Curve DAO's Ownership Agent. It can add gauges with any type and weight, forward any other admin call to the `GaugeController` through [`execute`](#execute), grant or revoke adders, and hand `GaugeController` ownership to a new address.
- **Adders**: addresses the `dao` has granted through [`grant`](#grant). An adder can only call [`add_gauge`](#add_gauge). The [`CurveGaugeLister`](./listing/gauge-lister.md) is granted as an adder, which is how paid gauge listings reach the `GaugeController`.

The contract holds no funds: nothing is payable, and every call it makes goes to the `GaugeController` with zero value.

:::solidity[`GaugeControllerAdmin.sol`]

The source code for the `GaugeControllerAdmin.sol` contract can be found on [Etherscan](https://etherscan.io/address/0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8#code). The contract is written in [Solidity](https://soliditylang.org/) version `0.8.30`.

The contract is deployed on :logos-ethereum: Ethereum at [`0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8`](https://etherscan.io/address/0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8).

<ContractABI>

```json
[{"inputs":[{"internalType":"address","name":"controller_","type":"address"},{"internalType":"address","name":"dao_","type":"address"}],"stateMutability":"nonpayable","type":"constructor"},{"inputs":[{"internalType":"address","name":"adder","type":"address"}],"name":"InvalidAdder","type":"error"},{"inputs":[{"internalType":"address","name":"controller","type":"address"}],"name":"InvalidController","type":"error"},{"inputs":[{"internalType":"address","name":"dao","type":"address"}],"name":"InvalidDao","type":"error"},{"inputs":[],"name":"InvalidOwnershipCalldata","type":"error"},{"inputs":[{"internalType":"address","name":"successor","type":"address"}],"name":"InvalidSuccessor","type":"error"},{"inputs":[{"internalType":"address","name":"target","type":"address"}],"name":"NoCode","type":"error"},{"inputs":[],"name":"NoPendingTransfer","type":"error"},{"inputs":[{"internalType":"address","name":"caller","type":"address"}],"name":"NotAdder","type":"error"},{"inputs":[{"internalType":"address","name":"caller","type":"address"}],"name":"NotDao","type":"error"},{"inputs":[{"internalType":"address","name":"expected","type":"address"},{"internalType":"address","name":"actual","type":"address"}],"name":"PendingAdminMismatch","type":"error"},{"inputs":[],"name":"Retired","type":"error"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"adder","type":"address"},{"indexed":false,"internalType":"bool","name":"enabled","type":"bool"}],"name":"AdderSet","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"successor","type":"address"}],"name":"ControllerTransferApplied","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"successor","type":"address"}],"name":"ControllerTransferCommitted","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"bytes4","name":"selector","type":"bytes4"},{"indexed":false,"internalType":"bytes32","name":"calldataHash","type":"bytes32"},{"indexed":false,"internalType":"bytes32","name":"returndataHash","type":"bytes32"}],"name":"Executed","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"caller","type":"address"},{"indexed":true,"internalType":"address","name":"gauge","type":"address"},{"indexed":false,"internalType":"int128","name":"gaugeType","type":"int128"},{"indexed":false,"internalType":"uint256","name":"weight","type":"uint256"}],"name":"GaugeAdded","type":"event"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"},{"internalType":"int128","name":"gaugeType","type":"int128"},{"internalType":"uint256","name":"weight","type":"uint256"}],"name":"add_gauge","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[],"name":"apply_transfer_ownership","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"successor","type":"address"}],"name":"commit_transfer_ownership","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[],"name":"controller","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"dao","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"bytes","name":"data","type":"bytes"}],"name":"execute","outputs":[{"internalType":"bytes","name":"result","type":"bytes"}],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"gauge_types","outputs":[{"internalType":"int128","name":"","type":"int128"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"address","name":"adder","type":"address"},{"internalType":"bool","name":"enabled","type":"bool"}],"name":"grant","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"","type":"address"}],"name":"isAdder","outputs":[{"internalType":"bool","name":"","type":"bool"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"n_gauge_types","outputs":[{"internalType":"int128","name":"","type":"int128"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"pendingControllerAdmin","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"retired","outputs":[{"internalType":"bool","name":"","type":"bool"}],"stateMutability":"view","type":"function"}]
```

</ContractABI>

:::

---

## Adding Gauges

### `add_gauge`
::::description[`GaugeControllerAdmin.add_gauge(gauge: address, gaugeType: int128, weight: uint256)`]

:::guard[Guarded Method]
This function can only be called by the `dao` or by an address that the `dao` has granted as an adder. After a [`retired`](#retired) handback, only the `dao` can call it.
:::

Adds `gauge` to the `GaugeController` with gauge type `gaugeType` and initial weight `weight`. The arguments are passed to [`GaugeController.add_gauge`](./gauge-controller.md#add_gauge) unchanged: the router adds no checks on type, weight or the gauge itself, so the `GaugeController`'s own rules apply (the type must exist and the gauge must not already be added).

The call only succeeds while this contract is the `admin` of the `GaugeController`. Otherwise the `GaugeController` reverts and the revert is passed back to the caller.

This is the function the Curve DAO uses to add a gauge in an Ownership vote.

| Input       | Type      | Description                   |
| ----------- | --------- | ----------------------------- |
| `gauge`     | `address` | Gauge to add.                 |
| `gaugeType` | `int128`  | Gauge type in the `GaugeController`. |
| `weight`    | `uint256` | Initial gauge weight.         |

Emits: `GaugeAdded` event (and `NewGauge` on the `GaugeController`).

<SourceCode>

```solidity
event GaugeAdded(address indexed caller, address indexed gauge, int128 gaugeType, uint256 weight);

modifier onlyDaoOrAdder() {
    if (msg.sender != dao) {
        if (!isAdder[msg.sender]) revert NotAdder(msg.sender);
        if (retired) revert Retired();
    }
    _;
}

function add_gauge(address gauge, int128 gaugeType, uint256 weight) external onlyDaoOrAdder {
    ICanonicalController(controller).add_gauge(gauge, gaugeType, weight);
    emit GaugeAdded(msg.sender, gauge, gaugeType, weight);
}
```

</SourceCode>

<Example>

This example adds a gauge with gauge type `0` and an initial weight of `0` as part of an Ownership vote, using [`curve-voting-lib`](../curve-dao/governance/voting-library.md):

```python
from voting import vote, OWNERSHIP

router = boa.from_etherscan("0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8", name="GaugeControllerAdmin")

with vote(OWNERSHIP, "[gauge] Add gauge for ..."):
    router.add_gauge("0xGauge...", 0, 0)
```

</Example>

::::

### `gauge_types`
::::description[`GaugeControllerAdmin.gauge_types(gauge: address) -> int128: view`]

Returns the gauge type of `gauge`, read from [`GaugeController.gauge_types`](./gauge-controller.md#gauge_types). Like the `GaugeController`, it reverts if the gauge has not been added.

| Input   | Type      | Description       |
| ------- | --------- | ----------------- |
| `gauge` | `address` | Gauge to look up. |

Returns: gauge type (`int128`).

<SourceCode>

```solidity
function gauge_types(address gauge) external view returns (int128) {
    return ICanonicalController(controller).gauge_types(gauge);
}
```

</SourceCode>

<Example>

<ContractCall
  address="0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8"
  abi={["function gauge_types(address) view returns (int128)"]}
  method="gauge_types"
  args={["0xbfcf63294ad7105dea65aa58f8ae5be2d9d0952a"]}
  labels={["gauge"]}
  contractName="GaugeControllerAdmin"
/>

</Example>

::::

### `n_gauge_types`
::::description[`GaugeControllerAdmin.n_gauge_types() -> int128: view`]

Returns the number of gauge types, read from [`GaugeController.n_gauge_types`](./gauge-controller.md#n_gauge_types).

Returns: number of gauge types (`int128`).

<SourceCode>

```solidity
function n_gauge_types() external view returns (int128) {
    return ICanonicalController(controller).n_gauge_types();
}
```

</SourceCode>

<Example>

<ContractCall
  address="0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8"
  abi={["function n_gauge_types() view returns (int128)"]}
  method="n_gauge_types"
  contractName="GaugeControllerAdmin"
/>

</Example>

::::

---

## Adders

### `grant`
::::description[`GaugeControllerAdmin.grant(adder: address, enabled: bool)`]

:::guard[Guarded Method]
This function can only be called by the `dao`.
:::

Grants (`enabled = true`) or revokes (`enabled = false`) the right to call [`add_gauge`](#add_gauge) for `adder`. A grant allows `add_gauge` with any gauge type and weight; any further limits are up to the adder contract itself.

The zero address, this contract, the `GaugeController` and the `dao` cannot be granted or revoked. After a [`retired`](#retired) handback, new grants revert with `Retired()`, while revoking still works.

| Input     | Type      | Description                                  |
| --------- | --------- | -------------------------------------------- |
| `adder`   | `address` | Address to grant or revoke.                  |
| `enabled` | `bool`    | `true` to grant, `false` to revoke.          |

Emits: `AdderSet` event.

<SourceCode>

```solidity
event AdderSet(address indexed adder, bool enabled);

modifier onlyDao() {
    if (msg.sender != dao) revert NotDao(msg.sender);
    _;
}

function grant(address adder, bool enabled) external onlyDao {
    if (enabled && retired) revert Retired();
    if (adder == address(0) || adder == address(this) || adder == controller || adder == dao) {
        revert InvalidAdder(adder);
    }
    isAdder[adder] = enabled;
    emit AdderSet(adder, enabled);
}
```

</SourceCode>

<Example>

```shell
>>> GaugeControllerAdmin.grant("0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5", True)
```

</Example>

::::

### `isAdder`
::::description[`GaugeControllerAdmin.isAdder(arg0: address) -> bool: view`]

Returns whether `arg0` is granted as an adder. This is the stored flag: after a [`retired`](#retired) handback, a stored `true` no longer allows `add_gauge`.

| Input  | Type      | Description       |
| ------ | --------- | ----------------- |
| `arg0` | `address` | Address to check. |

Returns: whether the address is granted (`bool`).

<SourceCode>

```solidity
mapping(address => bool) public isAdder;
```

</SourceCode>

<Example>

<ContractCall
  address="0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8"
  abi={["function isAdder(address) view returns (bool)"]}
  method="isAdder"
  args={["0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"]}
  labels={["arg0"]}
  contractName="GaugeControllerAdmin"
/>

</Example>

::::

---

## Other Admin Calls

### `execute`
::::description[`GaugeControllerAdmin.execute(data: bytes) -> bytes`]

:::guard[Guarded Method]
This function can only be called by the `dao`.
:::

Calls the `GaugeController` with the calldata `data` and returns its return data. The target is always the `GaugeController`; the function takes no target address and sends no value. The DAO uses it for every admin function other than `add_gauge`, for example `add_type`, `change_type_weight` and `change_gauge_weight`.

Calldata for `commit_transfer_ownership` and `apply_transfer_ownership` is not forwarded as is: it runs the same checks as [`commit_transfer_ownership`](#commit_transfer_ownership) and [`apply_transfer_ownership`](#apply_transfer_ownership) on this contract, and must be encoded exactly (36 bytes for commit, 4 bytes for apply), otherwise it reverts with `InvalidOwnershipCalldata()`. Any other call that reverts in the `GaugeController` reverts with the same data.

| Input  | Type    | Description                         |
| ------ | ------- | ----------------------------------- |
| `data` | `bytes` | Calldata to send to the `GaugeController`. |

Returns: return data of the call (`bytes`).

Emits: `Executed` event.

<SourceCode>

```solidity
event Executed(bytes4 indexed selector, bytes32 calldataHash, bytes32 returndataHash);

function execute(bytes calldata data) external onlyDao returns (bytes memory result) {
    bytes4 selector = data.length >= 4 ? bytes4(data[:4]) : bytes4(0);
    if (selector == ICanonicalController.commit_transfer_ownership.selector) {
        if (data.length != 36) revert InvalidOwnershipCalldata();
        uint256 word = abi.decode(data[4:], (uint256));
        if (word > type(uint160).max) revert InvalidOwnershipCalldata();
        _commit(address(uint160(word)));
        result = "";
    } else if (selector == ICanonicalController.apply_transfer_ownership.selector) {
        if (data.length != 4) revert InvalidOwnershipCalldata();
        _apply();
        result = "";
    } else {
        bool ok;
        (ok, result) = controller.call(data);
        if (!ok) {
            assembly ("memory-safe") {
                revert(add(result, 32), mload(result))
            }
        }
    }
    emit Executed(selector, keccak256(data), keccak256(result));
}
```

</SourceCode>

<Example>

This example changes the weight of a gauge type in an Ownership vote:

```python
from voting import vote, OWNERSHIP

router = boa.from_etherscan("0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8", name="GaugeControllerAdmin")
gauge_controller = boa.from_etherscan("0x2F50D538606Fa9EDD2B11E2446BEb18C9D5846bB", name="GaugeController")

with vote(OWNERSHIP, "[gauge] Change type weight"):
    router.execute(gauge_controller.change_type_weight.prepare_calldata(0, 10**18))
```

</Example>

::::

---

## GaugeController Ownership

Ownership of the `GaugeController` is handed to a new address in two steps, both called by the `dao`: [`commit_transfer_ownership`](#commit_transfer_ownership) nominates the new admin and [`apply_transfer_ownership`](#apply_transfer_ownership) completes the transfer. A successful handback sets [`retired`](#retired), which permanently stops adders from adding gauges. The `dao` keeps every function on this contract after a handback, so ownership can be handed on again if this contract becomes the `GaugeController` admin once more.

### `commit_transfer_ownership`
::::description[`GaugeControllerAdmin.commit_transfer_ownership(successor: address)`]

:::guard[Guarded Method]
This function can only be called by the `dao`.
:::

Nominates `successor` as the next `admin` of the `GaugeController` by calling `GaugeController.commit_transfer_ownership`, and stores it as [`pendingControllerAdmin`](#pendingcontrolleradmin). The zero address, this contract and the `GaugeController` cannot be nominated. There is no way to cancel a nomination other than nominating a different address.

| Input       | Type      | Description                          |
| ----------- | --------- | ------------------------------------ |
| `successor` | `address` | New `admin` of the `GaugeController`. |

Emits: `ControllerTransferCommitted` event (and `CommitOwnership` on the `GaugeController`).

<SourceCode>

```solidity
event ControllerTransferCommitted(address indexed successor);

function commit_transfer_ownership(address successor) external onlyDao {
    _commit(successor);
}

function _commit(address successor) private {
    if (successor == address(0) || successor == address(this) || successor == controller) {
        revert InvalidSuccessor(successor);
    }
    ICanonicalController(controller).commit_transfer_ownership(successor);
    pendingControllerAdmin = successor;
    emit ControllerTransferCommitted(successor);
}
```

</SourceCode>

<Example>

```shell
>>> GaugeControllerAdmin.commit_transfer_ownership("0x40907540d8a6C65c637785e8f8B742ae6b0b9968")
```

</Example>

::::

### `apply_transfer_ownership`
::::description[`GaugeControllerAdmin.apply_transfer_ownership()`]

:::guard[Guarded Method]
This function can only be called by the `dao`.
:::

Completes the transfer nominated with [`commit_transfer_ownership`](#commit_transfer_ownership) by calling `GaugeController.apply_transfer_ownership`. Reverts with `NoPendingTransfer()` if nothing was nominated through this contract, and with `PendingAdminMismatch` if the `GaugeController`'s `future_admin` differs from [`pendingControllerAdmin`](#pendingcontrolleradmin).

On success, `pendingControllerAdmin` is cleared and [`retired`](#retired) is set to `true`.

Emits: `ControllerTransferApplied` event (and `ApplyOwnership` on the `GaugeController`).

<SourceCode>

```solidity
event ControllerTransferApplied(address indexed successor);

function apply_transfer_ownership() external onlyDao {
    _apply();
}

function _apply() private {
    address successor = pendingControllerAdmin;
    if (successor == address(0)) revert NoPendingTransfer();
    address future = ICanonicalController(controller).future_admin();
    if (future != successor) revert PendingAdminMismatch(successor, future);
    pendingControllerAdmin = address(0);
    retired = true;
    ICanonicalController(controller).apply_transfer_ownership();
    emit ControllerTransferApplied(successor);
}
```

</SourceCode>

<Example>

```shell
>>> GaugeControllerAdmin.apply_transfer_ownership()
```

</Example>

::::

### `pendingControllerAdmin`
::::description[`GaugeControllerAdmin.pendingControllerAdmin() -> address: view`]

Getter for the address nominated with [`commit_transfer_ownership`](#commit_transfer_ownership). Returns the zero address if no transfer is pending.

Returns: nominated admin (`address`).

<SourceCode>

```solidity
address public pendingControllerAdmin;
```

</SourceCode>

<Example>

<ContractCall
  address="0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8"
  abi={["function pendingControllerAdmin() view returns (address)"]}
  method="pendingControllerAdmin"
  contractName="GaugeControllerAdmin"
/>

</Example>

::::

### `retired`
::::description[`GaugeControllerAdmin.retired() -> bool: view`]

Returns whether `GaugeController` ownership has ever been handed on through [`apply_transfer_ownership`](#apply_transfer_ownership). Once `true`, it stays `true`: adders can no longer call `add_gauge` and new grants revert. The `dao` is not affected.

Returns: whether the contract is retired (`bool`).

<SourceCode>

```solidity
bool public retired;
```

</SourceCode>

<Example>

<ContractCall
  address="0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8"
  abi={["function retired() view returns (bool)"]}
  method="retired"
  contractName="GaugeControllerAdmin"
/>

</Example>

::::

---

## Other Methods

### `controller`
::::description[`GaugeControllerAdmin.controller() -> address: view`]

Getter for the `GaugeController`. Set at deployment and immutable.

Returns: `GaugeController` (`address`).

<SourceCode>

```solidity
address public immutable controller;
```

</SourceCode>

<Example>

<ContractCall
  address="0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8"
  abi={["function controller() view returns (address)"]}
  method="controller"
  contractName="GaugeControllerAdmin"
/>

</Example>

::::

### `dao`
::::description[`GaugeControllerAdmin.dao() -> address: view`]

Getter for the `dao`, the Curve DAO's Ownership Agent. Set at deployment and immutable.

Returns: `dao` (`address`).

<SourceCode>

```solidity
address public immutable dao;
```

</SourceCode>

<Example>

<ContractCall
  address="0x81Bce669b6c72A46A9EEE42525eF7D1B32BEF6F8"
  abi={["function dao() view returns (address)"]}
  method="dao"
  contractName="GaugeControllerAdmin"
/>

</Example>

::::
