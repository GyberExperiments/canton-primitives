# Canton DeFi Primitives

DAML contracts for over-the-counter (OTC) trading, three-party escrow, collateral and settlement on [Canton](https://www.canton.network/). Take them as a starting point for your own application.

The contracts record the state of a deal: who agreed to what, how much collateral is locked, how many payment confirmations have arrived. They do not hold or move tokens. An application that uses them has to connect each step to a real asset transfer.

> **Status:** 17 test scripts pass. There has been **no independent security audit**, and the contracts have not been used with real assets. They are written for DAML SDK 2.9.3. [Canton Network](https://docs.canton.network/) now runs on version 3, which is not backward compatible, so they have to be ported before they can run there.

## Contracts

| Contract | What it records | Choices |
|---|---|---|
| [`OtcOffer`](site/docs/primitives/otc-offer.md) | An offer to buy or sell, open to anyone or addressed to one counterparty. It can be filled in parts. | 6 |
| [`Escrow`](site/docs/primitives/escrow.md) | A deposit between a buyer and a seller, with an arbiter for disputes. | 10 |
| [`Collateral`](site/docs/primitives/collateral.md) | An owner's collateral: how much is free, how much is locked and until when. | 6 |
| [`Settlement`](site/docs/primitives/settlement.md) | A payment on another blockchain and the confirmations it has so far. | 8 |

The shared data types are in [`OtcTypes`](site/docs/primitives/otc-types.md).

## What the contracts check

- Each contract states the conditions its data must meet, and DAML refuses to create a contract that breaks them. For collateral, `currentAmount + lockedAmount` must equal `initialAmount`.
- Each choice checks who is exercising it. The maker of an offer, for example, cannot accept it.
- Six past bugs (P0-10 to P0-14 and P0-20) are explained in comments next to their fixes.

## Known limits

- Time comes from the caller. Deadlines are compared with the `currentTime` argument, and the contracts do not read ledger time. Someone who passes an old time can accept an expired offer.
- The compliance result, the payment proofs and the confirmation count also come from the caller. The contracts store or check these values but cannot tell whether they are true.
- `Accept` returns a trade ID and a settlement ID and creates no escrow or settlement. Your application does that with the result.
- The operator is the only signatory of `Escrow` and `Settlement`. Buyer, seller and arbiter can see these contracts and exercise their own choices.

The page of each contract lists the limits specific to it.

## Build and test

You need the [DAML SDK 2.9.3](https://github.com/digital-asset/daml/releases/tag/v2.9.3).

```bash
cd daml
daml build
daml test
```

`Test.daml` covers offers and the collateral lock. `ClosingTest.daml` covers every choice that closes an escrow, a settlement or a collateral record. [More about the tests](site/docs/primitives/testing.md).

## Repository

```
canton-primitives/
├── daml/
│   ├── daml.yaml
│   └── OTC/            # contracts and tests
└── site/               # MkDocs documentation
```

The documentation is published at [gyberexperiments.github.io/canton-primitives](https://gyberexperiments.github.io/canton-primitives/). To read it locally:

```bash
cd site
pip install mkdocs-material
mkdocs serve
```

## Canton Improvement Proposals

The contracts do not implement the CIP-0056 token interfaces, so CIP-0056 tokens cannot be locked or transferred by them yet. [Where the other proposals stand](site/docs/cip-compliance.md).

## Ideas for later

No code exists for these yet: an on-chain order book, constant-product liquidity pools, a price oracle that takes the median of several feeds, two-phase atomic swaps, netting across many parties and per-jurisdiction compliance checks.

## Contributors

[GyberExperiment](https://github.com/GyberExperiments) and [zalomax](https://github.com/zalomax). To report a bug or suggest a change, [open an issue](https://github.com/GyberExperiments/canton-primitives/issues).

## License

GPL v3, see [LICENSE](./LICENSE).
