# Payments, funding and recovery

Use the connected tools' current schemas and owned next actions. Preserve
amount, currency, asset, network, recipient, merchant, total debit and expiry.
Do not infer account readiness or spend authority from available balance.

## Balance and history

`get_payment_balance` returns wallet availability; activity is different.
`list_recent_transactions` is paginated agent-scoped workflow activity. Follow
the returned page/cursor unchanged with consistent limits. Even fully paginated
workflow activity can never establish settled spending or remaining allowance.
Purchases, compute, reserves, confirmed fees, refunds and other agents need
their owning operation/accounting reads. State period, timezone and scope;
without those records, report only the visible agent-scoped activity subtotal.
Use the provided money representation and formatter without floating-point
reconstruction. Unknown amounts or currencies remain unknown.

## Start the requested rail

- Crypto transfer: resolve exact recipient/address, network, asset and amount.
  Follow the [Secrets recipient recipe](secrets.md#named-transfer-recipients)
  for named or missing recipients and optional Save after confirmed settlement.
  Use `run_crypto_transfer` with the user's authorized debit and an exact
  supported asset/network selector. For USDC on Base, use `namespace: caip-19`,
  `assetId: erc20:usdc` and `network: eip155:8453` when the connected capability
  advertises that tuple. Pass the same six-decimal USDC quantity for principal
  and maximum debit. For a Relay transfer, use the destination asset for
  principal (satoshis for BTC, wei for Ethereum ETH). When the wallet advertises
  `slip44:60` on `eip155:1` and the user asks for a dollar value in ETH, look up
  a current ETH/USD rate, compute the ETH quantity in wei, and use the normal
  approval to show the quoted total. An explicit total spending cap stays in
  Base USDC units. The wallet supplies the refund address automatically.
  Omit maximum debit for a fee quote in the
  regular approval, or pass the user's exact total Base USDC cap in
  six-decimal units. Use the standard Nuncio payment request when approval
  is required. A matching Auto-Approve rule may approve the transfer within its
  remaining budget. Nuncio pays the network fee on sponsored Base sends.
  Continue the same transfer with `wait_payment` and its `taskId`. When the
  tool returns `foregroundAction: await_settlement_notification`, report that it was sent,
  include its delivery estimate, and finish the task. Delivery or refund
  confirmation comes from the existing operation and its transaction link.
- x402: a price-only request uses `quote_x402_payment`, presents the
  fee-inclusive debit/maximum and expiry, and stops. For an authorized purchase,
  obtain the exact request from current official provider documentation and
  use `run_x402_payment`. Do not pay as a probe or treat a registry description
  or historical token-label error as authority to change the request.
  Validate provider-specific identifiers and units before binding paid input:
  a flight API's airport/location ID is not a city name, and a service duration
  such as five minutes is not its 300-second payment-authorization window.
  Preserve the user's airport scope; do not silently select one airport from a
  multi-airport city. A bound request stays unchanged even when its input is wrong.
  Report an unsupported method as a limitation of that exact endpoint, not proof
  the whole provider is broken. Missing payer allowance/liquidity does not
  authorize a gas top-up, wallet switch or a separate approval transaction.
  After explicit acceptance of a quote, preserve its `acceptedQuoteRef`,
  original clientRequestId and exact request. The execution maximum debit may
  be tightened to the accepted fee-inclusive debit, but must remain at least
  the quoted debit and no greater than the preview maximum. Expired or changed
  terms require a fresh preview and acceptance before execution.
  The current price preview accepts GET with no request body. For example,
  set `httpRequest` to
  `{requestVersion: 1, url: "https://seller.example/quote", method: "GET", headers: {}, body: null}`
  using the actual documented seller URL and headers, plus a stable
  `clientRequestId`. If that request cannot be previewed, report the available
  pricing evidence and stop there. For approved paid calls, use the exact
  documented request and a fee-inclusive limit in USD atomic units. An absent
  body is `null`; an explicitly empty body is a Base64 body with empty content.
  A private purchase result requires the supported continuation for that
  owner and operation.
- Browser: `begin_checkout_task` binds the exact intended checkout; it
  neither opens nor controls the merchant page. Follow [browser execution](browser.md)
  for preparation, saved/current-run ordinary values, filling and observation.

Continue each payment run with `wait_payment` using its exact returned `taskId`,
cursor and next action. Request, task and operation statuses describe their own
records; one record’s status does not establish another’s outcome. Approval and policy checks are owned by that run.
Do not ask for a redundant chat confirmation before or after Nuncio's
approval, repeat an approval, or replace it with a generic action request.
The host's own permissions and required confirmations still apply.

Answer side questions about a pending approval before waiting again. Keep
the exact request and resume with the returned task ID and cursor. A timeout,
interruption, or unavailable link calls for reading the same request or run.
An activity link cannot stand in for the approval link.

## Choose a checkout card

An owned issued Nuncio and a personal card saved as `payment.saved_card` in
Secrets are separate sources. Check `cardGuidance` for issued card availability
and use the masked card metadata and “When to use” description from Secrets.
On `run_browser_payment`, rank preferences with `cardPreferenceOrder`, using
`{ kind: "aftercard" }` or `{ kind: "saved_card", itemId }`. Normally rank an
eligible issued card first. Use `cardChoice` only for a choice the user already
made. The payment approval shows the available cards and lets the user change the
recommended card. Present the exact returned request and continue the same run
with `wait_payment`.

If there is no issued or saved card, present the secure Add personal card form
returned by the run. Its displayed purchase terms and approval button cover that
checkout. The owner can separately choose **Save this card**. When the run returns
`state: "input_required"` for new or missing card details, present the existing
`cardInputRequest` and use `wait_payment` with the same `taskId` after submission.
Show a separate payment approval only when the run returns one. A retry uses the
same saved decision and bound card.
Keep PAN and CVV in the protected form and scoped browser output, never chat or
generic Secrets materialization.

For `fundingSource: external_card`, the personal card funds the merchant directly.
The purchase does not require or debit Nuncio wallet principal; normal spend
limits and payment approval still apply. A visible order confirmation can complete
the merchant workflow while issuer settlement remains **unverified**. Report that
distinction. Include this exact value-free evidence when recording a confirmed
order on the original submitted attempt. Put this object inside `valueFreeEvidence`:

```json
{"merchantConfirmation":{"kind":"order_confirmation","executionAttemptId":"<original attempt UUID>","merchantDomain":"<exact checkout host>","amount":{"quantity":"1250","scale":2,"currency":"USD"},"orderReference":"<visible order ID>","visible":true}}
```

Use the observed amount, currency and order reference. Missing or mismatched
evidence remains unresolved; a success flag alone is insufficient. An uncertain
click keeps `submission_unknown` even if an order later appears; follow the same
attempt's recovery and never submit again to obtain better evidence.
For a pending personal-card result, continue observing that checkout. Record a
later confirmation on the same attempt and `clientResultId`, preserving the
original `clicked` and `submitted` facts, then use `wait_payment` to recover the
same operation. Personal cards have no Nuncio issuer-settlement notification.

## Funding

Start with the tool for the requested funding intent; balance and method
discovery are not prerequisites for these composed actions.

| Request | Action |
| --- | --- |
| Generic “top up”, or show/open the top-up view | `show_topup` once; follow its returned view/link. |
| A funding link | `create_topup_link` once; share its signed-in wallet URL. |
| Available direct funding method | `list_funding_methods` returns native USDC on Base. |
| The wallet deposit address | `request_topup_addresses` with `asset: "USDC"` or without `asset`, using a stable `requestKey`. |
| Funding from another asset | Open the wallet top-up page to check supported conversions and get a quote. |

For a hosted-chat how-to-top-up support question, follow the host's funding
handoff: share the Base USDC address when the wallet is ready and provide the
top-up link. This support question needs no separate balance read.

When `show_topup` returns `appUrl`, share that signed-in wallet URL once.
Label the wallet address as native USDC on Base. If a request specifies a
different asset or network, preserve that distinction and identify a conversion
link as a separate option. Use `request_funding_address` when the flow already
has the exact asset namespace, ID and network, and preserve that tuple and its
`idempotencyKey` on recovery.

Use the wallet balance or the exact deposit record to verify funds. An address,
opened link or changed balance alone does not establish settlement of a specific
deposit.

When the owning run reports required funding, retain its existing `fundingGate`
and any returned approval/request. State the verified shortfall. Reuse only an
actually returned request/link and an explicitly supplied deadline; the gate’s
amounts/status alone contain neither. If the result reports a missing/failed
approval handoff, follow that blocker and reason without manufacturing a link,
deadline or replacement approval. Use `show_topup` only when the owning next
action directs it or the user requests standalone funding. A pending manual
approval still needs its recorded decision; a deposit does not approve it.
After timeout or expiry, read that same run/request; elapsed time never permits
replacement.

| Observed condition | Continuation |
| --- | --- |
| Customer balance shortfall | Follow the gate’s exact amounts and the returned continuation. Reuse a request/link/deadline only when actually supplied. Preserve partial funding and any pending approval. |
| Payment service unavailable | Report the service blocker and follow the returned recovery action. |
| Funding settled and the service returns a resumable operation | Verify the same owner, recipient/merchant, money, unexpired approval and absence of prior submission; resume only that returned operation as directed. Funding alone grants no replay or new spending authority. |
| `foregroundAction: await_settlement_notification` | End foreground polling and report the submitted/pending outcome once. Retain the same operation for the service notification or a later requested status read. |
| Dispatch or merchant submission uncertain | Recover/reconcile the same operation; do not resume its submission or create a replacement. |

A spend-limit block follows its returned policy action. An idempotency
conflict needs the existing operation and its original input; a new key
could create another payment. Distinguish a reported absent operation from
an unknown creation outcome, and follow the returned recovery in either case.

## Observe and recover the same operation

Use `get_payment_operation` for the exact payment and
`reconcile_payment_operation` only as directed for that operation. Do not
repeat a possibly dispatched transfer, purchase or merchant submission after
a timeout, missing output or unclear result. Preserve all operation, session,
request, approval, run and idempotency identities and unchanged retry input.

For browser results, inspect the live page and use
`record_browser_payment_result` on the original attempt as its current schema
requires. Check the original operation for its recorded evidence and current
state. Report merchant confirmation, provider processing and durable settlement
as separate observations. Verified purchased output belongs to the user; deliver
it through the [result procedure](#deliver-the-purchased-result).

Follow current financial and cleanup state. The legacy `freshStartAllowed`
summary alone is not task-wide permission. A separately requested additional
purchase must explicitly authorize possible duplicate charges, use fresh
identities and satisfy normal balance/approval limits. A service result that
disallows fallback cannot be bypassed by another route or client.

An `invalid_payment_run_failure` with `durableState: unknown` establishes no
payment outcome. Keep the same run/client request identity and follow its
next action to repair the existing connection or check that payment's status.
A malformed or lost response is neither a balance shortfall nor permission for
a replacement.

User cancellation preempts further payment actions. Use
`cancel_checkout_task` for the exact workflow and follow cleanup and
same-operation reconciliation. Cancellation is not proof of refund, release
or settlement. Report preserved recovery state honestly and continue normal
browsing or independently authorized work when available.

### Close a terminal checkout failure

Before ending the turn after a failed checkout, check the exact checkout and
its payment operation. A staged card or a checkout ready for the host browser
still has a next step. Continue the approved checkout while that step is
available. Preserve an actionable approval, funding or verification step,
and reconcile possible submission on the same operation. If a payment or
merchant failure leaves a safe, authorized continuation, follow it.

When the exact checkout cannot proceed before submission, or the payment
definitively failed, and no authorized continuation remains, close the open
checkout with `fail_checkout_task` before giving the final reply. Use the
checkout's payment task ID, a stable idempotency key, a failure code, and
the verified reason in the failure message and summary. Follow the returned
cleanup disposition and next action. When the result confirms workflow
`error` and no remaining recovery, report that the task failed and say why.
Keep an uncertain or recoverable operation on its existing path, and
preserve any terminal outcome already recorded.

To describe an old payment as safely released for replacement, read its current
closed workflow and require `cleanupDisposition: released_pre_submit` or
`released_after_failure`, `settlementStatus: not_started` or `failed`, and
`nextAction: none`. Failure/expiry alone proves no release. These facts do not
authorize new spending or release another operation's hold. Other cleanup
variants follow their actual service continuation; do not infer a usable branch
from a legacy description or schema mismatch.

The explicit `released_platform_liability` disposition is different: when the
workflow is canceled, the operation is `written_off` (reported as
`CARD_CANCELLATION_WRITTEN_OFF`) and `nextAction: none`, the customer's hold was
released and Nuncio assumed the unresolved cost. Issuer settlement can remain
pending. Report those facts, never a verified decline or pre-submit release.
Keep the old attempt closed. Before a fresh purchase, verify merchant failure
and no booking, then follow the service's allowed continuation with fresh exact
approval, budget and funding checks; this release does not reset spending limits.

For x402 `upto`, the approval maximum is a ceiling; the verified
`amounts.customerDebit.actual` is the charge. Zero actual debit plus confirmed
reserve release means no charge. Financial settlement and product fulfillment
can differ: settled money with missing/unverified output needs same-operation
support/retrieval, never another purchase. A seller continuation needs its
documented exact endpoint, method and complete inputs; do not probe an invented
order/invoice route or construct private signatures.

## Deliver the purchased result

Present the integrity-verified original before an optional summary:

| Returned output | Presentation |
| --- | --- |
| `deliverable.json` / `.text` | Meaningful seller JSON or bounded text. |
| Image / binary attachment | The host's image/file output; never dump Base64 or invent a public URL. |
| Purchased license, eSIM QR/LPA or API credential | Deliver privately to its owner: this is the purchased product even if fields are called `credentials`, `key` or `token`. |
| Explicit seller bearer/continuation capability | Keep private; use only its supported continuation to retrieve the product. Show the final deliverable, not that capability. |

Retain media type, length, digest and expiry with the result; report an integrity
or ownership mismatch rather than reconstructing output. For a completed x402
run, `wait_payment({taskId, timeoutMs: 0})` retrieves the same original without
paying. An embedded `aftercard` resource URI identifies returned bytes; it is not
a browser URL or a separate resource-read endpoint. Keep already retained output
available even if a continuation expires. Receipt attachment follows
[accounts](accounts.md#receipts-and-invoices) on the same payment operation.
