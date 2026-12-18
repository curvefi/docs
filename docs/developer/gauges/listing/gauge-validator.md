# GaugeValidator

The `GaugeValidator` decides which gauges can be listed through the [`CurveGaugeLister`](./gauge-lister.md) without a DAO vote. [`validateGauge`](#validategauge) returns `true` only for a gauge that was deployed by a trusted Curve factory and that the factory itself confirms.

Validation does not trust anything the gauge reports about itself. The validator reads the gauge's `factory()`, looks up that factory's policy, and calls the policy's validation module, which checks the gauge against the factory's own records (for example `factory.get_gauge(lp_token) == gauge`). A contract that only claims to come from a trusted factory fails this check, because the factory never recorded it.

The contract also offers read-only helpers that check the gauges in open DAO votes, through a separate proposal module.

:::warning
A gauge in the `GaugeController` can mint CRV through the [`Minter`](../minter.md), which trusts the amounts the gauge reports. Whoever can change a factory policy here, or change the code a trusted factory deploys, therefore decides which contracts can be added to the `GaugeController` for the listing fee. Policies can be changed by the `owner` and by every address in [`managers`](#managers).
:::

:::solidity[`GaugeValidator.sol`]

The source code for the `GaugeValidator.sol` contract can be found on [Etherscan](https://etherscan.io/address/0x888888c34a46d0b2A34e9204e5273208E670e784#code). The contract is written in [Solidity](https://soliditylang.org/) version `0.8.28`.

The contract is deployed on :logos-ethereum: Ethereum at [`0x888888c34a46d0b2A34e9204e5273208E670e784`](https://etherscan.io/address/0x888888c34a46d0b2A34e9204e5273208E670e784).

<ContractABI>

```json
[{"inputs":[{"internalType":"address","name":"owner_","type":"address"},{"internalType":"address","name":"initialManager_","type":"address"},{"internalType":"address","name":"proposalModule_","type":"address"},{"components":[{"internalType":"address","name":"factory","type":"address"},{"internalType":"address","name":"module","type":"address"},{"internalType":"uint8","name":"methodId","type":"uint8"}],"internalType":"struct GaugeValidator.FactoryBinding[]","name":"initialBindings","type":"tuple[]"}],"stateMutability":"nonpayable","type":"constructor"},{"inputs":[],"name":"InvalidPolicy","type":"error"},{"inputs":[{"internalType":"address","name":"target","type":"address"}],"name":"MissingCode","type":"error"},{"inputs":[{"internalType":"address","name":"caller","type":"address"}],"name":"NotOwner","type":"error"},{"inputs":[{"internalType":"address","name":"caller","type":"address"}],"name":"NotOwnerOrManager","type":"error"},{"inputs":[],"name":"ProposalModuleUnavailable","type":"error"},{"inputs":[],"name":"ZeroAddress","type":"error"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"factory","type":"address"},{"indexed":true,"internalType":"address","name":"module","type":"address"},{"indexed":false,"internalType":"uint8","name":"methodId","type":"uint8"}],"name":"FactoryPolicySet","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"manager","type":"address"},{"indexed":false,"internalType":"bool","name":"enabled","type":"bool"}],"name":"ManagerSet","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"previousOwner","type":"address"},{"indexed":true,"internalType":"address","name":"newOwner","type":"address"}],"name":"OwnershipTransferred","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"module","type":"address"}],"name":"ProposalModuleSet","type":"event"},{"inputs":[],"name":"FACTORY_READ_GAS","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"MODULE_CALL_GAS","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"uint256","name":"proposalId","type":"uint256"}],"name":"analyzeProposalGauges","outputs":[{"internalType":"bool","name":"allValid","type":"bool"},{"components":[{"internalType":"address","name":"gauge","type":"address"},{"internalType":"bool","name":"valid","type":"bool"}],"internalType":"struct IProposalValidationModule.GaugeResult[]","name":"results","type":"tuple[]"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"getActiveProposals","outputs":[{"internalType":"uint256[]","name":"proposalIds","type":"uint256[]"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"address","name":"manager","type":"address"}],"name":"managers","outputs":[{"internalType":"bool","name":"enabled","type":"bool"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"owner","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"address","name":"factory","type":"address"}],"name":"policyForFactory","outputs":[{"internalType":"address","name":"module","type":"address"},{"internalType":"uint8","name":"methodId","type":"uint8"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"proposalModule","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"address","name":"factory","type":"address"},{"internalType":"address","name":"module","type":"address"},{"internalType":"uint8","name":"methodId","type":"uint8"}],"name":"setFactoryPolicy","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"manager","type":"address"},{"internalType":"bool","name":"enabled","type":"bool"}],"name":"setManager","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"module","type":"address"}],"name":"setProposalModule","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"validateGauge","outputs":[{"internalType":"bool","name":"","type":"bool"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"uint256","name":"proposalId","type":"uint256"}],"name":"validateProposalGauges","outputs":[{"internalType":"bool","name":"","type":"bool"}],"stateMutability":"view","type":"function"}]
```

</ContractABI>

:::

---

## Trusted Factories

Each trusted factory has a policy: a validation module and a method ID that tells the module how to check gauges from that factory. All factories currently use the [`GaugeValidationModuleV1`](#validation-module) at [`0x999902533033Cc63c8128C501e307477932B742E`](https://etherscan.io/address/0x999902533033Cc63c8128C501e307477932B742E#code).

| Factory | Address | Method |
| ------- | ------- | ------ |
| Stableswap-NG Factory | [`0x6A8cbed756804B16E05E741eDaBd5cB544AE21bf`](https://etherscan.io/address/0x6A8cbed756804B16E05E741eDaBd5cB544AE21bf) | `1` (`DIRECT_LP`) |
| crvUSD Stableswap Factory | [`0x4F8846Ae9380B90d2E71D5e3D042dff3E7ebb40d`](https://etherscan.io/address/0x4F8846Ae9380B90d2E71D5e3D042dff3E7ebb40d) | `1` (`DIRECT_LP`) |
| Twocrypto-NG Factory | [`0x98EE851a00abeE0d95D08cF4CA2BdCE32aeaAF7F`](https://etherscan.io/address/0x98EE851a00abeE0d95D08cF4CA2BdCE32aeaAF7F) | `2` (`DIRECT_OR_POOL_LP`) |
| Two Crypto Factory | [`0xF18056Bbd320E96A48e3Fbf8bC061322531aac99`](https://etherscan.io/address/0xF18056Bbd320E96A48e3Fbf8bC061322531aac99) | `2` (`DIRECT_OR_POOL_LP`) |
| Metapool Factory | [`0xB9fC157394Af804a3578134A6585C0dc9cc990d4`](https://etherscan.io/address/0xB9fC157394Af804a3578134A6585C0dc9cc990d4) | `2` (`DIRECT_OR_POOL_LP`) |
| Tricrypto-NG Factory | [`0x0c0e5f2fF0ff18a3be9b835635039256dC4B4963`](https://etherscan.io/address/0x0c0e5f2fF0ff18a3be9b835635039256dC4B4963) | `2` (`DIRECT_OR_POOL_LP`) |
| Llamalend OneWay Lending Factory | [`0xeA6876DDE9e3467564acBeE1Ed5bac88783205E0`](https://etherscan.io/address/0xeA6876DDE9e3467564acBeE1Ed5bac88783205E0) | `3` (`VAULT`) |
| Root Liquidity Gauge Factory | [`0xabC000d88f23Bb45525E447528DBF656A9D55bf5`](https://etherscan.io/address/0xabC000d88f23Bb45525E447528DBF656A9D55bf5) | `4` (`FACTORY_IS_VALID_GAUGE`) |
| Root Liquidity Gauge Factory 2 | [`0xeF672bD94913CB6f1d2812a6e18c1fFdEd8eFf5c`](https://etherscan.io/address/0xeF672bD94913CB6f1d2812a6e18c1fFdEd8eFf5c) | `4` (`FACTORY_IS_VALID_GAUGE`) |
| [RootGaugeFactory](../xchain-gauges/root-gauge-factory.md) | [`0x306A45a1478A000dC701A6e1f7a569afb8D9DCD6`](https://etherscan.io/address/0x306A45a1478A000dC701A6e1f7a569afb8D9DCD6) | `4` (`FACTORY_IS_VALID_GAUGE`) |
| [GaugeFactory](../gauges/gauge-factory.md) | [`0x64e1a69732fAC63F6790b3d8a34C5D713cC623E6`](https://etherscan.io/address/0x64e1a69732fAC63F6790b3d8a34C5D713cC623E6) | `4` (`FACTORY_IS_VALID_GAUGE`) |
| [CurveLMCallbackFactory](../../llamalend-v2/lm-callback-factory.md) | [`0x916E2B5E3Df268Ce2348265d2AAD4BB9f2B3dFA0`](https://etherscan.io/address/0x916E2B5E3Df268Ce2348265d2AAD4BB9f2B3dFA0) | `4` (`FACTORY_IS_VALID_GAUGE`) |

The current policy of any factory can be read with [`policyForFactory`](#policyforfactory).

---

## Validating Gauges

### `validateGauge`
::::description[`GaugeValidator.validateGauge(gauge: address) -> bool: view`]

Returns `true` if `gauge` belongs to a trusted factory and passes that factory's policy. Returns `false` (and never reverts) if:

- `gauge` is the zero address or has no code;
- `gauge.factory()` fails, does not return exactly one address, or returns the zero address;
- the factory has no policy;
- the module call fails, does not return exactly 32 bytes, returns a value above `1`, or returns `false`.

The `factory()` read is limited to `FACTORY_READ_GAS` (30,000) gas and the module call to `MODULE_CALL_GAS` (2,000,000) gas.

| Input   | Type      | Description        |
| ------- | --------- | ------------------ |
| `gauge` | `address` | Gauge to validate. |

Returns: whether the gauge is valid (`bool`).

<SourceCode>

```solidity
function validateGauge(address gauge) external view returns (bool) {
    if (gauge == address(0) || gauge.code.length == 0) return false;

    (bool success, address factory) = _readAddress(gauge, ICurve.factory.selector);
    if (!success || factory == address(0)) return false;

    FactoryPolicy memory policy = policyForFactory[factory];
    if (policy.module == address(0)) return false;

    (bool moduleCall, bool valid) = _callModule(policy.module, gauge, factory, policy.methodId);
    return moduleCall && valid;
}

function _readAddress(address target, bytes4 selector) private view returns (bool success, address value) {
    uint256 word;
    uint256 returnSize;

    assembly ("memory-safe") {
        mstore(0x00, selector)
        success := staticcall(FACTORY_READ_GAS, target, 0x00, 0x04, 0x00, 0x20)
        returnSize := returndatasize()
        word := mload(0x00)
    }

    if (!success || returnSize != 32 || word >> 160 != 0) return (false, address(0));

    value = address(uint160(word));
}

function _callModule(address module, address gauge, address factory, uint8 methodId)
    private
    view
    returns (bool success, bool valid)
{
    bytes4 selector = IGaugeValidationModule.validateGauge.selector;
    uint256 word;
    uint256 returnSize;

    assembly ("memory-safe") {
        let pointer := mload(0x40)
        mstore(pointer, selector)
        mstore(add(pointer, 0x04), and(gauge, 0xffffffffffffffffffffffffffffffffffffffff))
        mstore(add(pointer, 0x24), and(factory, 0xffffffffffffffffffffffffffffffffffffffff))
        mstore(add(pointer, 0x44), methodId)
        success := staticcall(MODULE_CALL_GAS, module, pointer, 0x64, pointer, 0x20)
        returnSize := returndatasize()
        word := mload(pointer)
    }

    if (!success || returnSize != 32 || word > 1) return (false, false);
    valid = word == 1;
}
```

</SourceCode>

<Example>

<ContractCall
  address="0x888888c34a46d0b2A34e9204e5273208E670e784"
  abi={["function validateGauge(address) view returns (bool)"]}
  method="validateGauge"
  args={["0x33c762ba96b6b0b5b0cf1f34505ecef76b1735e9"]}
  labels={["gauge"]}
  contractName="GaugeValidator"
/>

</Example>

::::

### `policyForFactory`
::::description[`GaugeValidator.policyForFactory(factory: address) -> (address, uint8): view`]

Getter for the policy of `factory`: the validation module and the method ID passed to it. A zero module means the factory is not trusted.

| Input     | Type      | Description        |
| --------- | --------- | ------------------ |
| `factory` | `address` | Factory to look up. |

Returns: validation module (`address`) and method ID (`uint8`).

<SourceCode>

```solidity
struct FactoryPolicy {
    address module;
    uint8 methodId;
}

mapping(address factory => FactoryPolicy policy) public policyForFactory;
```

</SourceCode>

<Example>

<ContractCall
  address="0x888888c34a46d0b2A34e9204e5273208E670e784"
  abi={["function policyForFactory(address) view returns (address module, uint8 methodId)"]}
  method="policyForFactory"
  args={["0x6A8cbed756804B16E05E741eDaBd5cB544AE21bf"]}
  labels={["factory"]}
  contractName="GaugeValidator"
/>

</Example>

::::

### `setFactoryPolicy`
::::description[`GaugeValidator.setFactoryPolicy(factory: address, module: address, methodId: uint8)`]

:::guard[Guarded Method]
This function can be called by the `owner` of the contract, which is the Curve DAO, and by every address in [`managers`](#managers).
:::

Sets the policy of `factory`. Passing the zero address as `module` (with `methodId = 0`) removes the factory's trust. Otherwise `methodId` must be non-zero, and both `factory` and `module` must have code. The change takes effect immediately for all future validations; gauges that were already listed are not affected.

| Input      | Type      | Description |
| ---------- | --------- | ----------- |
| `factory`  | `address` | Factory to set the policy for. |
| `module`   | `address` | Validation module; zero to remove trust. |
| `methodId` | `uint8`   | Method ID passed to the module; `0` when removing trust. |

Emits: `FactoryPolicySet` event.

<SourceCode>

```solidity
event FactoryPolicySet(address indexed factory, address indexed module, uint8 methodId);

modifier onlyOwnerOrManager() {
    if (msg.sender != owner && !managers[msg.sender]) revert NotOwnerOrManager(msg.sender);
    _;
}

function setFactoryPolicy(address factory, address module, uint8 methodId) external onlyOwnerOrManager {
    _setFactoryPolicy(factory, module, methodId);
}

function _setFactoryPolicy(address factory, address module, uint8 methodId) private {
    if (factory == address(0)) revert ZeroAddress();
    if (module == address(0)) {
        if (methodId != 0) revert InvalidPolicy();
        delete policyForFactory[factory];
    } else {
        if (methodId == 0) revert InvalidPolicy();
        _requireCode(factory);
        _requireCode(module);
        policyForFactory[factory] = FactoryPolicy({module: module, methodId: methodId});
    }

    emit FactoryPolicySet(factory, module, methodId);
}
```

</SourceCode>

<Example>

```shell
>>> GaugeValidator.setFactoryPolicy("0xFactory...", "0x999902533033Cc63c8128C501e307477932B742E", 1)
```

</Example>

::::

### `FACTORY_READ_GAS`
::::description[`GaugeValidator.FACTORY_READ_GAS() -> uint256: view`]

Getter for the gas limit of the `gauge.factory()` read: `30000`.

Returns: gas limit (`uint256`).

<SourceCode>

```solidity
uint256 public constant FACTORY_READ_GAS = 30_000;
```

</SourceCode>

<Example>

<ContractCall
  address="0x888888c34a46d0b2A34e9204e5273208E670e784"
  abi={["function FACTORY_READ_GAS() view returns (uint256)"]}
  method="FACTORY_READ_GAS"
  contractName="GaugeValidator"
/>

</Example>

::::

### `MODULE_CALL_GAS`
::::description[`GaugeValidator.MODULE_CALL_GAS() -> uint256: view`]

Getter for the gas limit of the module call: `2000000`.

Returns: gas limit (`uint256`).

<SourceCode>

```solidity
uint256 public constant MODULE_CALL_GAS = 2_000_000;
```

</SourceCode>

<Example>

<ContractCall
  address="0x888888c34a46d0b2A34e9204e5273208E670e784"
  abi={["function MODULE_CALL_GAS() view returns (uint256)"]}
  method="MODULE_CALL_GAS"
  contractName="GaugeValidator"
/>

</Example>

::::

---

## Validation Module

`GaugeValidationModuleV1` at [`0x999902533033Cc63c8128C501e307477932B742E`](https://etherscan.io/address/0x999902533033Cc63c8128C501e307477932B742E#code) holds the checks for each method ID. It has no state, no owner and cannot be changed. Each check asks the factory to confirm the gauge:

| Method | ID | Check |
| ------ | -- | ----- |
| `DIRECT_LP` | `1` | `factory.get_gauge(gauge.lp_token()) == gauge` |
| `DIRECT_OR_POOL_LP` | `2` | Same as `DIRECT_LP`. If the factory returns the zero address for the LP token, `factory.get_gauge(lp_token.minter()) == gauge` instead, for factories that index gauges by pool. |
| `VAULT` | `3` | `factory.gauge_for_vault(gauge.lp_token()) == gauge`; for lending vault gauges, `lp_token` is the vault. |
| `FACTORY_IS_VALID_GAUGE` | `4` | `factory.is_valid_gauge(gauge) == true` |

Every external read is limited to `DEPENDENCY_CALL_GAS` (30,000) gas, and any failed or malformed read makes the check return `false`.

### `validateGauge` (module)
::::description[`GaugeValidationModuleV1.validateGauge(gauge: address, factory: address, methodId: uint8) -> bool: view`]

Returns whether `gauge` passes the check `methodId` against `factory`. Returns `false` for an unknown method ID, the zero address or a gauge without code.

| Input      | Type      | Description |
| ---------- | --------- | ----------- |
| `gauge`    | `address` | Gauge to check. |
| `factory`  | `address` | Factory the gauge claims to come from. |
| `methodId` | `uint8`   | Check to run (`1` to `4`). |

Returns: whether the gauge passes (`bool`).

<SourceCode>

```solidity
function validateGauge(address gauge, address factory, uint8 methodId) external view returns (bool) {
    if (gauge == address(0) || gauge.code.length == 0 || factory == address(0)) return false;

    if (methodId == DIRECT_LP) return _directLp(gauge, factory);
    if (methodId == DIRECT_OR_POOL_LP) return _directOrPoolLp(gauge, factory);
    if (methodId == VAULT) return _vault(gauge, factory);
    if (methodId == FACTORY_IS_VALID_GAUGE) return _factoryAttestation(gauge, factory);

    return false;
}

function _directLp(address gauge, address factory) private view returns (bool) {
    (bool success, address lpToken) = _readAddress(gauge, ICurve.lp_token.selector);
    if (!success || lpToken == address(0)) return false;

    address reverseGauge;
    (success, reverseGauge) = _readAddress(factory, ICurve.get_gauge.selector, lpToken);
    return success && reverseGauge == gauge;
}

function _directOrPoolLp(address gauge, address factory) private view returns (bool) {
    (bool success, address lpToken) = _readAddress(gauge, ICurve.lp_token.selector);
    if (!success || lpToken == address(0)) return false;

    address reverseGauge;
    (success, reverseGauge) = _readAddress(factory, ICurve.get_gauge.selector, lpToken);
    if (!success) return false;
    if (reverseGauge != address(0)) return reverseGauge == gauge;

    address pool;
    (success, pool) = _readAddress(lpToken, ICurve.minter.selector);
    if (!success || pool == address(0)) return false;

    (success, reverseGauge) = _readAddress(factory, ICurve.get_gauge.selector, pool);
    return success && reverseGauge == gauge;
}

function _vault(address gauge, address factory) private view returns (bool) {
    (bool success, address vault) = _readAddress(gauge, ICurve.lp_token.selector);
    if (!success || vault == address(0)) return false;

    address reverseGauge;
    (success, reverseGauge) = _readAddress(factory, ICurve.gauge_for_vault.selector, vault);
    return success && reverseGauge == gauge;
}

function _factoryAttestation(address gauge, address factory) private view returns (bool) {
    (bool success, bool valid) = _readBool(factory, ICurve.is_valid_gauge.selector, gauge);
    return success && valid;
}
```

</SourceCode>

<Example>

<ContractCall
  address="0x999902533033Cc63c8128C501e307477932B742E"
  abi={["function validateGauge(address,address,uint8) view returns (bool)"]}
  method="validateGauge"
  args={["0x33c762ba96b6b0b5b0cf1f34505ecef76b1735e9", "0x6A8cbed756804B16E05E741eDaBd5cB544AE21bf", "1"]}
  labels={["gauge", "factory", "methodId"]}
  contractName="GaugeValidationModuleV1"
/>

</Example>

::::

---

## DAO Proposal Checks

These read-only functions check the gauges added by open Curve DAO votes. They are passed to the configured [`proposalModule`](#proposalmodule) and revert with `ProposalModuleUnavailable()` if none is set. They are not used by the `CurveGaugeLister`.

### `getActiveProposals`
::::description[`GaugeValidator.getActiveProposals() -> uint256[]: view`]

Returns the IDs of all open DAO votes, in order.

Returns: vote IDs (`uint256[]`).

<SourceCode>

```solidity
function getActiveProposals() external view returns (uint256[] memory proposalIds) {
    address module = _proposalModule();
    return IProposalValidationModule(module).getActiveProposals();
}
```

</SourceCode>

<Example>

```shell
>>> GaugeValidator.getActiveProposals()
```

</Example>

::::

### `validateProposalGauges`
::::description[`GaugeValidator.validateProposalGauges(proposalId: uint256) -> bool: view`]

Returns whether every gauge added by the DAO vote `proposalId` is a standard gauge that currently passes validation.

| Input        | Type      | Description |
| ------------ | --------- | ----------- |
| `proposalId` | `uint256` | DAO vote ID. |

Returns: whether all gauges are valid (`bool`).

<SourceCode>

```solidity
function validateProposalGauges(uint256 proposalId) external view returns (bool) {
    address module = _proposalModule();
    return IProposalValidationModule(module).validateProposalGauges(proposalId);
}
```

</SourceCode>

<Example>

```shell
>>> GaugeValidator.validateProposalGauges(proposal_id)
```

</Example>

::::

### `analyzeProposalGauges`
::::description[`GaugeValidator.analyzeProposalGauges(proposalId: uint256) -> (bool, GaugeResult[]): view`]

Returns the overall result for the DAO vote `proposalId` and one result per gauge the vote adds, in order. Each `GaugeResult` holds the `gauge` (`address`) and whether it is `valid` (`bool`).

| Input        | Type      | Description |
| ------------ | --------- | ----------- |
| `proposalId` | `uint256` | DAO vote ID. |

Returns: whether all gauges are valid (`bool`) and the per-gauge results (`GaugeResult[]`).

<SourceCode>

```solidity
function analyzeProposalGauges(uint256 proposalId)
    external
    view
    returns (bool allValid, IProposalValidationModule.GaugeResult[] memory results)
{
    address module = _proposalModule();
    return IProposalValidationModule(module).analyzeProposalGauges(proposalId);
}
```

</SourceCode>

<Example>

```shell
>>> GaugeValidator.analyzeProposalGauges(proposal_id)
```

</Example>

::::

### `proposalModule`
::::description[`GaugeValidator.proposalModule() -> address: view`]

Getter for the proposal module used by the proposal checks. The zero address disables them.

Returns: proposal module (`address`).

<SourceCode>

```solidity
address public proposalModule;
```

</SourceCode>

<Example>

<ContractCall
  address="0x888888c34a46d0b2A34e9204e5273208E670e784"
  abi={["function proposalModule() view returns (address)"]}
  method="proposalModule"
  contractName="GaugeValidator"
/>

</Example>

::::

### `setProposalModule`
::::description[`GaugeValidator.setProposalModule(module: address)`]

:::guard[Guarded Method]
This function can only be called by the `owner` of the contract, which is the Curve DAO.
:::

Sets the proposal module. A non-zero `module` must have code; the zero address disables the proposal checks.

| Input    | Type      | Description |
| -------- | --------- | ----------- |
| `module` | `address` | New proposal module; zero to disable. |

Emits: `ProposalModuleSet` event.

<SourceCode>

```solidity
event ProposalModuleSet(address indexed module);

function setProposalModule(address module) external onlyOwner {
    _setProposalModule(module);
}

function _setProposalModule(address module) private {
    if (module != address(0)) _requireCode(module);
    proposalModule = module;
    emit ProposalModuleSet(module);
}
```

</SourceCode>

<Example>

```shell
>>> GaugeValidator.setProposalModule("0xModule...")
```

</Example>

::::

---

## Owner and Managers

The `owner` can appoint and revoke managers, set the proposal module and transfer ownership. Managers can only set factory policies. Changes take effect immediately.

### `owner`
::::description[`GaugeValidator.owner() -> address: view`]

Getter for the owner of the contract.

Returns: owner (`address`).

<SourceCode>

```solidity
address public owner;
```

</SourceCode>

<Example>

<ContractCall
  address="0x888888c34a46d0b2A34e9204e5273208E670e784"
  abi={["function owner() view returns (address)"]}
  method="owner"
  contractName="GaugeValidator"
/>

</Example>

::::

### `managers`
::::description[`GaugeValidator.managers(manager: address) -> bool: view`]

Returns whether `manager` can set factory policies. At deployment, [`0xc0DE00005F21Fa7846BA0EA2E3F2FC4F048a72C9`](https://etherscan.io/address/0xc0DE00005F21Fa7846BA0EA2E3F2FC4F048a72C9) was appointed as the initial manager.

| Input     | Type      | Description       |
| --------- | --------- | ----------------- |
| `manager` | `address` | Address to check. |

Returns: whether the address is a manager (`bool`).

<SourceCode>

```solidity
mapping(address manager => bool enabled) public managers;
```

</SourceCode>

<Example>

<ContractCall
  address="0x888888c34a46d0b2A34e9204e5273208E670e784"
  abi={["function managers(address) view returns (bool)"]}
  method="managers"
  args={["0xc0DE00005F21Fa7846BA0EA2E3F2FC4F048a72C9"]}
  labels={["manager"]}
  contractName="GaugeValidator"
/>

</Example>

::::

### `setManager`
::::description[`GaugeValidator.setManager(manager: address, enabled: bool)`]

:::guard[Guarded Method]
This function can only be called by the `owner` of the contract, which is the Curve DAO.
:::

Appoints (`enabled = true`) or revokes (`enabled = false`) `manager`. Existing factory policies are not affected.

| Input     | Type      | Description                        |
| --------- | --------- | ---------------------------------- |
| `manager` | `address` | Address to appoint or revoke.      |
| `enabled` | `bool`    | `true` to appoint, `false` to revoke. |

Emits: `ManagerSet` event.

<SourceCode>

```solidity
event ManagerSet(address indexed manager, bool enabled);

function setManager(address manager, bool enabled) external onlyOwner {
    if (manager == address(0)) revert ZeroAddress();
    managers[manager] = enabled;
    emit ManagerSet(manager, enabled);
}
```

</SourceCode>

<Example>

```shell
>>> GaugeValidator.setManager("0xc0DE00005F21Fa7846BA0EA2E3F2FC4F048a72C9", False)
```

</Example>

::::

### `transferOwnership`
::::description[`GaugeValidator.transferOwnership(newOwner: address)`]

:::guard[Guarded Method]
This function can only be called by the `owner` of the contract.
:::

Transfers ownership to `newOwner` in a single step. Reverts with `ZeroAddress()` for the zero address.

| Input      | Type      | Description |
| ---------- | --------- | ----------- |
| `newOwner` | `address` | New owner.  |

Emits: `OwnershipTransferred` event.

<SourceCode>

```solidity
event OwnershipTransferred(address indexed previousOwner, address indexed newOwner);

function transferOwnership(address newOwner) external onlyOwner {
    if (newOwner == address(0)) revert ZeroAddress();

    address previousOwner = owner;
    owner = newOwner;
    emit OwnershipTransferred(previousOwner, newOwner);
}
```

</SourceCode>

<Example>

```shell
>>> GaugeValidator.transferOwnership("0xNewOwner...")
```

</Example>

::::
