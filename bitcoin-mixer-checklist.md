# Ten checks before you send bitcoin to any mixer

Published mixer lists do one job well: they give you names. In December 2026 the lists read for this article ranked services by fee, Tor support, delay options, output splitting and support desk. Useful criteria, all of them. None of the lists told a reader how to verify a service before sending coins, and most of the advice was red flags rather than tests. This is the test.

Ten checks, each with a pass condition. Apply them to any service, listed or not. Score honestly.

## 1. The fee is on the page and in the calculator

**Do this:** enter a typical amount and watch what changes.

**Pass:** the service fee, the network fee handling, and the minimum and maximum are visible and respond to the amount.

**Fail smell:** a fee that exists only in a blog post, or "contact us" for pricing.

## 2. The limits are stated in bitcoin

**Pass:** a minimum and a maximum in BTC, shown before you commit.

**Fail smell:** "any amount" with no bounds anywhere.

## 3. You can see the model

**Pass:** the page says what happens to your coins. A CoinJoin combines many participants' inputs into one shared transaction; a custodial mixer accepts your coins and returns different coins for a fee. Those are different designs with different tradeoffs, and a service should name its own.

**Fail smell:** "military-grade mixing" with no mechanics at all.

## 4. Try to register

**Pass:** you cannot. The form asks for an amount and a payout address, and nothing else.

**Fail smell:** an email, a password, a "verify your account" step, or a document upload that appears after you start.

## 5. A receipt exists when the request is created

**Pass:** a machine-readable proof with the order facts, a signature and the signing address, available before the payout.

**Fail smell:** a PDF issued after payout, a screenshot, or "contact support for proof".

## 6. The key is public and bound to the domain

**Pass:** the signing address is printed; a DNS TXT record carries the address and a signature over the domain; the domain is DNSSEC-signed. That combination lets you check the receipt against the name you typed.

**Fail smell:** a key that exists only inside the service's own page, or a receipt that can only be checked by the service.

## 7. The status page works without an account

**Pass:** a request link that shows the current stage, deposit, mixing or payout, with no login and no app.

**Fail smell:** progress visible only inside an account dashboard.

## 8. The expiry rule is written down

**Pass:** the deposit window length is stated, and so is what happens if you miss it. Nothing charged, a partial refund, a manual step: any answer is better than silence.

**Fail smell:** you learn the rule after the window closes.

## 9. The page source is boring

**Pass:** the page is largely self-contained. A privacy service that runs ad pixels and third-party analytics on its own form is collecting more than it admits.

**Fail smell:** trackers on the deposit page, or a privacy policy that describes a different product.

## 10. Maintenance is dated and signed

**Pass:** a statement you can re-check later, with a date and ideally a signature. A signed canary record with an expiry date does this well: if it lapses, the key is unmaintained and you can see it.

**Fail smell:** "trusted since 2019" with nothing that can expire or fail.

## How to read the score

- **8–10:** a verifiable service. Start with a small transfer and verify the receipt and the payout before scaling up.
- **5–7:** a partial service. Every missing check is a promise you are accepting on faith.
- **0–4:** marketing. You are not buying privacy; you are betting on a brand.

Two checks carry most of the weight: the receipt and the key binding. A service can buy reviews and copy a design. A clone cannot copy a signing key bound to another domain. If you only have time for two, make them numbers 5 and 6.

## What the lists measure

The December 2026 lists read for this article cover fee, Tor, delays, output options and support. They compare services to each other. They do not help you check one service in isolation, and some are affiliate pages, which is fine as long as you know it. Use the lists to build a shortlist, then run the ten checks before sending anything.

## Score the one you are considering

Take the service you had in mind and give it a point for each pass. A total of six is not a reason to walk away; it is a list of what you are trusting. A total of two is a decision made for you.

If you want to see the checks in practice, run them on [BTC Brutal Mixer](https://btcbrutalmixer.com/) first, then on the service you had in mind. The [proof page](https://btcbrutalmixer.com/proof) shows the receipt and key binding end to end, and [what the service stores](https://btcbrutalmixer.com/safety) covers the privacy side.

A review is an opinion. A check is a fact.
