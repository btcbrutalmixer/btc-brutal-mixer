# How to check a bitcoin mixer in five minutes

Most "best bitcoin mixer" lists are affiliate pages with a fee table attached. If you are about to route coins through one, the useful question is not which name ranks first. It is which claims you can check yourself, in five minutes, without an account. [BTC Brutal Mixer](https://btcbrutalmixer.com/) publishes the whole check in public: a live fee, a signed receipt, a signing key bound to the domain in DNS, and a payout you can read on any block explorer. Run the same sequence on any service you are considering, this one included.

## Why five minutes is enough

A mixer asks you to send coins first and trust it afterwards. That order is the risk. Checks 1 through 4 — price and limits, the receipt, the key binding, the status page — all run before the first satoshi moves; creating a request costs nothing. Check 5, the payout, is the one thing you can confirm only after it happens, and it is why the first four matter. The rest is copy.

Imposter websites are one of the most common reported crypto scams, according to the California DFPI's public scam tracker (read December 2026). A clone can copy a logo and a layout. It cannot copy a signing key bound to another domain. That is what the checks below are for.

## The five checks

| # | Check | How to run it | What passing looks like |
|---|---|---|---|
| 1 | Fee and limits | Open the calculator and enter a typical amount | The fee and the minimum/maximum are printed and respond to the amount. No "contact us for pricing" |
| 2 | Receipt | Create a request (moves no coins), then open the machine-readable proof | One file with the order facts, a signature, the signing address and the exact signed string |
| 3 | Key binding | `dig +short TXT _proof.<domain>` | A record carrying the signing address and a signature; the domain itself is DNSSEC-signed |
| 4 | Status page | Open the request link before depositing | The current stage is visible without an account or an app |
| 5 | Payout | Paste the payout transaction into any block explorer | The transaction exists and pays your address; it shares no input with your deposit |

On this service the calculator shows a 0% service fee and a range of 0.0001 to 1,000,000 BTC, the deposit window is 30 minutes, and a signed proof exists from the moment the request is created (values read on 8 December 2026). The status link needs no account, and the payout is an ordinary on-chain transaction.

## What the receipt actually is

The receipt is not a PDF with a stamp. It is JSON: the order facts at signing time, the exact string the signature covers (`canonical`), its SHA-256 (`canonicalHash`), a base64 signature, and the P2WPKH address that produced it. The address is printed on the receipt and published on the proof page. It holds no client funds and is never a payout address.

The chain is short enough to hold in your head:

1. The order facts are written as one canonical JSON string.
2. The string is hashed with SHA-256, so any later edit is visible.
3. The canonical string is signed with the service's Bitcoin message key.
4. The signing address is published on the receipt and the site.
5. The same address is bound to the domain by a signed DNS record that DNSSEC protects.

![Diagram of the proof chain: order facts become a canonical JSON string, are hashed with SHA-256, signed with the service key, printed as an address, and bound to the domain by a signed DNS record](assets/proof-chain.svg)

A promise can be rewritten after the fact. A signature cannot: change one character of the canonical string and verification fails.

## What a receipt does not prove

A signature has a scope, and the scope is the point.

- It is not proof of payment or escrow. It signs the request facts at signing time, not the arrival of coins.
- It does not prove the coins are "clean" or "untraceable". It proves what the service committed to.
- It is not an audit, a licence or a third-party endorsement.
- It does not link the payout to the deposit. In a payout from the service's own stock, there is no on-chain link to find; that absence is the product, not a side effect.

## The DNS part most services skip

A signature proves that a key signed something. It does not prove who owns the key. DNS closes that gap. The `_proof` record contains the domain, the signing address and a signature over both, so the key is tied to the name you typed rather than to a page you happened to open. DNSSEC validation makes a forged answer fail. A separate signed canary record carries an `expires=` date, so you can tell a maintained key from an abandoned one. The commands are on [the proof page](https://btcbrutalmixer.com/proof) and take seconds.

## The rest of the contract

No account and no KYC: the form asks for an amount and a payout address. The flow is fully automatic: no operator, no support desk, no ticket — the only inbox is a security-report dropbox (`security@btcbrutalmixer.com`), published in `/.well-known/security.txt` and not a support channel. The payout is visible on any block explorer, and the deposit window is stated before you send anything. Page source, registration screen, receipt and payout are four checks you can finish in about a minute. The [privacy and proofs](https://btcbrutalmixer.com/safety) page lists what is and is not stored.

This is not a list of virtues. It is a list of things you can confirm or reject without asking anyone.

## Score the service, not the badge

If a service fails checks 2 and 3, its privacy paragraph has no public anchor. "No logs" is a sentence; a signature over the order facts is evidence. If it passes, you know most of what you need before the first coin moves. That is the whole difference between reading a review and verifying a service.

## Where to go next

- [How to verify a bitcoin mixer receipt](verify-bitcoin-mixer-receipt.md) walks the four steps with commands, including the DNS lookup that ties the key to the domain.
- [Bitcoin mixer fees](bitcoin-mixer-fees.md) separates the service fee from the network fee and shows the published fee band read in December 2026.
- [Ten checks before you send coins](bitcoin-mixer-checklist.md) applies the same sequence to a service that is not on this page.
- [CoinJoin or a no-pool mixer](no-pool-vs-coinjoin.md) explains what each model changes for the user, and what it does not.

Check the fee, the receipt, the key, the status page and the payout. Five minutes, no account, nothing taken on faith. Then send coins, or do not.

Brutally clean is a slogan. Brutally verifiable is a test.
