# OTC Types

`daml/OTC/OtcTypes.daml`

The data types that the other contracts share.

## Data types

### OtcSide

Trading direction.

```haskell
data OtcSide
  = Buy   -- Buy order
  | Sell  -- Sell order
```

### OtcStatus

The status of an offer. The choices of `OtcOffer` set `Active`, `Filled` and `Disputed`. An offer that is accepted, cancelled or expired is closed, so `PartiallyFilled`, `Cancelled`, `Expired` and `Rejected` are never set today.

```haskell
data OtcStatus
  = Pending         -- Initial state, awaiting acceptance
  | Active          -- Active and can be filled
  | PartiallyFilled -- Partially executed
  | Filled          -- Fully executed
  | Cancelled       -- Cancelled by maker
  | Expired         -- Expired due to time
  | Disputed        -- Under dispute resolution
  | Rejected        -- Rejected by counterparty
```

### Asset

What is being traded. This is a plain record and does not point to a token on the ledger.

```haskell
data Asset = Asset with
    symbol : Text              -- Asset symbol (e.g., "USDC", "ETH")
    amount : Decimal           -- Amount in base units
    chain : Text               -- Chain identifier ("Canton", "Ethereum")
    contractAddress : Optional Text  -- Contract address for tokens
```

Must hold: `amount >= 0.0`

### Price

```haskell
data Price = Price with
    rate : Decimal             -- Price per unit
    currency : Text            -- Currency denomination
```

Must hold: `rate > 0.0`

### VolumeLimits

```haskell
data VolumeLimits = VolumeLimits with
    minAmount : Decimal        -- Minimum order size
    maxAmount : Decimal        -- Maximum order size
```

Must hold: `minAmount > 0.0 && maxAmount > 0.0 && minAmount <= maxAmount`

### PartyInfo

A party with a signature. The current contracts do not use this type.

```haskell
data PartyInfo = PartyInfo with
    partyId : Party            -- Canton party identifier
    signature : Text           -- Ed25519 signature (hex encoded)
    publicKey : Text           -- Public key (hex encoded)
```

### Timestamps

```haskell
data Timestamps = Timestamps with
    created : Time             -- Creation timestamp
    updated : Time             -- Last update timestamp
    expiresAt : Optional Time  -- Expiration time (optional)
```

### SettlementInfo

```haskell
data SettlementInfo = SettlementInfo with
    settlementId : Text        -- Unique settlement identifier
    paymentProof : Text        -- Payment proof hash (SHA-256)
    confirmations : Int        -- Number of confirmations
    completedAt : Optional Time -- Settlement completion time
```

### CollateralStatus

```haskell
data CollateralStatus
  = CollateralAvailable    -- Available for locking
  | CollateralLocked       -- Locked for a trade
  | CollateralReleased     -- Released back to owner
  | CollateralForfeited    -- Forfeited due to violation
  | CollateralLiquidated   -- Liquidated
```

### CollateralInfo

```haskell
data CollateralInfo = CollateralInfo with
    collateralId : Text        -- Unique collateral identifier
    asset : Asset              -- Collateral asset
    lockedUntil : Time         -- Lock expiration time
    status : CollateralStatus  -- Current status
```

### AcceptResult

What `Accept` returns. `slippageBps` is always 0.

```haskell
data AcceptResult = AcceptResult with
    tradeId : Text             -- Generated trade identifier
    actualQuantity : Decimal   -- Actual filled quantity
    actualPrice : Decimal      -- Actual execution price
    settlementTime : Time      -- Settlement timestamp
    settlementId : Text        -- Associated settlement ID
    slippageBps : Int          -- Price slippage in basis points
```

## Validation functions

The contracts call these functions in their `ensure` clauses.

| Function | Checks |
|----------|--------|
| `ensureAsset` | `amount >= 0.0` |
| `ensurePrice` | `rate > 0.0` |
| `ensureVolumeLimits` | `min > 0`, `max > 0`, `min <= max` |
