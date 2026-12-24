# Canton in brief

Canton is a ledger on which each participant stores only the contracts its own parties are involved in. The official documentation covers it in full:

- [Canton Network docs](https://docs.canton.network/) for version 3, which Canton Network runs today
- [Daml SDK 2.10 docs](https://docs.daml.com/) for version 2, the closest to the 2.9.3 used in this repository

## Terms used in these pages

| Term | Meaning |
|---|---|
| Party | An identity on the ledger, such as a trader or the platform operator |
| Signatory | A party whose authority is needed to create a contract |
| Observer | A party that can see a contract |
| Controller | A party that may exercise a choice |
| Choice | An action on a contract. Unless marked otherwise, it archives the contract before its body runs. |
| Contract key | A stable name for a contract that is replaced over time, here `(operator, id)` |

The rule about choices matters when you change these contracts. A choice that closes a contract must not call `archive self`, because the contract is already archived at that point and the call fails.
