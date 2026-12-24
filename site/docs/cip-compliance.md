# Canton Improvement Proposals

[Canton Improvement Proposals](https://github.com/global-synchronizer-foundation/cips) (CIPs) define shared standards for Canton Network. The contracts in this repository do not implement any of them yet.

| Proposal | What it covers | In this repository |
|---|---|---|
| [CIP-0056](https://github.com/global-synchronizer-foundation/cips/blob/main/cip-0056/cip-0056.md) | Token standard: common interfaces for tokens, wallets and apps | Not implemented. `Asset` is a plain record, so CIP-0056 tokens cannot be locked or transferred. |
| [CIP-0047](https://github.com/global-synchronizer-foundation/cips/blob/main/cip-0047/cip-0047.md) | Activity markers that let featured apps earn Canton Coin rewards | Not implemented. The contracts create no markers. |
| [CIP-0103](https://github.com/global-synchronizer-foundation/cips/blob/main/cip-0103/cip-0103.md) | dApp standard: how applications talk to wallets | Outside this repository. It applies to a client application. |

Until CIP-0056 is supported, the contracts cannot move assets. Adding it also means porting them from DAML 2.9.3 to version 3.
