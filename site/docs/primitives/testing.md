# Tests

Run `daml test` in the `daml` folder with SDK 2.9.3. The summary includes 17 tests plus
`desk`, a setup script in `ClosingTest.daml`. The SDK reports 19 of 35 internal template choices
exercised. A choice may have several paths, even when the suite exercises it.

## Offers and collateral

`Test.daml`

| Script | What it does |
|---|---|
| `testOfferLifecycle` | Creates an active offer for 1000 USDC and accepts it in full |
| `testPartialFill` | Accepts 3 ETH of an offer for 10 |
| `testCancelOffer` | The initiator cancels an offer |
| `testOfferExpiry` | The operator expires an offer after its deadline |
| `testSelfTradePrevention` | Alice tries to accept her own offer and must fail |
| `testCollateralLifecycle` | Locks 2000 of 5000 USDC and releases it |

## Closing a contract

`ClosingTest.daml`

| Script | What it does |
|---|---|
| `testEscrowRelease` | The buyer deposits and then releases the escrow |
| `testEscrowRefund` | The seller refunds a deposited escrow |
| `testEscrowArbitration` | The buyer disputes, the arbiter rules and the operator executes the ruling |
| `testEscrowCancel` | The buyer cancels before the deposit |
| `testEscrowAutoExpire` | The operator expires an escrow after its deadline |
| `testSettlementComplete` | The buyer reports the payment, two confirmations arrive and the operator completes the settlement |
| `testSettlementFail` | The operator marks a settlement as failed |
| `testSettlementTimeout` | The operator closes a settlement after its deadline |
| `testForfeitAllLocked` | The whole lock is forfeited and the owner keeps the free part |
| `testForfeitPartOfLock` | Part of the lock is forfeited and the rest stays locked |
| `testForfeitEverything` | Everything is locked and forfeited, and no record is left |

## Not covered yet

`Activate`, `Settle` and `Dispute` on an offer, `PartialRelease` and `ExtendDeadline` on an escrow, `Withdraw`, `TopUp` and `AutoRelease` on collateral, and `DisputeSettlement`, `ResolveDispute` and `ExtendDeadline` on a settlement.
