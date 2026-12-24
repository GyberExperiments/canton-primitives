# Build and test

You need Git and the [DAML SDK 2.9.3](https://github.com/digital-asset/daml/releases/tag/v2.9.3).

```bash
git clone https://github.com/GyberExperiments/canton-primitives.git
cd canton-primitives/daml
daml build
daml test
```

All 17 test scripts should pass. [What each one covers](primitives/testing.md).

## Project structure

```
daml/
├── daml.yaml
└── OTC/
    ├── OtcTypes.daml      # shared data types
    ├── OtcOffer.daml      # offers
    ├── Escrow.daml        # three-party escrow
    ├── Collateral.daml    # collateral and forfeited collateral
    ├── Settlement.daml    # payment confirmations
    ├── Test.daml          # tests for offers and collateral
    └── ClosingTest.daml   # tests for the choices that close a contract
```

## Create an offer

The initiator and the operator both sign an offer, so both have to submit it.

```haskell
-- Create a public buy offer for 1000 USDC
offerCid <- submitMulti [operator, alice] [] do
  createCmd OtcOffer with
    offerId = "offer-001"
    operator = operator
    initiator = alice
    counterparty = None       -- Public offer
    asset = Asset with
      symbol = "USDC"
      amount = 1000.0
      chain = "Canton"
      contractAddress = None
    price = Price with
      rate = 1.0
      currency = "USD"
    quantity = 1000.0
    side = Buy
    limits = VolumeLimits with
      minAmount = 100.0
      maxAmount = 1000.0
    status = Active
    timestamps = Timestamps with
      created = now
      updated = now
      expiresAt = Some expiry
    collateral = None
    settlementInfo = None
    minComplianceLevel = "RETAIL"
    allowedJurisdictions = ["US", "EU"]
    auditors = [auditor]
```

## Accept it

Bob is not a party to this public offer, so he submits with read access from the operator.

```haskell
result <- submitMulti [bob] [operator] do
  exerciseCmd offerCid Accept with
    acceptor = bob
    requestedQuantity = 1000.0
    complianceOk = True
    currentTime = now
    paymentProof = "0xabc123"
```

`result` holds the trade ID, the settlement ID, the quantity and the price. The offer is closed. To hold a deposit or track a payment for this trade, create an [Escrow](primitives/escrow.md) or a [Settlement](primitives/settlement.md) from the result. `ClosingTest.daml` has a complete example of each.
