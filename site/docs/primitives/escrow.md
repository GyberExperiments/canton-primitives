# Escrow

`daml/OTC/Escrow.daml`

A deposit between a buyer and a seller. A neutral arbiter decides disputes.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Deposited: Deposit
    Created --> [*]: CancelEscrow or AutoExpire
    Deposited --> Deposited: PartialRelease
    Deposited --> [*]: Release, Refund or AutoExpire
    Deposited --> Disputed: Dispute
    Disputed --> Arbitrated: Arbitrate
    Arbitrated --> [*]: ExecuteArbitration
```

## Fields

```haskell
template Escrow with
    escrowId : Text               -- Unique escrow ID
    offerId : Text                -- Related offer ID
    tradeId : Optional Text       -- Related trade ID
    operator : Party              -- Platform operator
    buyer : Party                 -- Buyer (depositor)
    seller : Party                -- Seller (recipient)
    arbiter : Party               -- Neutral arbiter
    asset : Asset                 -- Asset in escrow
    amount : Decimal              -- Amount to be held
    depositedAmount : Decimal     -- Amount actually deposited
    releaseConditions : Text      -- Conditions for release
    refundConditions : Text       -- Conditions for refund
    status : EscrowStatus         -- Current status
    createdAt : Time
    updatedAt : Time
    deadline : Time               -- Escrow deadline
    extensionCount : Int          -- Deadline extensions used
    maxExtensions : Int           -- Max allowed extensions (default 3)
    disputeReason : Optional Text
    arbitrationDecision : Optional Text
    arbiterFavorsBuyer : Optional Bool
    auditors : [Party]
```

The operator signs the escrow. The buyer, the seller, the arbiter and the auditors can see it. The contract key is `(operator, escrowId)`.

## Conditions

| What | Rule |
|---|---|
| Amount | Above 0 |
| Deposited amount | 0 while `Created`, the full amount while `Deposited`, never more than the amount |
| Names and conditions | `escrowId`, `offerId`, `releaseConditions` and `refundConditions` are not empty |
| Deadline | Later than the creation time |
| Extensions | No more than `maxExtensions` |

## Choices

| Choice | Who | When | Result |
|---|---|---|---|
| Deposit | buyer | `Created`, before the deadline, full amount, with a proof | `Deposited` |
| Release | buyer or operator | `Deposited`, with a proof | Closed in favour of the seller |
| PartialRelease | buyer or operator | `Deposited`, part of the amount, with a proof | A new escrow for the remainder |
| Refund | seller or operator | `Deposited`, with a reason | Closed in favour of the buyer |
| Dispute | buyer or seller | `Deposited`, with a reason | `Disputed` |
| Arbitrate | arbiter | `Disputed`, with a decision | `Arbitrated` |
| ExecuteArbitration | operator | `Arbitrated` | Closed as the arbiter ruled |
| CancelEscrow | buyer, seller or operator | `Created`, with a reason | Closed |
| ExtendDeadline | operator | Extensions left | A later deadline |
| AutoExpire | operator | `Created` or `Deposited`, after the deadline | Closed |

## Limits

- Closing an escrow does not record who received the money, and no money moves. Your application makes the transfer and keeps the record.
- `AutoExpire` can also close a deposited escrow. Decide in your application who gets the deposit back.
- `PartialRelease` cannot release the full amount. Use `Release` for that.

## Past bugs

- P0-11: `Arbitrate` accepted every status except `Disputed`. The check was inverted.
- P0-12: `ExecuteArbitration` had the same inverted check and ignored the arbiter's ruling.
- The choices that close an escrow archived it twice and always failed. `ClosingTest.daml` now covers each of them.
