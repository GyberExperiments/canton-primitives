# OTC offer

`daml/OTC/OtcOffer.daml`

An offer to buy or sell an asset at a fixed price. It can be open to anyone or addressed to one counterparty, and it can be filled in parts.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Active: Activate
    Active --> Active: Accept part
    Active --> [*]: Accept in full
    Active --> [*]: Cancel or Expire
    Active --> Disputed: Dispute
```

## Fields

```haskell
template OtcOffer with
    offerId : Text                      -- Unique offer identifier (UUID)
    operator : Party                    -- Platform operator
    initiator : Party                   -- Offer creator (maker)
    counterparty : Optional Party       -- Specific counterparty (None = public)
    asset : Asset                       -- Asset being traded
    price : Price                       -- Price terms
    quantity : Decimal                  -- Total quantity available
    side : OtcSide                      -- Buy or Sell
    limits : VolumeLimits              -- Min/max order size
    status : OtcStatus                  -- Current status
    timestamps : Timestamps             -- Creation and expiry
    collateral : Optional CollateralInfo
    settlementInfo : Optional SettlementInfo
    minComplianceLevel : Text           -- Required KYC level
    allowedJurisdictions : [Text]       -- Permitted jurisdictions
    auditors : [Party]                  -- Regulatory observers
```

The initiator and the operator sign the offer. The designated counterparty, if there is one, and the auditors can see it. The contract key is `(operator, offerId)`.

## Conditions

DAML refuses to create an offer that breaks one of these.

| What | Rule |
|---|---|
| Quantity | Above 0 and equal to `asset.amount` |
| Limits | `0 < minAmount <= maxAmount <= quantity` |
| Price | Above 0 |
| Names | Offer ID, asset symbol and chain are not empty |
| Expiry | Later than the creation time, if set |
| Counterparty | Not the initiator |

## Choices

### Activate

The operator moves a `Pending` offer to `Active`.

### Accept

A taker accepts the whole offer or part of it. The contract checks that:

1. the taker is not the initiator;
2. `currentTime` is not past the expiry time;
3. the offer is `Active`;
4. the taker is the designated counterparty, if one is set;
5. the quantity is within the limits;
6. `complianceOk` is `True`.

After a partial fill, a new offer holds the remainder. Its `maxAmount` is lowered to the remaining quantity if needed. A fill that would leave less than `minAmount` is rejected.

### Cancel

The initiator or the operator closes the offer and gives a reason. A `Filled` offer cannot be cancelled.

### Expire

The operator closes the offer once `currentTime` is past the expiry time.

### Settle

The operator marks the offer as `Filled` when it has settlement details and at least 2 confirmations.

### Dispute

The initiator, the designated counterparty or the operator marks the offer as `Disputed` and gives a reason. The reason is not stored.

## Limits

- `Accept` does not store settlement details, so `Settle` works only for an offer that was created with `settlementInfo`.
- There is no choice that resolves a disputed offer. It can still be cancelled.
- `minComplianceLevel` and `allowedJurisdictions` are stored but not checked.
