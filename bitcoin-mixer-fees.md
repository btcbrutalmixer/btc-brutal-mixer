# Bitcoin mixer fees: what 0% covers, and what it still costs

A fee badge is the easiest number to compare and the easiest to misread. [BTC Brutal Mixer](https://btcbrutalmixer.com/) charges 0% as a service fee, and that number is real. It also does not make a transfer free. Two different fees move every Bitcoin payment, and only one of them belongs to the mixer. This page separates them, shows the published band for the category in December 2026, and explains why two percentages are rarely comparable.

## Two fees, not one

- The **service fee** is what the mixer keeps for its work. A percentage, a flat amount, or zero.
- The **network fee** is what Bitcoin miners charge to include a transaction in a block. It exists whether or not a mixer is involved, and it rises when blocks are full.

A service can handle the network fee in different ways: charge it separately, roll it into the quoted service fee, or absorb part of it. None of these is dishonest by itself. The problem starts when the two are mixed in a single badge. "0% plus a network markup" and "1% with network included" can end up close, or far apart, on the same transfer size.

So compare the total cost of a specific transfer, not a headline percentage. And check what the percentage applies to.

## What 0% means here

On this service the live calculator shows a 0% service fee. In practice:

- The fee is zero on the amount you send, from the minimum to the maximum shown in the calculator.
- There are no account fees, because there is no account: no registration and no plan.
- The limits are displayed live: 0.0001 to 1,000,000 BTC when this was written in December 2026.
- The deposit window is 30 minutes. If it closes unused, nothing is charged.
- The exchange rate is not fixed. The estimate shown before you submit is informational; the payout depends on the rate at execution.
- The Bitcoin network fee still applies. Moving coins on-chain costs something, and 0% does not change that.

That last point is the one most "0% fee" headlines leave out. The service takes nothing; the network still charges for block space.

## What the total cost line means

The calculator prints two numbers and they measure different things. Keep them apart.

- The **service fee** is the 0%. That is the share the mixer keeps on top of the transfer: nothing.
- The **total cost** line — about 1.48% on a 0.01 BTC transfer when the panel below was captured on 7 December 2026 — is what it costs to execute the transfer itself: the network fees and conversion costs required to move the coins through the route and deliver BTC to the payout address. It is not a commission.

On 0.01 BTC the calculator showed 0.0098525 BTC received. The difference between the two is that execution cost, printed before you commit. The line moves with the rate, so your number will differ; the point is that it is shown separately instead of hiding inside a percentage badge.

![The live calculator panel with 0.01 BTC entered: the receive amount, the total cost line and the BTC limits, captured 7 December 2026](assets/calculator.png)

## The published band, December 2026

These are service fees as published on the providers' own pages, read on 7 December 2026. They are observations, not a ranking, and pages change.

| Service (page read) | Published service fee | Notes on the page |
|---|---|---|
| bittumbler.io/fees | 0.1% | Calls it the lowest verified rate; says network fee is included in the service fee |
| chipmixer.co | 1% flat | 0.001–25 BTC, "no hidden charges" advertised |
| inmix.io | 1.2–1.5% in the quoted example; page states a 1–3% range | Minimum 0.001 BTC |
| coinjoin.app | — | Under construction; 404 on re-check 8 December 2026 |
| Whir (via a December 2026 list) | 1% | Listed as "with additional network fees" |

The published service fees on the pages read for this article ranged from 0.1% to 3% in December 2026. One page also framed its rivals at 1.5–5%; that is sales copy, not an observed quote. None of the pages read for this article offered a 0% service fee. In this category, 0% is an outlier, not a table stake.

That does not make it the best deal by itself. A cheap percentage with a poor rate or an unusually large minimum can cost more than a higher percentage on a clean quote. Which brings us to the comparison problem.

## Why percentages are not comparable

- **Percentage of what?** The amount sent, the amount received, or the difference between them. The same number means different things.
- **Network fee in or out?** One page rolls it in; another adds it on top; a third does not say. The visible percentage hides the difference.
- **Minimums and maximums.** A 0.1% fee with an unusual minimum can be expensive for small transfers.
- **Fixed or floating rate.** A fee table says nothing about the exchange rate applied to your coins.
- **Flat versus percentage.** A flat fee is cheaper on large amounts and worse on small ones.

The only honest comparison is a quote for the amount you actually intend to send, read on the same day, with the fee and the network cost both visible.

## The fee you can check

A static fee table is copy. A calculator is a quote. Enter an amount and see whether the number moves: fee, amount received, minimum and maximum. If the page only prints a badge, you are comparing marketing, not pricing. When the fee is 0%, the useful part of the calculator is the limit and the receive amount, because those are what the network and the rate actually do to your coins.

Run that check on this service and on any other. It takes less time than reading a comparison article, including this one.

## The short version

A 0% service fee means the mixer takes nothing. It does not mean the transfer is free, because the Bitcoin network still charges for block space. Compare the total for your amount, confirm whether the network fee is included, check the limits, and treat the exchange rate as part of the price. The [three-step flow](https://btcbrutalmixer.com/how-it-works) explains where each fee appears before you send anything.

Zero is a number. A quote is evidence.
