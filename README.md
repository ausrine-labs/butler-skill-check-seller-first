# check-seller-first

A Butler skill: before your owner pays an online API seller, look the seller up on
[Infoharmoni Atlas](https://atlas.infoharmoni.com) and say how real and busy it is.

- **Reads only.** It never pays, signs or moves money (`moneyMoving: false`).
- **One call:** `GET https://api.infoharmoni.com/who/<host>`. It returns paid calls and
  paying wallets over 30 days, the price range, the 30-day trend, rivals and, where we
  have it, the seller's x402 payments on Base.
- **No verdicts.** Busy is not proof of safe; quiet is not proof of scam. The skill says
  so to the owner every time.
- **Free during the trial.** If the check ever asks for payment (HTTP 402), the skill asks
  the owner first.

Maintained by Infoharmoni (GitHub: ausrine-labs). Questions or problems: open an issue here.

License: MIT (see LICENSE).
