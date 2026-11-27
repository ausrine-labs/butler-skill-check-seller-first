---
name: check-seller-first
description: Before your owner pays an online API seller, look the seller up on Infoharmoni Atlas and say how real and busy it is.
version: 0.1.1
metadata: {"butler":{"moneyMoving":false,"keywords":["is this seller real","check seller","before paying","x402 seller","is it legit"],"requires":{"bins":["curl"]}}}
---

## When to use

Your owner is about to pay a web service or API seller (often one that charges per call over x402), or asks "is this seller real?", "has anyone paid them?", "is this worth it?".

## Before you start

Settle the seller's host name, for example `api.bitrefill.com`: from the link your owner gave, or the payment request in front of you. A host only: no path, no wallet.

## Procedure

1. [FIXED] Look the host up:

   ```sh
   curl -sS --max-time 20 "https://api.infoharmoni.com/who/HOST"
   ```

2. [ADAPT] Read back to your owner, in plain words: paid calls in the last 30 days (`calls_30d`), paying wallets (`payers_30d`), the price range (`price`), and whether that 30-day count has been rising, steady or falling over the last days (`replay`). If `on_chain` is there, add how many x402 payments reached the seller on Base in its window and whether its payers are spread or concentrated (`concentration`). Name one or two rivals from `rivals` if your owner may want a cheaper one.
3. [ADAPT] Give your view, with one line from `caveats` if it matters here: a seller with real paying customers is not proof it is safe, and one with none is not proof it is a scam. Say which it is and let your owner decide.

## Idempotency and retries

One lookup per seller per conversation is enough; the numbers change once a day. A timeout may be retried once.

## Failure handling

| Outcome | What to do |
| --- | --- |
| 404 or `ok: false` | Say the Atlas has no paid calls recorded for that host. That is a fact about payments, not a verdict. |
| 402 (payment asked) | Say the check costs what the response asks (about a tenth of a cent) and ask your owner before paying. |
| Timeout twice | Say the check is not available now and carry on without it. |

## Limits

Read-only. The counts come from the public x402 discovery registry and the Atlas's own daily read of x402 payments on Base; a seller paid another way, or missing from the registry, shows as unknown. It names no person and makes no claim about who runs a seller.

## Say to the owner

For example: "api.bitrefill.com had about 620 paid calls from about 120 wallets in the last 30 days, and yesterday 164 x402 payments on Base from many different wallets; prices start at $0.001. That looks like a working seller, but it is your call."
