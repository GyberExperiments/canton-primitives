# Settlement

`daml/OTC/Settlement.daml`

Follows a payment on another blockchain until it has enough confirmations.

```mermaid
stateDiagram-v2
    [*] --> PendingPayment
    PendingPayment --> PaymentReceived: ConfirmPayment
    PendingPayment --> [*]: TimeoutSettlement
    PaymentReceived --> Confirming: AddConfirmation
    PaymentReceived --> [*]: TimeoutSettlement
    Confirming --> Confirming: AddConfirmation
    Confirming --> Completed: last AddConfirmation
    Confirming --> Disputed: DisputeSettlement
    Disputed --> Confirming: ResolveDispute, continue
    Disputed --> Failed: ResolveDispute, stop
    Completed --> [*]: CompleteSettlement
    Failed --> [*]: FailSettlement
```

A dispute can also be raised before the payment is confirmed, and `FailSettlement` works in every status except `Completed`.

## Fields

```haskell
template Settlement with
    settlementId : Text           -- Unique settlement ID
    offerId : Text                -- Related offer ID
    tradeId : Text                -- Related trade ID
    operator : Party              -- Platform operator
    buyer : Party                 -- Buyer party
    seller : Party                -- Seller party
    asset : Asset                 -- Asset being settled
    quantity : Decimal            -- Quantity being settled
    price : Price                 -- Settlement price
    totalAmount : Decimal         -- Total settlement amount
    paymentProof : Text           -- Payment proof hash (SHA-256)
    confirmations : Int           -- Current confirmations
    requiredConfirmations : Int   -- Required confirmations
    status : SettlementStatus
    createdAt : Time
    updatedAt : Time
    completedAt : Optional Time
    deadline : Time               -- Settlement deadline
    extensionCount : Int          -- Max 3 extensions
    auditors : [Party]
```

The operator signs the settlement. The buyer, the seller and the auditors can see it. The contract key is `(operator, settlementId)`.

## Conditions

| What | Rule |
|---|---|
| Total | `totalAmount == quantity * price.rate`, and all three are above 0 |
| Confirmations | Between 0 and `requiredConfirmations` |
| Extensions | Between 0 and 3 |
| Names and proof | The three IDs and `paymentProof` are not empty |
| Deadline | Later than the creation time |
| Completion time | Between the creation and the last update, if set |

## Choices

| Choice | Who | When | Result |
|---|---|---|---|
| ConfirmPayment | buyer | `PendingPayment`, before the deadline, with a transaction hash of at least 32 characters | `PaymentReceived` |
| AddConfirmation | operator | `PaymentReceived` or `Confirming` | One more confirmation, `Completed` at the last one |
| CompleteSettlement | operator | `Completed` | Closed |
| DisputeSettlement | buyer, seller or operator | Any status except `Completed`, with a reason | `Disputed` |
| ResolveDispute | operator | `Disputed`, with a decision | `Confirming` or `Failed` |
| FailSettlement | operator | Any status except `Completed`, with a reason | Closed |
| ExtendDeadline | operator | Fewer than 3 extensions so far | A later deadline |
| TimeoutSettlement | operator | `PendingPayment` or `PaymentReceived`, after the deadline | Closed |

## Limits

- The transaction hash is stored as text. Nobody looks it up on the other chain.
- If a dispute is raised before the payment and resolved with "continue", the settlement goes to `Confirming` without a payment hash from the buyer.
- The reasons for a dispute, a failure and a resolution are not stored.

## Past bugs

- P0-10: `ResolveDispute` accepted every status except `Disputed`. The check was inverted.
- The choices that close a settlement archived it twice and always failed. `ClosingTest.daml` now covers each of them.
