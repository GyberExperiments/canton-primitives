# Canton DeFi Primitives

DAML contracts for over-the-counter offers, escrow, collateral and settlement.
They record agreements and payment confirmations. Your application handles the asset transfers.

**Target** · [DAML SDK 2.9.3](https://github.com/digital-asset/daml/releases/tag/v2.9.3) · [Canton 3 migration](https://github.com/GyberExperiments/canton-primitives/issues/3) · [Known limits](#known-limits)

These contracts need a port for Canton 3. They have never handled real assets or undergone an independent security audit.

## Follow one trade

Alice offers 10 units. Bob accepts 3. Where do the other 7 go?

1. [Read the test](daml/OTC/Test.daml#L69-L118). It creates the offer and checks that Bob receives a fill of 3.
2. [Follow the remainder](daml/OTC/OtcOffer.daml#L164-L188). The contract creates a new offer for 7 and lowers its maximum fill to 7.
3. [Trace the next step](site/docs/getting-started.md). The application decides when to create an escrow or a settlement.

## Run the example

From the repository root with SDK 2.9.3 installed, run

```sh
cd daml
daml build
daml test
```

Look for this line in the test summary.

```text
OTC/Test.daml:testPartialFill: ok, 1 active contracts, 2 transactions.
```

The suite includes 17 named tests and a setup script called `desk`.
[See which choices the tests cover](site/docs/primitives/testing.md).

## Contracts

| Contract | What it records |
|---|---|
| [OtcOffer](site/docs/primitives/otc-offer.md) | The amount available, the price and who may accept. |
| [Escrow](site/docs/primitives/escrow.md) | The buyer, seller, deposit status and arbiter for disputes. |
| [Collateral](site/docs/primitives/collateral.md) | The free balance, locked amount and release time. |
| [Settlement](site/docs/primitives/settlement.md) | A reported payment and the number of confirmations. |

The shared data types are in [`OtcTypes`](site/docs/primitives/otc-types.md).

## What the contracts check

- DAML checks the contract's conditions at creation. For collateral, `currentAmount + lockedAmount` must equal `initialAmount`.
- The maker cannot accept their own offer. See the [self-trade test](daml/OTC/Test.daml#L218-L266).

## Known limits

- The contracts use a caller-supplied `currentTime` for deadlines. See the [ledger time issue](https://github.com/GyberExperiments/canton-primitives/issues/2) before relying on expiry checks.
- The compliance result, the payment proofs and the confirmation count also come from the caller. The contracts store or check these values but cannot tell whether they are true.
- `Accept` returns a trade ID and a settlement ID and creates no escrow or settlement. Your application does that with the result.
- The operator is the only signatory of `Escrow` and `Settlement`. Buyer, seller and arbiter can see these contracts and exercise their own choices.

The page of each contract lists the limits specific to it.

## Documentation

[Read the published site](https://gyberexperiments.github.io/canton-primitives/) or preview the docs for this branch.
From the repository root, using a Python virtual environment, run

```sh
cd site
python -m pip install mkdocs-material
mkdocs serve
```

## Canton Improvement Proposals

The contracts do not implement the CIP-0056 token interfaces, so CIP-0056 tokens cannot be locked or transferred by them yet. [Where the other proposals stand](site/docs/cip-compliance.md).

## Contribute

A useful first test would check the new offer after a partial fill. The existing assertion checks the accepted
quantity. A second assertion could check the remaining quantity and maximum fill.
[Discuss a test case](https://github.com/GyberExperiments/canton-primitives/issues) or
[report a vulnerability privately](https://github.com/GyberExperiments/.github/blob/main/SECURITY.md).

Contributors include [Gybernaty](https://github.com/GyberExperiments) and [zalomax](https://github.com/zalomax).

## License

GPL v3, see [LICENSE](./LICENSE).
