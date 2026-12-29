# Canton DeFi Primitives

DAML contracts for over-the-counter offers, three-party escrow, collateral and settlement on Canton.

The contracts record the state of a deal. They do not hold or move tokens, so your application has to connect each step to a real asset transfer.

!!! warning "Not audited"
    There has been no independent security audit, and the contracts have not been used with real assets. They are written for DAML SDK 2.9.3. Canton Network runs on version 3, which is not backward compatible, so they have to be ported before they can run there.

## Try a partial fill

An offer starts at 10 units. A trader accepts 3. The [offer contract](primitives/otc-offer.md#accept)
creates a new offer for the remaining 7. [Run the tests](quick-start.md) and look for `testPartialFill`.
The summary shows two transactions and one active contract.

## Contracts

| Contract | What it records | Choices |
|---|---|---|
| [OtcOffer](primitives/otc-offer.md) | An offer to buy or sell, open to anyone or addressed to one counterparty | 6 |
| [Escrow](primitives/escrow.md) | A deposit between a buyer and a seller, with an arbiter for disputes | 10 |
| [Collateral](primitives/collateral.md) | How much of an owner's collateral is free, how much is locked and until when | 6 |
| [Settlement](primitives/settlement.md) | A payment on another blockchain and the confirmations it has so far | 8 |

The shared data types are on the [OtcTypes](primitives/otc-types.md) page.

## Where to start

- [How a trade goes through the contracts](getting-started.md)
- [Build the project and run the tests](quick-start.md)

The project is developed by [Gybernaty](https://gyber.org) and licensed under GPL v3.
