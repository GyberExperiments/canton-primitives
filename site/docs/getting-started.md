# How a trade goes through the contracts

1. The maker and the operator create an `OtcOffer`. It starts as `Pending`, and the operator activates it.
2. A taker accepts the offer in full or in part. `Accept` returns a trade ID, a settlement ID and the agreed quantity and price.
3. Your application uses that result to create an `Escrow`, a `Settlement` or both. The contracts do not create each other.
4. The buyer reports the deposit or the payment, and the operator adds confirmations.
5. The escrow is released or refunded, or the settlement is completed. Each of these closes its contract.

`Collateral` stands beside the trade. The operator locks part of an owner's collateral for an offer and later releases it or forfeits it to the other side.

## Who signs what

| Contract | Signatories | Observers |
|---|---|---|
| `OtcOffer` | initiator, operator | designated counterparty, auditors |
| `Escrow` | operator | buyer, seller, arbiter, auditors |
| `Collateral` | owner, operator | beneficiary, auditors |
| `ForfeitedCollateral` | operator | beneficiary |
| `Settlement` | operator | buyer, seller, auditors |

An offer without a designated counterparty is visible only to its initiator, the operator and the auditors. A taker needs read access from the operator to accept it. The tests do this with `submitMulti [bob] [operator]`.

## What your application has to add

- Asset transfers. The `Asset` type is a record with a symbol, an amount and a chain name.
- Time. Deadlines are compared with the `currentTime` argument that the caller passes in. To enforce them, check that argument against ledger time or replace it with `getTime`.
- Compliance. `minComplianceLevel` and `allowedJurisdictions` are stored but not checked. `Accept` relies on the `complianceOk` argument.
- Payment checks. Proofs are stored as text, and nobody looks them up on the other chain.
