# CoinJoin or a no-pool mixer? What actually changes

"Mixer" is one word for at least three different designs, and most guides quietly assume the first two. If you have read that a mixer pools coins, matches peers and waits for a round, you have read about CoinJoin or a custodial pool. A no-pool payout works differently. [BTC Brutal Mixer](https://btcbrutalmixer.com/) runs that third model, and this page separates what each design actually changes for the person sending coins.

## Three designs behind one word

**CoinJoin.** Many participants' inputs are combined into one shared transaction, with outputs built so that no input can be paired with a specific output. It is collaborative: you need peers or a coordinator, and a round has to happen. The coins never sit in a service's custody, but the transaction itself contains everyone in that round.

**A custodial pool.** The service accepts your coins and returns different coins for a fee, as Coinbase's explainer describes the centralized model. The payout comes from funds the service controls. The queue, the liquidity and the operator are all part of the design, and you are trusting the operator while the coins are in its hands.

**A no-pool payout.** One request runs on its own. There is no shared transaction, no matched peers and no round to wait for. The payout is sent from the service's own wallet stock in a separate transaction, so the deposit and the payout never appear in the same transaction. That is a payout model, not a claim of magic: the outcome you care about is the missing on-chain link, and you can check it on an explorer.

## Side by side

| Question | CoinJoin | Custodial pool | No-pool payout |
|---|---|---|---|
| Who else is in the transaction | Other participants in the round | Only the service | Only the service |
| Coordination needed | Peers or a coordinator, one round | A pool with liquidity | None; each request runs alone |
| Amounts | Outputs are built to equal values, so large amounts are split | Usually any amount within limits | Any amount within limits, one request |
| What the chain shows | Inputs and outputs in one shared transaction | A payout from service-controlled funds, no shared transaction with your deposit | A payout from service-controlled funds, no shared transaction with your deposit |
| What analysis can use | Equal-value and timing heuristics inside the round | Timing and amount correlation | Timing and amount correlation |
| What you wait for | The next round | Pool availability | Nothing |
| Where trust sits | Coordinator or wallet software | The operator holding the pool | The operator sending the payout |
| Failure mode | No round, or a weak round | Custody and liquidity risk | Custody risk (the same as any payout service) |

The table is deliberately unflattering to all three. Every model has a trust assumption, and none of them promises untraceability on its own.

![Diagram comparing a CoinJoin round, where many inputs share one transaction, with a no-pool payout, where the deposit and the payout are separate transactions](assets/no-pool-vs-coinjoin.svg)

## What each model changes for you

**The anonymity set.** In a CoinJoin the set is the other participants in the round. In a separate payout the set is not a round at all; the link is broken by the payout coming from the service's funds. That changes what analysis has to work with. CoinJoin invites equal-output and round-timing heuristics. A separate payout invites timing and amount correlation. Neither design erases the fact that you deposited and later received coins; they change what an observer can tie together.

**The waiting.** CoinJoin needs a round and peers. A custodial pool needs liquidity. A no-pool payout starts when your deposit confirms and does not coordinate with anyone else. If your threat model includes "I do not want to wait for strangers", this is the practical difference.

**The amounts.** CoinJoin outputs are constructed as equal values, which is what makes the shared transaction work and also means larger amounts are split into several outputs. A separate payout has no such constraint, so the amount you request is the amount that arrives, within the service limits.

**The custody.** Both a custodial pool and a no-pool payout hold your coins between deposit and payout. CoinJoin does not. That is the real trade: CoinJoin removes custody but adds coordination, while a payout service removes coordination but asks you to trust it for the duration of the request.

## The outcome is not the method

"No on-chain link between deposit and payout" is the outcome most people actually want. A shared pool is one method for getting there; a separate payout is another. The mistake is treating the method as the goal, or assuming every mixer is a pool because the guides describe pools.

Ask a service two questions: which model does it run, and what can you check afterwards? The first is a sentence. The second should be a payout you can read on a block explorer, with no shared input to your deposit, plus a receipt that ties the order facts to a published key. If a service cannot answer the second, the model does not matter much.

## Pick by threat, then verify

If you want a collaborative transaction and can wait for a round, CoinJoin fits. If you want a single request, any amount within the limits, and no coordination, a no-pool payout fits. Either way, verify the result instead of trusting the label: open the payout transaction, check the inputs, and check the receipt.

The [three-step flow](https://btcbrutalmixer.com/how-it-works) shows where the deposit, the payout and the receipt sit in a request, and the [proof page](https://btcbrutalmixer.com/proof) shows how to check the receipt against the published key.

No pool, no peers, no round: that is a design choice. No on-chain link: that is the thing you verify.
