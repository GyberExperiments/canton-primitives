# Collateral

`daml/OTC/Collateral.daml`

Records how much of an owner's collateral is free, how much is locked for a trade and until when.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Available: Withdraw or TopUp
    Available --> Locked: Lock
    Locked --> Locked: Release or Forfeit part
    Locked --> Available: AutoRelease, or Forfeit the whole lock
    Locked --> Released: Release the whole lock
    Locked --> [*]: Forfeit everything
```

The amounts have to add up in every version of the contract:

```
currentAmount + lockedAmount == initialAmount
```

`Withdraw`, `TopUp` and `Forfeit` change `initialAmount` together with the balance.

## Fields

```haskell
template Collateral with
    collateralId : Text           -- Unique collateral ID
    offerId : Optional Text       -- Related offer ID (if locked)
    operator : Party              -- Platform operator
    owner : Party                 -- Collateral owner
    beneficiary : Optional Party  -- Beneficiary if forfeited
    asset : Asset                 -- Collateral asset
    initialAmount : Decimal       -- Original deposited amount
    currentAmount : Decimal       -- Current available amount
    lockedAmount : Decimal        -- Amount currently locked
    lockedUntil : Optional Time   -- Lock expiration time
    status : CollateralStatus     -- Current status
    createdAt : Time
    updatedAt : Time
    auditors : [Party]
```

The owner and the operator sign the record. The beneficiary and the auditors can see it. The contract key is `(operator, collateralId)`.

## Conditions

| What | Rule |
|---|---|
| Amounts | `initialAmount` above 0, the others not below 0, and the sum above holds |
| Asset | `asset.amount` equals `initialAmount` |
| `Locked` | `lockedUntil` is set |
| `Available` | `lockedAmount` is 0 |

## Choices

| Choice | Who | When | Result |
|---|---|---|---|
| Lock | operator | `Available`, for up to 365 days, with an offer ID | `Locked` |
| Release | operator | `Locked`, all of the lock or part of it | `Released`, or `Locked` with less |
| Forfeit | operator | `Locked`, all of the lock or part of it, with a reason | A `ForfeitedCollateral` record and a new `Collateral` for what the owner keeps |
| Withdraw | owner | Part of the free amount | Less collateral |
| TopUp | owner | With a proof of deposit | More collateral |
| AutoRelease | operator | At the end of the lock or later | `Available` |

`Forfeit` returns the contract ID of what the owner keeps, or `None` when nothing is left.

## ForfeitedCollateral

```haskell
template ForfeitedCollateral with
    beneficiary : Party           -- Party receiving forfeited funds
    asset : Asset                 -- Forfeited asset
    amount : Decimal              -- Forfeited amount
    sourceCollateralId : Text     -- Original collateral ID
    forfeitedAt : Time            -- Forfeiture timestamp
    reason : Text                 -- Forfeiture reason
    operator : Party              -- Platform operator
```

The operator signs this record and the beneficiary can see it.

## Limits

- The owner cannot withdraw everything, because `initialAmount` has to stay above 0.
- After `Release` of the whole lock the status is `Released`. The owner can still withdraw, but the operator cannot lock this record again.

## Past bugs

- P0-13: `Forfeit` closed the record and created nothing for the beneficiary.
- P0-14: `Withdraw` did not check that the amounts still add up.
- P0-20: `AutoRelease` did not work at the exact moment a lock ended.
- `Forfeit` always failed: it archived the contract twice and needed a signature from the beneficiary. It also dropped whatever was not forfeited.
