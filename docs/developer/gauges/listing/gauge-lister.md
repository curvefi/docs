# CurveGaugeLister

The `CurveGaugeLister` lets anyone add a gauge to the [`GaugeController`](../gauge-controller.md) without a DAO vote by paying a fixed listing fee of 10,000 crvUSD. The gauge must pass the [`GaugeValidator`](./gauge-validator.md), which only accepts gauges deployed by approved Curve factories. The lister adds it through the [`GaugeControllerAdmin`](../gauge-controller-admin.md), where it is granted as an adder, with gauge type `0` and an initial weight of `0`.

The fee is not kept by the protocol. The lister holds it in escrow and pays it out as voting incentives for the listed gauge, in four weekly tranches of 2,500 crvUSD, through the [incentive platform adapters](#incentive-platform-adapters). If the gauge is killed before all tranches are paid out, or 12 weeks pass after listing, whatever is left goes to the crvUSD [`FeeDistributor`](../../fees/fee-distributor.md) instead.

The contract is owned by the Curve DAO (Ownership Agent). The owner can pause paid listings, change the incentive platforms used for future listings, and add gauges without a fee through [`listGaugeNoEscrow`](#listgaugenoescrow).

:::solidity[`CurveGaugeLister.sol`]

The source code for the `CurveGaugeLister.sol` contract can be found on [Etherscan](https://etherscan.io/address/0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5#code). The contract is written in [Solidity](https://soliditylang.org/) version `0.8.30`.

The contract is deployed on :logos-ethereum: Ethereum at [`0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5`](https://etherscan.io/address/0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5).

<ContractABI>

```json
[{"inputs":[{"internalType":"address","name":"owner_","type":"address"},{"internalType":"address","name":"crvUSD_","type":"address"},{"internalType":"address","name":"controller_","type":"address"},{"internalType":"address","name":"feeDistributor_","type":"address"},{"components":[{"internalType":"address","name":"votium","type":"address"},{"internalType":"address","name":"voteMarket","type":"address"},{"internalType":"uint16","name":"votiumBps","type":"uint16"}],"internalType":"struct CurveGaugeLister.PlatformConfig","name":"platforms_","type":"tuple"},{"internalType":"address","name":"trustedGaugeValidator_","type":"address"}],"stateMutability":"nonpayable","type":"constructor"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"AlreadyListed","type":"error"},{"inputs":[],"name":"BadGaugeType","type":"error"},{"inputs":[],"name":"BadPlatformConfig","type":"error"},{"inputs":[],"name":"BadTokenDecimals","type":"error"},{"inputs":[],"name":"ConfiscationDeltaMismatch","type":"error"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"ControllerRegistryOccupied","type":"error"},{"inputs":[],"name":"DistributorUnusable","type":"error"},{"inputs":[],"name":"FeeDeltaMismatch","type":"error"},{"inputs":[],"name":"GaugeKilledAtAdmission","type":"error"},{"inputs":[],"name":"ListingsPaused","type":"error"},{"inputs":[],"name":"MembershipFailed","type":"error"},{"inputs":[{"internalType":"address","name":"target","type":"address"}],"name":"NoCode","type":"error"},{"inputs":[],"name":"NotOwner","type":"error"},{"inputs":[],"name":"NotPendingOwner","type":"error"},{"inputs":[{"internalType":"address","name":"platform","type":"address"}],"name":"PlatformDeltaMismatch","type":"error"},{"inputs":[{"internalType":"address","name":"platform","type":"address"}],"name":"PlatformNotReady","type":"error"},{"inputs":[{"internalType":"address","name":"platform","type":"address"}],"name":"PlatformReceiptMissing","type":"error"},{"inputs":[],"name":"Reentrancy","type":"error"},{"inputs":[{"internalType":"address","name":"token","type":"address"}],"name":"SafeTokenBadReturn","type":"error"},{"inputs":[{"internalType":"address","name":"token","type":"address"}],"name":"SafeTokenCallFailed","type":"error"},{"inputs":[{"internalType":"address","name":"token","type":"address"}],"name":"SafeTokenNoCode","type":"error"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"TrustedGaugeCheckFailed","type":"error"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"UnknownGauge","type":"error"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"UntrustedGauge","type":"error"},{"inputs":[],"name":"WrongChain","type":"error"},{"inputs":[],"name":"ZeroOwner","type":"error"},{"inputs":[],"name":"ZeroTarget","type":"error"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"gauge","type":"address"},{"indexed":true,"internalType":"address","name":"feeDistributor","type":"address"},{"indexed":false,"internalType":"uint256","name":"amount","type":"uint256"},{"indexed":false,"internalType":"uint256","name":"receiptWeek","type":"uint256"}],"name":"EscrowConfiscated","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"gauge","type":"address"},{"indexed":true,"internalType":"address","name":"feeDistributor","type":"address"},{"indexed":false,"internalType":"uint256","name":"amount","type":"uint256"},{"indexed":false,"internalType":"uint256","name":"receiptWeek","type":"uint256"}],"name":"EscrowExpired","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"internalType":"bool","name":"success","type":"bool"}],"name":"FeeCheckpointResult","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"gauge","type":"address"},{"indexed":true,"internalType":"address","name":"payer","type":"address"},{"indexed":false,"internalType":"int128","name":"gaugeType","type":"int128"},{"indexed":false,"internalType":"uint256","name":"listedAt","type":"uint256"},{"indexed":false,"internalType":"uint256","name":"listingEpoch","type":"uint256"},{"indexed":false,"internalType":"uint256","name":"expiryAt","type":"uint256"},{"indexed":false,"internalType":"uint256","name":"fee","type":"uint256"},{"indexed":false,"internalType":"bool","name":"daoExempt","type":"bool"}],"name":"GaugeListed","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"owner","type":"address"},{"indexed":true,"internalType":"address","name":"pendingOwner","type":"address"}],"name":"OwnershipTransferStarted","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"previousOwner","type":"address"},{"indexed":true,"internalType":"address","name":"newOwner","type":"address"}],"name":"OwnershipTransferred","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"internalType":"bool","name":"paused","type":"bool"}],"name":"PauseSet","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"internalType":"address","name":"votium","type":"address"},{"indexed":false,"internalType":"address","name":"voteMarket","type":"address"},{"indexed":false,"internalType":"uint16","name":"votiumBps","type":"uint16"}],"name":"PlatformConfigSet","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"gauge","type":"address"},{"indexed":true,"internalType":"address","name":"platform","type":"address"},{"indexed":true,"internalType":"uint256","name":"scheduledEpoch","type":"uint256"},{"indexed":false,"internalType":"uint256","name":"executionEpoch","type":"uint256"},{"indexed":false,"internalType":"uint256","name":"amount","type":"uint256"},{"indexed":false,"internalType":"bytes32","name":"receipt","type":"bytes32"}],"name":"PlatformDeposit","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"internalType":"address","name":"gauge","type":"address"},{"indexed":true,"internalType":"uint256","name":"scheduledEpoch","type":"uint256"},{"indexed":false,"internalType":"uint256","name":"amount","type":"uint256"},{"indexed":false,"internalType":"uint256","name":"remaining","type":"uint256"}],"name":"QuarterReleased","type":"event"},{"inputs":[],"name":"BPS","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"EPOCHS","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"EXPIRY","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"FEE","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"INITIAL_WEIGHT","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"LISTING_GAUGE_TYPE","outputs":[{"internalType":"int128","name":"","type":"int128"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"QUARTER","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"WEEK","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"acceptOwnership","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"checkpoint","outputs":[{"internalType":"uint256","name":"releasedNow","type":"uint256"},{"internalType":"uint256","name":"confiscatedNow","type":"uint256"}],"stateMutability":"nonpayable","type":"function"},{"inputs":[],"name":"checkpointFees","outputs":[{"internalType":"bool","name":"checkpointed","type":"bool"}],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"confiscate","outputs":[{"internalType":"uint256","name":"amount","type":"uint256"}],"stateMutability":"nonpayable","type":"function"},{"inputs":[],"name":"controller","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"crvUSD","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"uint256","name":"timestamp","type":"uint256"}],"name":"epochStart","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"pure","type":"function"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"epochsElapsed","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"feeDistributor","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"getListing","outputs":[{"components":[{"internalType":"address","name":"payer","type":"address"},{"internalType":"int128","name":"gaugeType","type":"int128"},{"internalType":"uint256","name":"listedAt","type":"uint256"},{"internalType":"uint256","name":"listingEpoch","type":"uint256"},{"internalType":"uint256","name":"expiryAt","type":"uint256"},{"internalType":"enum CurveGaugeLister.Status","name":"status","type":"uint8"},{"internalType":"uint8","name":"epochsReleased","type":"uint8"},{"internalType":"uint256","name":"deposited","type":"uint256"},{"internalType":"uint256","name":"remaining","type":"uint256"},{"internalType":"uint256","name":"released","type":"uint256"},{"internalType":"uint256","name":"confiscated","type":"uint256"},{"internalType":"address","name":"votium","type":"address"},{"internalType":"address","name":"voteMarket","type":"address"},{"internalType":"uint16","name":"votiumBps","type":"uint16"}],"internalType":"struct CurveGaugeLister.Listing","name":"","type":"tuple"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"getPlatformConfig","outputs":[{"components":[{"internalType":"address","name":"votium","type":"address"},{"internalType":"address","name":"voteMarket","type":"address"},{"internalType":"uint16","name":"votiumBps","type":"uint16"}],"internalType":"struct CurveGaugeLister.PlatformConfig","name":"","type":"tuple"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"listGauge","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"},{"internalType":"uint256","name":"initialWeight","type":"uint256"}],"name":"listGaugeNoEscrow","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[],"name":"owner","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"paused","outputs":[{"internalType":"bool","name":"","type":"bool"}],"stateMutability":"view","type":"function"},{"inputs":[],"name":"pendingOwner","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"address","name":"gauge","type":"address"}],"name":"releasable","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"bool","name":"paused_","type":"bool"}],"name":"setPaused","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[{"components":[{"internalType":"address","name":"votium","type":"address"},{"internalType":"address","name":"voteMarket","type":"address"},{"internalType":"uint16","name":"votiumBps","type":"uint16"}],"internalType":"struct CurveGaugeLister.PlatformConfig","name":"config","type":"tuple"}],"name":"setPlatformConfig","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[],"name":"totalEscrow","outputs":[{"internalType":"uint256","name":"","type":"uint256"}],"stateMutability":"view","type":"function"},{"inputs":[{"internalType":"address","name":"newOwner","type":"address"}],"name":"transferOwnership","outputs":[],"stateMutability":"nonpayable","type":"function"},{"inputs":[],"name":"trustedGaugeValidator","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"view","type":"function"}]
```

</ContractABI>

:::

---

## How It Works

**Listing.** [`listGauge`](#listgauge) checks the gauge, takes the 10,000 crvUSD fee from the caller and adds the gauge to the `GaugeController` in the same transaction. If any check or the addition fails, the whole call reverts and no fee is taken. Each gauge can only be listed once, and a gauge that is already in the `GaugeController` cannot be listed.

**Paying out incentives.** A listing's schedule starts at the Curve week (Thursday 00:00 UTC) in which it was listed. One tranche of 2,500 crvUSD matures at each of the next four Thursdays. Anyone can call [`checkpoint`](#checkpoint) to pay out all matured tranches; each tranche is split between the Votium and VoteMarket adapters according to the listing's `votiumBps`. A tranche funds incentives from the moment `checkpoint` is called (for Votium, the round active at that time), so a tranche that is paid out late does not fund a past round.

**Forfeiture.** A listing ends early and sends its remaining escrow to the `FeeDistributor` in two cases, both of which anyone can trigger through `checkpoint` or [`confiscate`](#confiscate):

- **Killed gauge**: the gauge's `is_killed()` returns `true` while the listing is still running. The listing ends as `Confiscated`.
- **Expiry**: 12 weeks have passed since the listing transaction. The listing ends as `Expired`, whether or not the gauge is killed. This only matters for tranches nobody paid out in time.

The kill flag is checked before each tranche is paid out, so a gauge killed between two tranches forfeits the rest.

**Listing statuses.**

| Status        | Meaning |
| ------------- | ------- |
| `Unlisted`    | Never listed through this contract. |
| `Active`      | Paid listing with escrow left to pay out. |
| `Exhausted`   | All four tranches paid out. |
| `Confiscated` | Remaining escrow forfeited because the gauge was killed. |
| `DaoExempt`   | Listed by the owner through `listGaugeNoEscrow`, without fee or escrow. |
| `Expired`     | Remaining escrow forfeited after the 12-week expiry. |

<SourceCode>

```solidity
enum Status {
    Unlisted,
    Active,
    Exhausted,
    Confiscated,
    DaoExempt,
    Expired
}

struct PlatformConfig {
    address votium;
    address voteMarket;
    uint16 votiumBps;
}

struct Listing {
    address payer;
    int128 gaugeType;
    uint256 listedAt;
    uint256 listingEpoch;
    uint256 expiryAt;
    Status status;
    uint8 epochsReleased;
    uint256 deposited;
    uint256 remaining;
    uint256 released;
    uint256 confiscated;
    address votium;
    address voteMarket;
    uint16 votiumBps;
}
```

</SourceCode>

---

## Listing Gauges

### `listGauge`
::::description[`CurveGaugeLister.listGauge(gauge: address)`]

Lists `gauge` for the fixed fee of 10,000 crvUSD and adds it to the `GaugeController` with gauge type `0` and weight `0`. Anyone can call this function while the lister is not paused, including the owner, who pays the same fee. The caller must have approved the lister to spend `FEE` crvUSD.

The call reverts unless:

- the lister is not paused (`ListingsPaused`);
- `gauge` is a contract (`ZeroTarget`, `NoCode`), has not been listed through this contract before (`AlreadyListed`), and is not already in the `GaugeController` (`ControllerRegistryOccupied`);
- the [`GaugeValidator`](./gauge-validator.md) returns `true` for `gauge` (`UntrustedGauge` if it returns `false`, `TrustedGaugeCheckFailed` if the call fails or returns malformed data);
- `gauge.is_killed()` returns `false` (`GaugeKilledAtAdmission`) and the `GaugeController` has at least one gauge type (`BadGaugeType`);
- the current platform configuration is valid and every adapter that receives a share has been bound to this lister (`BadPlatformConfig`, `PlatformNotReady`);
- exactly `FEE` crvUSD arrives at the lister (`FeeDeltaMismatch`) and the gauge is in the `GaugeController` with type `0` afterwards (`MembershipFailed`).

The current platform configuration is stored with the listing, so later changes through [`setPlatformConfig`](#setplatformconfig) do not affect it.

| Input   | Type      | Description     |
| ------- | --------- | --------------- |
| `gauge` | `address` | Gauge to list.  |

Emits: `GaugeListed` event.

<SourceCode>

```solidity
event GaugeListed(
    address indexed gauge,
    address indexed payer,
    int128 gaugeType,
    uint256 listedAt,
    uint256 listingEpoch,
    uint256 expiryAt,
    uint256 fee,
    bool daoExempt
);

function listGauge(address gauge) external lock {
    if (paused) revert ListingsPaused();
    _beginAdmission(gauge);
    _requireTrustedGauge(gauge);
    _requireAdmissionLiveAndTyped(gauge);
    PlatformConfig memory plat = _platformConfig;
    _validatePlatforms(plat, crvUSD);
    _requireAdaptersBound(plat);

    StoredListing storage rec = _writeAdmittedRecord(gauge);
    rec.payer = msg.sender;
    rec.status = Status.Active;
    rec.votium = plat.votium;
    rec.voteMarket = plat.voteMarket;
    rec.votiumBps = plat.votiumBps;
    totalEscrow += FEE;

    uint256 balBefore = IERC20Minimal(crvUSD).balanceOf(address(this));
    SafeToken.safeTransferFrom(crvUSD, msg.sender, address(this), FEE);
    if (IERC20Minimal(crvUSD).balanceOf(address(this)) != balBefore + FEE) revert FeeDeltaMismatch();

    _seatMembership(gauge, INITIAL_WEIGHT);

    emit GaugeListed(
        gauge,
        msg.sender,
        LISTING_GAUGE_TYPE,
        rec.listedAt,
        epochStart(rec.listedAt),
        rec.listedAt + EXPIRY,
        FEE,
        false
    );
}

function _beginAdmission(address gauge) private view {
    if (gauge == address(0)) revert ZeroTarget();
    if (gauge.code.length == 0) revert NoCode(gauge);
    if (_listings[gauge].status != Status.Unlisted) revert AlreadyListed(gauge);
    try IListingController(controller).gauge_types(gauge) returns (int128) {
        revert ControllerRegistryOccupied(gauge);
    } catch {}
}

function _requireTrustedGauge(address gauge) private view {
    (bool ok, bytes memory data) =
        trustedGaugeValidator.staticcall(abi.encodeCall(ITrustedGaugeValidator.validateGauge, (gauge)));
    if (!ok) revert TrustedGaugeCheckFailed(gauge);
    if (data.length != 32) revert TrustedGaugeCheckFailed(gauge);
    uint256 verdict = abi.decode(data, (uint256));
    if (verdict == 0) revert UntrustedGauge(gauge);
    if (verdict > 1) revert TrustedGaugeCheckFailed(gauge);
}

function _requireAdmissionLiveAndTyped(address gauge) private view {
    if (ICurveGauge(gauge).is_killed()) revert GaugeKilledAtAdmission();
    if (IListingController(controller).n_gauge_types() <= 0) revert BadGaugeType();
}

function _seatMembership(address gauge, uint256 initialWeight) private {
    IListingController(controller).add_gauge(gauge, LISTING_GAUGE_TYPE, initialWeight);
    if (IListingController(controller).gauge_types(gauge) != LISTING_GAUGE_TYPE) revert MembershipFailed();
}
```

</SourceCode>

<Example>

```shell
>>> crvUSD.approve("0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5", 10_000 * 10**18)
>>> CurveGaugeLister.listGauge("0xGauge...")
```

</Example>

::::

### `listGaugeNoEscrow`
::::description[`CurveGaugeLister.listGaugeNoEscrow(gauge: address, initialWeight: uint256)`]

:::guard[Guarded Method]
This function can only be called by the `owner` of the contract, which is the Curve DAO.
:::

Lists `gauge` without a fee and adds it to the `GaugeController` with gauge type `0` and weight `initialWeight`. It works while the lister is paused. The validator and the platform configuration are not checked, and no escrow or incentives are created; the listing gets the status `DaoExempt` and never expires.

The remaining checks are the same as for [`listGauge`](#listgauge): the gauge must be a contract, not listed before, not already in the `GaugeController`, and not killed.

To add a gauge with a type other than `0`, the DAO calls [`GaugeControllerAdmin.add_gauge`](../gauge-controller-admin.md#add_gauge) directly.

| Input           | Type      | Description                   |
| --------------- | --------- | ----------------------------- |
| `gauge`         | `address` | Gauge to list.                |
| `initialWeight` | `uint256` | Initial gauge weight.         |

Emits: `GaugeListed` event.

<SourceCode>

```solidity
function listGaugeNoEscrow(address gauge, uint256 initialWeight) external lock {
    if (msg.sender != owner) revert NotOwner();
    _beginAdmission(gauge);
    _requireAdmissionLiveAndTyped(gauge);

    StoredListing storage rec = _writeAdmittedRecord(gauge);
    rec.status = Status.DaoExempt;

    _seatMembership(gauge, initialWeight);

    emit GaugeListed(gauge, address(0), LISTING_GAUGE_TYPE, rec.listedAt, epochStart(rec.listedAt), 0, 0, true);
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.listGaugeNoEscrow("0xGauge...", 0)
```

</Example>

::::

### `FEE`
::::description[`CurveGaugeLister.FEE() -> uint256: view`]

Getter for the listing fee in crvUSD: `QUARTER * EPOCHS`, which is 10,000 crvUSD.

Returns: listing fee (`uint256`).

<SourceCode>

```solidity
uint256 public constant FEE = QUARTER * EPOCHS;
uint256 public constant QUARTER = 2_500e18;
uint256 public constant EPOCHS = 4;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function FEE() view returns (uint256)"]}
  method="FEE"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `QUARTER`
::::description[`CurveGaugeLister.QUARTER() -> uint256: view`]

Getter for the amount paid out per tranche: 2,500 crvUSD.

Returns: tranche amount (`uint256`).

<SourceCode>

```solidity
uint256 public constant QUARTER = 2_500e18;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function QUARTER() view returns (uint256)"]}
  method="QUARTER"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `EPOCHS`
::::description[`CurveGaugeLister.EPOCHS() -> uint256: view`]

Getter for the number of weekly tranches per listing: `4`.

Returns: number of tranches (`uint256`).

<SourceCode>

```solidity
uint256 public constant EPOCHS = 4;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function EPOCHS() view returns (uint256)"]}
  method="EPOCHS"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `EXPIRY`
::::description[`CurveGaugeLister.EXPIRY() -> uint256: view`]

Getter for the time after which a paid listing's remaining escrow can be forfeited: 12 weeks (7,257,600 seconds), counted from the listing transaction.

Returns: expiry period in seconds (`uint256`).

<SourceCode>

```solidity
uint256 public constant EXPIRY = 12 weeks;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function EXPIRY() view returns (uint256)"]}
  method="EXPIRY"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `LISTING_GAUGE_TYPE`
::::description[`CurveGaugeLister.LISTING_GAUGE_TYPE() -> int128: view`]

Getter for the gauge type every listing uses in the `GaugeController`: `0`.

Returns: gauge type (`int128`).

<SourceCode>

```solidity
int128 public constant LISTING_GAUGE_TYPE = 0;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function LISTING_GAUGE_TYPE() view returns (int128)"]}
  method="LISTING_GAUGE_TYPE"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `INITIAL_WEIGHT`
::::description[`CurveGaugeLister.INITIAL_WEIGHT() -> uint256: view`]

Getter for the initial gauge weight of a paid listing: `0`. The gauge earns CRV only once veCRV holders vote for it.

Returns: initial weight (`uint256`).

<SourceCode>

```solidity
uint256 public constant INITIAL_WEIGHT = 0;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function INITIAL_WEIGHT() view returns (uint256)"]}
  method="INITIAL_WEIGHT"
  contractName="CurveGaugeLister"
/>

</Example>

::::

---

## Paying Out Incentives

### `checkpoint`
::::description[`CurveGaugeLister.checkpoint(gauge: address) -> (uint256, uint256)`]

Settles the listing of `gauge`. Anyone can call this function, also while the lister is paused. Reverts with `UnknownGauge` if the gauge was never listed, and returns `(0, 0)` for listings that are not `Active`.

For an `Active` listing:

1. If 12 weeks have passed since listing, the remaining escrow is forfeited to the `FeeDistributor` and the listing becomes `Expired`. The gauge's kill flag is not read.
2. Otherwise, if `gauge.is_killed()` returns `true`, the remaining escrow is forfeited and the listing becomes `Confiscated`.
3. Otherwise, every matured tranche that has not been paid out yet is paid out in order. The kill flag is read again before each further tranche; if the gauge was killed in between, the rest is forfeited. After the fourth tranche, the listing becomes `Exhausted`.

A forfeiture follows the same rules as [`confiscate`](#confiscate) and reverts if the `FeeDistributor` cannot account for the transfer in the same transaction. If reading the kill flag fails, the whole call reverts.

Each tranche is split between the two adapters stored with the listing: Votium receives `QUARTER * votiumBps / BPS` and VoteMarket the rest. An adapter with a zero share is not called.

| Input   | Type      | Description        |
| ------- | --------- | ------------------ |
| `gauge` | `address` | Listed gauge.      |

Returns: crvUSD paid out to the adapters (`uint256`) and crvUSD forfeited to the `FeeDistributor` (`uint256`).

Emits: `PlatformDeposit` and `QuarterReleased` events per tranche; `EscrowExpired` or `EscrowConfiscated` and `FeeCheckpointResult` on forfeiture.

<SourceCode>

```solidity
event QuarterReleased(address indexed gauge, uint256 indexed scheduledEpoch, uint256 amount, uint256 remaining);
event PlatformDeposit(
    address indexed gauge,
    address indexed platform,
    uint256 indexed scheduledEpoch,
    uint256 executionEpoch,
    uint256 amount,
    bytes32 receipt
);

function checkpoint(address gauge) external lock returns (uint256 releasedNow, uint256 confiscatedNow) {
    StoredListing storage rec = _listings[gauge];
    Status st = rec.status;
    if (st == Status.Unlisted) revert UnknownGauge(gauge);
    if (st != Status.Active) return (0, 0);

    if (block.timestamp >= rec.listedAt + EXPIRY) {
        confiscatedNow = _forfeit(gauge, true);
        return (0, confiscatedNow);
    }

    if (_gaugeKilled(gauge)) {
        confiscatedNow = _forfeit(gauge, false);
        return (0, confiscatedNow);
    }

    uint256 due = _maturedUnpaid(epochStart(rec.listedAt), rec.epochsReleased);

    for (uint256 i = 0; i < due; ++i) {
        if (i != 0 && _gaugeKilled(gauge)) {
            confiscatedNow = _forfeit(gauge, false);
            break;
        }
        _settleMaturedQuarter(gauge, rec);
        releasedNow += QUARTER;
    }
}

function _settleMaturedQuarter(address gauge, StoredListing storage rec) private {
    uint256 scheduledEpoch = epochStart(rec.listedAt) + (uint256(rec.epochsReleased) + 1) * WEEK;

    rec.epochsReleased += 1;
    totalEscrow -= QUARTER;

    _routeQuarter(gauge, rec, scheduledEpoch);

    emit QuarterReleased(gauge, scheduledEpoch, QUARTER, _remaining(rec));

    if (rec.epochsReleased == EPOCHS) {
        rec.status = Status.Exhausted;
    }
}

function _routeQuarter(address gauge, StoredListing storage rec, uint256 scheduledEpoch) private {
    (uint256 votiumAmount, uint256 voteMarketAmount) = _quarterSplit(rec.votiumBps);
    if (votiumAmount > 0) _fundPlatform(gauge, rec.votium, scheduledEpoch, votiumAmount);
    if (voteMarketAmount > 0) _fundPlatform(gauge, rec.voteMarket, scheduledEpoch, voteMarketAmount);
}

function _quarterSplit(uint16 votiumBps) private pure returns (uint256 votiumAmount, uint256 voteMarketAmount) {
    votiumAmount = (QUARTER * uint256(votiumBps)) / BPS;
    voteMarketAmount = QUARTER - votiumAmount; // remainder to VoteMarket
}

function _fundPlatform(address gauge, address platform, uint256 scheduledEpoch, uint256 amount) private {
    uint256 balBefore = IERC20Minimal(crvUSD).balanceOf(address(this));
    SafeToken.forceApprove(crvUSD, platform, amount);
    bytes32 receipt = IIncentivePlatform(platform).deposit(gauge, scheduledEpoch, amount);
    if (receipt == bytes32(0)) revert PlatformReceiptMissing(platform);
    uint256 balAfter = IERC20Minimal(crvUSD).balanceOf(address(this));
    if (!_exactOutboundDelta(balBefore, balAfter, amount)) revert PlatformDeltaMismatch(platform);
    SafeToken.forceApprove(crvUSD, platform, 0);
    emit PlatformDeposit(gauge, platform, scheduledEpoch, epochStart(block.timestamp), amount, receipt);
}

function _cappedElapsed(uint256 listingEpoch) private view returns (uint256) {
    uint256 elapsed = (block.timestamp - listingEpoch) / WEEK;
    return elapsed > EPOCHS ? EPOCHS : elapsed;
}

function _maturedUnpaid(uint256 listingEpoch, uint8 epochsReleased) private view returns (uint256) {
    uint256 elapsed = _cappedElapsed(listingEpoch);
    return elapsed > uint256(epochsReleased) ? elapsed - uint256(epochsReleased) : 0;
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.checkpoint("0xGauge...")
(2500000000000000000000, 0)
```

</Example>

::::

### `releasable`
::::description[`CurveGaugeLister.releasable(gauge: address) -> uint256: view`]

Returns the amount of crvUSD that [`checkpoint`](#checkpoint) would currently pay out for `gauge`: the matured, unpaid tranches. Returns `0` for listings that are not `Active`, for expired listings and for killed gauges. Reverts if reading the gauge's kill flag fails.

| Input   | Type      | Description   |
| ------- | --------- | ------------- |
| `gauge` | `address` | Listed gauge. |

Returns: matured, unpaid crvUSD (`uint256`).

<SourceCode>

```solidity
function releasable(address gauge) external view returns (uint256) {
    StoredListing storage rec = _listings[gauge];
    Status st = rec.status;
    if (st != Status.Active) return 0;
    if (block.timestamp >= rec.listedAt + EXPIRY) return 0;
    if (_gaugeKilled(gauge)) return 0;
    return QUARTER * _maturedUnpaid(epochStart(rec.listedAt), rec.epochsReleased);
}
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function releasable(address) view returns (uint256)"]}
  method="releasable"
  args={["0x0000000000000000000000000000000000000000"]}
  labels={["gauge"]}
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `epochsElapsed`
::::description[`CurveGaugeLister.epochsElapsed(gauge: address) -> uint256: view`]

Returns the number of Thursdays that have passed since the start of the listing week of `gauge`, capped at `EPOCHS`. This counts matured tranches, whether or not they were paid out. Returns `0` for unlisted gauges and `DaoExempt` listings.

| Input   | Type      | Description   |
| ------- | --------- | ------------- |
| `gauge` | `address` | Listed gauge. |

Returns: matured tranches (`uint256`).

<SourceCode>

```solidity
function epochsElapsed(address gauge) external view returns (uint256) {
    StoredListing storage rec = _listings[gauge];
    Status st = rec.status;
    if (st == Status.Unlisted || st == Status.DaoExempt) return 0;
    return _cappedElapsed(epochStart(rec.listedAt));
}
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function epochsElapsed(address) view returns (uint256)"]}
  method="epochsElapsed"
  args={["0x0000000000000000000000000000000000000000"]}
  labels={["gauge"]}
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `epochStart`
::::description[`CurveGaugeLister.epochStart(timestamp: uint256) -> uint256: pure`]

Rounds `timestamp` down to the start of its Curve week (Thursday 00:00 UTC).

| Input       | Type      | Description       |
| ----------- | --------- | ----------------- |
| `timestamp` | `uint256` | Unix timestamp.   |

Returns: start of the week (`uint256`).

<SourceCode>

```solidity
function epochStart(uint256 timestamp) public pure returns (uint256) {
    return CurveWeek.floorWeek(timestamp);
}
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function epochStart(uint256) pure returns (uint256)"]}
  method="epochStart"
  args={["1797072311"]}
  labels={["timestamp"]}
  contractName="CurveGaugeLister"
/>

</Example>

::::

---

## Forfeiture

### `confiscate`
::::description[`CurveGaugeLister.confiscate(gauge: address) -> uint256`]

Forfeits the remaining escrow of `gauge` to the `FeeDistributor` if the listing has expired or the gauge is killed. Anyone can call this function. It never pays out tranches: for a live, unexpired gauge it returns `0`. Reverts with `UnknownGauge` for gauges that were never listed and returns `0` for listings that are not `Active`.

The remaining escrow is `FEE` minus the tranches already paid out. The forfeiture reverts with `DistributorUnusable` unless the `FeeDistributor` uses crvUSD, is not killed, had its last token checkpoint no more than 20 weeks ago, and accepts a `checkpoint_token()` call from the lister in the same transaction, after which its accounted balance must equal its actual crvUSD balance. For a non-admin caller such as the lister, the `FeeDistributor` only allows `checkpoint_token()` when [`can_checkpoint_token`](../../fees/fee-distributor.md#can_checkpoint_token) is enabled and at least one day has passed since its previous checkpoint. A forfeiture can therefore revert temporarily; the escrow stays in place and the call can be retried.

| Input   | Type      | Description   |
| ------- | --------- | ------------- |
| `gauge` | `address` | Listed gauge. |

Returns: crvUSD forfeited (`uint256`).

Emits: `EscrowExpired` or `EscrowConfiscated`, and `FeeCheckpointResult` events.

<SourceCode>

```solidity
event EscrowConfiscated(address indexed gauge, address indexed feeDistributor, uint256 amount, uint256 receiptWeek);
event EscrowExpired(address indexed gauge, address indexed feeDistributor, uint256 amount, uint256 receiptWeek);
event FeeCheckpointResult(bool success);

function confiscate(address gauge) external lock returns (uint256 amount) {
    StoredListing storage rec = _listings[gauge];
    Status st = rec.status;
    if (st == Status.Unlisted) revert UnknownGauge(gauge);
    if (st != Status.Active) return 0;

    if (block.timestamp >= rec.listedAt + EXPIRY) {
        return _forfeit(gauge, true);
    }
    if (_gaugeKilled(gauge)) {
        amount = _forfeit(gauge, false);
    }
}

function _forfeit(address gauge, bool isExpiry) private returns (uint256 amount) {
    StoredListing storage rec = _listings[gauge];
    address fd = feeDistributor;
    if (fd.code.length == 0) revert DistributorUnusable();
    if (IFeeDistributor(fd).token() != crvUSD) revert DistributorUnusable();
    if (IFeeDistributor(fd).is_killed()) revert DistributorUnusable();

    uint256 t = IFeeDistributor(fd).last_token_time();
    if (t == 0) revert DistributorUnusable();
    if (t > block.timestamp) revert DistributorUnusable();
    if (block.timestamp - epochStart(t) > FD_ACCOUNTING_HORIZON_WEEKS * WEEK) revert DistributorUnusable();

    amount = FEE - _releasedAmount(rec.epochsReleased);
    uint256 receiptWeek = epochStart(block.timestamp);
    rec.status = isExpiry ? Status.Expired : Status.Confiscated;
    totalEscrow -= amount;

    uint256 listerBefore = IERC20Minimal(crvUSD).balanceOf(address(this));
    uint256 fdBefore = IERC20Minimal(crvUSD).balanceOf(fd);
    SafeToken.safeTransfer(crvUSD, fd, amount);
    uint256 listerAfter = IERC20Minimal(crvUSD).balanceOf(address(this));
    if (!_exactOutboundDelta(listerBefore, listerAfter, amount)) {
        revert ConfiscationDeltaMismatch();
    }
    uint256 fdAfter = IERC20Minimal(crvUSD).balanceOf(fd);
    if (fdAfter != fdBefore + amount) revert ConfiscationDeltaMismatch();

    IFeeDistributor(fd).checkpoint_token();
    if (IFeeDistributor(fd).last_token_time() != block.timestamp) revert DistributorUnusable();
    if (IFeeDistributor(fd).token_last_balance() != IERC20Minimal(crvUSD).balanceOf(fd)) {
        revert DistributorUnusable();
    }

    if (isExpiry) {
        emit EscrowExpired(gauge, fd, amount, receiptWeek);
    } else {
        emit EscrowConfiscated(gauge, fd, amount, receiptWeek);
    }
    emit FeeCheckpointResult(true);
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.confiscate("0xGauge...")
7500000000000000000000
```

</Example>

::::

### `checkpointFees`
::::description[`CurveGaugeLister.checkpointFees() -> bool`]

Calls `checkpoint_token()` on the `FeeDistributor` and returns whether the call succeeded. Anyone can call this function. A failed call does not revert; it emits `FeeCheckpointResult(false)` and returns `false`. This is a convenience wrapper: forfeitures checkpoint the `FeeDistributor` themselves.

Returns: whether the checkpoint succeeded (`bool`).

Emits: `FeeCheckpointResult` event.

<SourceCode>

```solidity
function checkpointFees() external lock returns (bool checkpointed) {
    return _tryCheckpointToken();
}

function _tryCheckpointToken() private returns (bool ok) {
    try IFeeDistributor(feeDistributor).checkpoint_token() {
        emit FeeCheckpointResult(true);
        ok = true;
    } catch {
        emit FeeCheckpointResult(false);
    }
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.checkpointFees()
True
```

</Example>

::::

---

## Listings

### `getListing`
::::description[`CurveGaugeLister.getListing(gauge: address) -> Listing: view`]

Returns the listing of `gauge`. For an unlisted gauge, every field is zero. For a `DaoExempt` listing, `payer`, `expiryAt`, all amounts and the platform fields are zero.

| Field            | Type      | Description |
| ---------------- | --------- | ----------- |
| `payer`          | `address` | Address that paid the fee; zero for `DaoExempt`. |
| `gaugeType`      | `int128`  | Gauge type in the `GaugeController`; always `0`. |
| `listedAt`       | `uint256` | Timestamp of the listing transaction. |
| `listingEpoch`   | `uint256` | Start of the listing week. |
| `expiryAt`       | `uint256` | `listedAt + EXPIRY`. |
| `status`         | `Status`  | Listing status (see [statuses](#how-it-works)). |
| `epochsReleased` | `uint8`   | Tranches paid out. |
| `deposited`      | `uint256` | Fee paid (`FEE`). |
| `remaining`      | `uint256` | Escrow left; non-zero only while `Active`. |
| `released`       | `uint256` | crvUSD paid out to the adapters. |
| `confiscated`    | `uint256` | crvUSD forfeited to the `FeeDistributor`. |
| `votium`         | `address` | Votium adapter stored with the listing. |
| `voteMarket`     | `address` | VoteMarket adapter stored with the listing. |
| `votiumBps`      | `uint16`  | Votium share of each tranche, in basis points. |

| Input   | Type      | Description   |
| ------- | --------- | ------------- |
| `gauge` | `address` | Gauge to look up. |

Returns: listing (`Listing`).

<SourceCode>

```solidity
function getListing(address gauge) external view returns (Listing memory) {
    Listing memory result;
    StoredListing storage rec = _listings[gauge];
    Status st = rec.status;
    if (st == Status.Unlisted) return result;
    result.payer = rec.payer;
    result.gaugeType = LISTING_GAUGE_TYPE;
    result.listedAt = rec.listedAt;
    result.listingEpoch = epochStart(rec.listedAt);
    result.status = st;
    result.epochsReleased = rec.epochsReleased;
    if (st == Status.DaoExempt) {
        return result;
    }
    result.expiryAt = rec.listedAt + EXPIRY;
    result.deposited = FEE;
    result.released = _releasedAmount(rec.epochsReleased);
    result.remaining = _remaining(rec);
    if (st == Status.Confiscated || st == Status.Expired) {
        result.confiscated = FEE - result.released;
    }
    result.votium = rec.votium;
    result.voteMarket = rec.voteMarket;
    result.votiumBps = rec.votiumBps;
    return result;
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.getListing("0xGauge...")
```

</Example>

::::

### `totalEscrow`
::::description[`CurveGaugeLister.totalEscrow() -> uint256: view`]

Getter for the total crvUSD still owed by all `Active` listings.

Returns: total escrow (`uint256`).

<SourceCode>

```solidity
uint256 public totalEscrow;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function totalEscrow() view returns (uint256)"]}
  method="totalEscrow"
  contractName="CurveGaugeLister"
/>

</Example>

::::

---

## Incentive Platforms

Each tranche is deposited through an adapter contract, which pulls the crvUSD from the lister and creates the incentive on its platform. The lister stores a default `PlatformConfig` for future listings (the two adapter addresses and the Votium share `votiumBps`) and copies it into every new paid listing.

### `getPlatformConfig`
::::description[`CurveGaugeLister.getPlatformConfig() -> PlatformConfig: view`]

Returns the platform configuration used for future paid listings. Existing listings keep the configuration they were listed with (see [`getListing`](#getlisting)).

Returns: platform configuration (`PlatformConfig`): `votium` (`address`), `voteMarket` (`address`), `votiumBps` (`uint16`).

<SourceCode>

```solidity
struct PlatformConfig {
    address votium;
    address voteMarket;
    uint16 votiumBps;
}

function getPlatformConfig() external view returns (PlatformConfig memory) {
    return _platformConfig;
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.getPlatformConfig()
('0x8EAcC36f6C20C3c8c2317F3cef20d7C5E327dc2c', '0x31E30107A136E941567612105E7Fc8D988FA0E7c', 10000)
```

</Example>

::::

### `setPlatformConfig`
::::description[`CurveGaugeLister.setPlatformConfig(config: PlatformConfig)`]

:::guard[Guarded Method]
This function can only be called by the `owner` of the contract, which is the Curve DAO.
:::

Sets the platform configuration for future paid listings. Existing listings are not affected.

Reverts with `BadPlatformConfig` unless `votiumBps` is at most `10000`, the two adapters differ when both receive a share, and every adapter that receives a share is a contract other than the lister and crvUSD whose `rewardToken()` is crvUSD. An adapter with a zero share may be the zero address. Adapters do not need to be bound yet; [`listGauge`](#listgauge) checks the binding.

| Input    | Type             | Description |
| -------- | ---------------- | ----------- |
| `config` | `PlatformConfig` | `votium` adapter, `voteMarket` adapter, and the Votium share `votiumBps` (in basis points). |

Emits: `PlatformConfigSet` event.

<SourceCode>

```solidity
event PlatformConfigSet(address votium, address voteMarket, uint16 votiumBps);

function setPlatformConfig(PlatformConfig calldata config) external onlyOwner lock {
    _validatePlatforms(config, crvUSD);
    _platformConfig = config;
    emit PlatformConfigSet(config.votium, config.voteMarket, config.votiumBps);
}

function _validatePlatforms(PlatformConfig memory cfg, address token) private view {
    if (cfg.votiumBps > BPS) revert BadPlatformConfig();
    (uint256 votiumAmount, uint256 voteMarketAmount) = _quarterSplit(cfg.votiumBps);
    if (votiumAmount > 0 && voteMarketAmount > 0 && cfg.votium == cfg.voteMarket) {
        revert BadPlatformConfig();
    }
    if (votiumAmount > 0) _validatePlatformTarget(cfg.votium, token);
    if (voteMarketAmount > 0) _validatePlatformTarget(cfg.voteMarket, token);
}

function _validatePlatformTarget(address platform, address token) private view {
    if (platform == address(0) || platform == address(this) || platform == token) {
        revert BadPlatformConfig();
    }
    if (platform.code.length == 0) revert BadPlatformConfig();
    if (IIncentivePlatform(platform).rewardToken() != token) revert BadPlatformConfig();
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.setPlatformConfig(("0x8EAcC36f6C20C3c8c2317F3cef20d7C5E327dc2c", "0x31E30107A136E941567612105E7Fc8D988FA0E7c", 5000))
```

</Example>

::::

### Incentive Platform Adapters

Both adapters are owned by the Curve DAO (Ownership Agent), only accept deposits from the lister they are bound to, and hold no crvUSD after a deposit. The binding is set once by the owner through `setLister(lister_)` and cannot be changed afterwards.

| Adapter | Address | Platform |
| ------- | ------- | -------- |
| `VotiumAdapter` | [`0x8EAcC36f6C20C3c8c2317F3cef20d7C5E327dc2c`](https://etherscan.io/address/0x8EAcC36f6C20C3c8c2317F3cef20d7C5E327dc2c#code) | Votium v2 at [`0x63942E31E98f1833A234077f47880A66136a2D1e`](https://etherscan.io/address/0x63942E31E98f1833A234077f47880A66136a2D1e) |
| `VoteMarketAdapter` | [`0x31E30107A136E941567612105E7Fc8D988FA0E7c`](https://etherscan.io/address/0x31E30107A136E941567612105E7Fc8D988FA0E7c#code) | VoteMarket campaigns on Arbitrum, created through the `CampaignRemoteManager` at [`0x53aD4Cd1F1e52DD02aa9FC4A8250A1b74F351CA2`](https://etherscan.io/address/0x53aD4Cd1F1e52DD02aa9FC4A8250A1b74F351CA2) |

**`VotiumAdapter`.** Each deposit pulls the tranche from the lister and calls `depositUnevenSplitGauges` on Votium for the gauge in Votium's currently active round. The owner can set a per-vote reward cap (`setMaxPerVote`, `0` means no cap) and a list of excluded voters (`setExcluded`, at most 50 addresses in strictly increasing order, within Votium's own limit). Both apply to future deposits.

**`VoteMarketAdapter`.** Each deposit pulls the tranche from the lister and creates a two-period VoteMarket campaign for the gauge on Arbitrum (chain ID `42161`), with the adapter as campaign manager. Creating a campaign sends a cross-chain message that is paid in ETH from the adapter's own balance, so the adapter must hold enough ETH (see `ethDeficit(amount)`); otherwise the deposit, and with it `checkpoint`, reverts with `InsufficientEth`. The owner sets the gas budget with `setGasSettings`, the maximum reward per vote with `setMaxRewardPerVote` and excluded voters with `setExcluded`. Each gauge and week can only be deposited once.

---

## Pausing Listings

The lister starts paused. Pausing only affects [`listGauge`](#listgauge): `listGaugeNoEscrow`, `checkpoint`, `confiscate` and `checkpointFees` keep working while paused.

### `setPaused`
::::description[`CurveGaugeLister.setPaused(paused_: bool)`]

:::guard[Guarded Method]
This function can only be called by the `owner` of the contract, which is the Curve DAO.
:::

Pauses (`true`) or unpauses (`false`) paid listings through `listGauge`.

| Input     | Type   | Description                         |
| --------- | ------ | ----------------------------------- |
| `paused_` | `bool` | `true` to pause, `false` to unpause. |

Emits: `PauseSet` event.

<SourceCode>

```solidity
event PauseSet(bool paused);

function setPaused(bool paused_) external onlyOwner lock {
    paused = paused_;
    emit PauseSet(paused_);
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.setPaused(False)
```

</Example>

::::

### `paused`
::::description[`CurveGaugeLister.paused() -> bool: view`]

Getter for whether paid listings are paused.

Returns: whether `listGauge` is paused (`bool`).

<SourceCode>

```solidity
bool public paused;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function paused() view returns (bool)"]}
  method="paused"
  contractName="CurveGaugeLister"
/>

</Example>

::::

---

## Contract Ownership

Ownership is transferred in two steps: the owner proposes a new owner with [`transferOwnership`](#transferownership), and the new owner accepts with [`acceptOwnership`](#acceptownership). Ownership cannot be renounced.

### `owner`
::::description[`CurveGaugeLister.owner() -> address: view`]

Getter for the owner of the contract.

Returns: owner (`address`).

<SourceCode>

```solidity
address public owner;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function owner() view returns (address)"]}
  method="owner"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `pendingOwner`
::::description[`CurveGaugeLister.pendingOwner() -> address: view`]

Getter for the proposed new owner. Returns the zero address if no transfer is pending.

Returns: proposed owner (`address`).

<SourceCode>

```solidity
address public pendingOwner;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function pendingOwner() view returns (address)"]}
  method="pendingOwner"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `transferOwnership`
::::description[`CurveGaugeLister.transferOwnership(newOwner: address)`]

:::guard[Guarded Method]
This function can only be called by the `owner` of the contract.
:::

Proposes `newOwner` as the new owner. The transfer completes when `newOwner` calls [`acceptOwnership`](#acceptownership). Reverts with `ZeroOwner` for the zero address.

| Input      | Type      | Description          |
| ---------- | --------- | -------------------- |
| `newOwner` | `address` | Proposed new owner.  |

Emits: `OwnershipTransferStarted` event.

<SourceCode>

```solidity
event OwnershipTransferStarted(address indexed owner, address indexed pendingOwner);

function transferOwnership(address newOwner) external onlyOwner lock {
    if (newOwner == address(0)) revert ZeroOwner();
    pendingOwner = newOwner;
    emit OwnershipTransferStarted(owner, newOwner);
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.transferOwnership("0xNewOwner...")
```

</Example>

::::

### `acceptOwnership`
::::description[`CurveGaugeLister.acceptOwnership()`]

:::guard[Guarded Method]
This function can only be called by the `pendingOwner`.
:::

Completes the ownership transfer: the caller becomes the owner and `pendingOwner` is cleared.

Emits: `OwnershipTransferred` event.

<SourceCode>

```solidity
event OwnershipTransferred(address indexed previousOwner, address indexed newOwner);

function acceptOwnership() external lock {
    if (msg.sender != pendingOwner) revert NotPendingOwner();
    address previous = owner;
    owner = msg.sender;
    pendingOwner = address(0);
    emit OwnershipTransferred(previous, msg.sender);
}
```

</SourceCode>

<Example>

```shell
>>> CurveGaugeLister.acceptOwnership()
```

</Example>

::::

---

## Other Methods

### `controller`
::::description[`CurveGaugeLister.controller() -> address: view`]

Getter for the contract the lister adds gauges through, the [`GaugeControllerAdmin`](../gauge-controller-admin.md). Set at deployment and immutable.

Returns: `GaugeControllerAdmin` (`address`).

<SourceCode>

```solidity
address public immutable controller;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function controller() view returns (address)"]}
  method="controller"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `trustedGaugeValidator`
::::description[`CurveGaugeLister.trustedGaugeValidator() -> address: view`]

Getter for the [`GaugeValidator`](./gauge-validator.md) that every paid listing must pass. Set at deployment and immutable; the validator's own rules can still change.

Returns: `GaugeValidator` (`address`).

<SourceCode>

```solidity
address public immutable trustedGaugeValidator;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function trustedGaugeValidator() view returns (address)"]}
  method="trustedGaugeValidator"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `feeDistributor`
::::description[`CurveGaugeLister.feeDistributor() -> address: view`]

Getter for the crvUSD `FeeDistributor` that receives forfeited escrow. Set at deployment and immutable.

Returns: `FeeDistributor` (`address`).

<SourceCode>

```solidity
address public immutable feeDistributor;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function feeDistributor() view returns (address)"]}
  method="feeDistributor"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `crvUSD`
::::description[`CurveGaugeLister.crvUSD() -> address: view`]

Getter for crvUSD, the token the fee is paid in. Set at deployment and immutable.

Returns: crvUSD (`address`).

<SourceCode>

```solidity
address public immutable crvUSD;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function crvUSD() view returns (address)"]}
  method="crvUSD"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `WEEK`
::::description[`CurveGaugeLister.WEEK() -> uint256: view`]

Getter for the length of a Curve week in seconds: `604800`.

Returns: week length (`uint256`).

<SourceCode>

```solidity
uint256 public constant WEEK = CurveWeek.WEEK;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function WEEK() view returns (uint256)"]}
  method="WEEK"
  contractName="CurveGaugeLister"
/>

</Example>

::::

### `BPS`
::::description[`CurveGaugeLister.BPS() -> uint256: view`]

Getter for the basis-point denominator used for `votiumBps`: `10000`.

Returns: denominator (`uint256`).

<SourceCode>

```solidity
uint256 public constant BPS = 10_000;
```

</SourceCode>

<Example>

<ContractCall
  address="0x2066A0fe141218e05e0e559351C8DF887D9Ae5C5"
  abi={["function BPS() view returns (uint256)"]}
  method="BPS"
  contractName="CurveGaugeLister"
/>

</Example>

::::
