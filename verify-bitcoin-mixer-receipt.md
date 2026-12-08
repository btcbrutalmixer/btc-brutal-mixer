# How to verify a bitcoin mixer receipt

A "signed receipt" is easy to print and hard to argue with, which is exactly why the phrase is everywhere. The only part that matters is whether you can check the signature yourself. The [BTC Brutal Mixer](https://btcbrutalmixer.com/) receipt uses ordinary Bitcoin message signing: one address, one base64 signature, one exact string, one verification. Below is the entire path, including the DNS record that connects the key to the domain. If the signature verifies, the receipt is evidence. If it does not, the receipt is decoration.

## What is inside the machine-readable proof

The status page offers a signed order proof, and the same data is available as JSON. Two fields do the work:

- `canonical` is the exact string the signature covers. Do not reformat it, do not add whitespace, do not rebuild it from the receipt by hand.
- `canonicalHash` is the SHA-256 of that string in UTF-8, so you can detect any edit before you even check the signature.

The facts inside the signed string are the order parameters at signing time: the request id, creation time in UTC, amount, service fee, deposit address, payout address, the end of the deposit window, and the status when the receipt was signed. The live status link remains authoritative for progress. The signature locks the start, not the journey.

The proof block carries the scheme (`bitcoin-message`), the signing address, the base64 signature, and both fields above. The signing address is a P2WPKH mainnet address; it holds no client funds and never appears in a payout.

## Step 1 — hash the exact string

Download `proof.json` from the request, or copy the `canonical` value without touching it. With `jq` on the file:

```sh
jq -j '.proof.canonical' proof.json | sha256sum
```

`-j` prints the raw string with no trailing newline, which is required: a newline changes the hash. The output must equal `proof.canonicalHash`. If it does not, the file was edited after signing, and there is nothing else to check.

On Windows, run the same line in WSL, or use any tool that hashes the UTF-8 bytes exactly as they appear.

## Step 2 — check the signature

The signature is the standard Bitcoin `signmessage` format: an address, a base64 signature and the exact message. One limitation matters before you pick a tool. Bitcoin Core's [`verifymessage`](https://developer.bitcoin.org/reference/rpc/verifymessage.html) verifies message signatures for legacy `1...` addresses only; for a segwit `bc1...` address it stops with the error `Address does not refer to key`, not `true` or `false`. The receipt here is signed by a P2WPKH (`bc1...`) address, so the Core call cannot check it — use a verifier that supports bech32.

Paste the address, the signature and the canonical string into a bech32-aware verifier. [verifybitcoinmessage.com](https://verifybitcoinmessage.com/) is one such tool and confirms compatibility with bech32 addresses. The result must be `true`. The verifier is neutral software, not an auditor, and it does not endorse the service; it only answers whether the signature is valid.

If you have Bitcoin Core and the receipt ever carries a legacy address, the same check fits one command:

```sh
bitcoin-cli verifymessage "$(jq -j '.proof.address' proof.json)" \
  "$(jq -j '.proof.signature' proof.json)" \
  "$(jq -j '.proof.canonical' proof.json)"
```

Either way, use the address printed on the receipt: if the address in the JSON differs from the one on the page, stop and treat the proof as unverified.

## Step 3 — compare the facts with your order

A valid signature over the wrong facts is still the wrong receipt. Check the amount, both addresses, the window end and the status against what you submitted and what the status page shows. This is the step that catches a receipt copied from another order. One changed character and step 2 fails; one changed order and step 3 fails.

## Step 4 — bind the key to the domain

A signature proves a key signed. It does not prove the key belongs to the site you are on. That link is published in DNS:

```sh
dig +short TXT _proof.btcbrutalmixer.com
```

The record carries the version, the domain, the signing address and a signature over everything before the `sig=` field. Drop the trailing `sig=` field; the remaining string is the exact message the signature must verify against, with the same address. A record that verifies ties the key to `btcbrutalmixer.com`, not to a lookalike page.

Two follow-ups make the binding stronger:

```sh
dig +dnssec btcbrutalmixer.com
dig +short TXT _canary.btcbrutalmixer.com
```

The first shows the `ad` flag from a validating resolver, which means the domain is DNSSEC-signed. The second is a signed canary with `issued=` and `expires=` dates. If the current date is past `expires=`, the key has not been re-confirmed; treat it as unmaintained until it is.

![The Verify block on the proof page: DNSSEC, key binding, canary, issuance limits, and the last checked date, with copyable dig commands](assets/proof-verify.png)

## Why the DNS step is rare

In the mixer pages read for this article in December 2026, at least one service offered a signed receipt, and none published a signing key bound to its own domain in DNS. A receipt without a key binding proves that somebody signed something. It does not prove that the site in front of you owns the key. The binding is what survives a clone, a redesign or a change of hosting.

## What the receipt does not prove

- It is not proof of payment and not escrow. It signs the request facts at signing time, not the arrival of coins.
- It does not prove the coins are clean or the payout untraceable.
- It is not an audit, a licence or a third-party certification.
- It does not link the payout to the deposit. In a payout from the service's own stock, there is no shared input to follow; that is the point, and you confirm it on an explorer rather than in the receipt.

## Verify one before your next deposit

If you already have a request, its status page carries the proof. If not, the four steps and the signing address are published on the [signed order proofs page](https://btcbrutalmixer.com/proof), and the key and operating principles are on the [about page](https://btcbrutalmixer.com/about). Run the four steps once. A service that cannot survive that test is asking for your trust instead of earning it.

A signature is binary. That is its value.
