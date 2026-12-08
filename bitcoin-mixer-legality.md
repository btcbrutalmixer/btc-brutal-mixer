# Is a Bitcoin mixer legal? The record, case by case

The question asks for yes or no. The U.S. record answers with a distinction: the business of mixing is regulated, and every charge in it lands on the operator. No statute in the record bans the act of mixing.

Legal is not the same as right. [BTC Brutal Mixer](https://btcbrutalmixer.com/) publishes its terms before a coin moves: 0% service fee, a 30-minute deposit window, and a signed receipt for every request. Those are things to check, not a legal status.

The status is what follows. It is narrower than "legal everywhere", and stronger, because each part has a date, a document and a case posture. This article walks the documents that matter, then separates what they decided from what they did not.

## The regulator regulates the business

In 2019 FinCEN clarified that mixers and tumblers of convertible virtual currency are money transmitters under the Bank Secrecy Act. That means registration, an anti-money-laundering program, and recordkeeping. Not a ban. A duty on the business.

The first large bill arrived in October 2020: a [$60 million civil penalty](https://www.fincen.gov/news/news-releases/first-bitcoin-mixer-penalized-fincen-violating-anti-money-laundering-laws) against the operator of Helix, who ran it as an unregistered money services business from 2014 to 2017. Helix was associated with wallet addresses that sent or received more than $311 million, across over 1,225,000 transactions. The same operator was prosecuted for conspiracy to launder money and for running an unlicensed money transmitting business. Read the charge again: unlicensed transmission, not the act of mixing.

ChipMixer followed in March 2023. DOJ [charged its operator](https://www.justice.gov/archives/opa/pr/justice-department-investigation-leads-takedown-darknet-cryptocurrency-mixer-processed-over-3) with money laundering, operating an unlicensed money transmitting business, and identity theft. The service had processed more than $3 billion; Germany seized its back-end servers and more than $46 million in cryptocurrency. The complaint's point was not that customers used a mixer. It was that the operator skipped FinCEN registration and collected no identifying information.

The pattern repeats. The Secret Service's [May 2025 advisory](https://www.secretservice.gov/sites/default/files/reports/2025-06/Public-Alert-Cryptocurrency-Mixing.pdf) states the test in one sentence:

> It is a crime to operate a mixer with the knowledge that it is processing illicit funds.

Operate. Knowledge. Those are the two words that carry the charge.

| Case | Year | Who was charged | Theory |
|---|---|---|---|
| Helix | 2020 | operator | unregistered money transmission; laundering conspiracy |
| ChipMixer | 2023 | operator | unlicensed money transmission; money laundering; identity theft |
| [Samourai](https://www.justice.gov/usao-sdny/pr/founders-and-ceo-cryptocurrency-mixing-service-arrested-and-charged-money-laundering) | 2024 | co-founders | money laundering |
| [Blender / Sinbad](https://www.justice.gov/usao-ndga/pr/operators-cryptocurrency-mixers-charged-money-laundering) | 2025 | operators | money laundering |

## Sanctions are a different instrument

In August 2022 OFAC [designated Tornado Cash](https://home.treasury.gov/news/press-releases/jy0916) under Executive Order 13694, as amended. The designation blocked the entity's property and prohibited U.S. persons from dealings involving it. Treasury said the service had laundered more than $7 billion since 2019.

Then the ground moved. On 26 November 2024 the [Fifth Circuit held](https://www.ca5.uscourts.gov/opinions/pub/23/23-50669-CV0.pdf) that Tornado Cash's immutable smart contracts are not the "property" of a foreign national or entity, and that OFAC "overstepped its congressionally defined authority." The court reversed and remanded. On 21 March 2025 [Treasury removed the sanctions](https://home.treasury.gov/news/press-releases/sb0057), citing its review of the legal and policy issues.

The lesson is not that sanctions were imaginary. It is that a sanction attaches to a named service, and its legal basis can be litigated. For a customer, the exposure is dealing with the named service while it is blocked, not the word "mixer" on a website.

## The 2026 position

Two documents from 2026 changed the tone. In March, Treasury's [report to Congress](https://home.treasury.gov/system/files/246/GENIUS-Act-Illicit-Finance-Innovation-Congressional-Report-March-2026.pdf) under the GENIUS Act said:

> Lawful users of digital assets may leverage mixers to enable financial privacy when transacting through public blockchains.

The same report keeps the other side in view: at least $2.8 billion stolen by North Korea-linked actors between January 2024 and September 2025, and roughly $1.6 billion in deposits that bridges received from mixing services since May 2020. Acknowledgment, not amnesty.

In October 2026 FinCEN [withdrew its 2023 proposal](https://www.fincen.gov/news/news-releases/fincen-announces-withdrawals-proposed-digital-asset-related-rules) for a special measure on convertible virtual currency mixing, along with its unhosted-wallet proposal. The proposal had never taken effect. The 2019 registration framework did not move.

Read together, the U.S. position in 2026 is recognizable: mixing is a regulated business with lawful customers, not a banned category.

![Timeline of the U.S. record: FinCEN guidance in 2019, the Helix penalty in 2020, Tornado Cash sanctions in 2022, ChipMixer charges in 2023, the Fifth Circuit ruling in 2024, the delisting and the Secret Service advisory in 2025, and the Treasury report with the FinCEN withdrawal in 2026](assets/enforcement-record.svg)

## What the record did not decide

| Decided | Not decided |
|---|---|
| A mixer that accepts and transmits coins is a money transmitter | That a customer must register or file |
| An operator can be charged for unlicensed transmission or laundering | That using a mixer is itself a crime |
| OFAC can block a named service's property, subject to court review | That mixing software is always sanctionable |
| Treasury acknowledges lawful privacy use | That every mixer is lawful, or that coins come out clean |
| A signed receipt proves the request facts | That the request is legal in your jurisdiction |

The last row matters for this service. A signed receipt proves what was requested and when. It does not prove the coins are clean, the payout is untraceable, or the transaction is lawful where you live. Those are separate questions with separate evidence.

## Four checks on the service, not the category

1. **Search the sanctions list.** Look up the service name and the addresses it gives you on OFAC's SDN list. A blocked service is where a customer inherits the operator's problem.
2. **Read the terms.** A service that publishes its fee, its window and its expiry rule is checkable. One that publishes nothing is not automatically illegal; it is unverifiable.
3. **Check what it asks for.** No account and no documents are a privacy choice, not a legal status. Do not confuse the two.
4. **Verify the receipt.** Every request here carries a signed proof: the request facts, a signature, and the signing address published on the [proof page](https://btcbrutalmixer.com/proof). Run the check before the next deposit, not after a dispute.

A receipt does not make a service lawful. It makes the facts checkable, which is what a dispute or an auditor asks for first.

## The map in one paragraph

The act of mixing has no statute against it in the record read here. The business of mixing is regulated, and the sanctions instrument can name a service. That gives three positions: operator, service, customer. The cases charge the first, the list targets the second, and the third is you.

This is general information, not legal advice. Tax and reporting rules depend on where you live and what you do with the coins. The short version on the site is on the [legality page](https://btcbrutalmixer.com/legality).
