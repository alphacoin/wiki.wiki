# Is proof of stake really beneficial?

The idea has been posited, notably by [[Paul Sztorc|http://www.truthcoin.info/blog/pow-cheapest/?q=1]], that marginal costs always approach marginal revenue. So in a proof of stake system with a block reward of $X, users will somehow (perhaps with grinding attacks) expend an average of approximately $X per block in attempts to influence the block reward.

First, it is simply not true that expected costs *necessarily* approach expected rewards. As Ethereum's [[proof of stake FAQ|https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ]] says,

> It's not enough to simply say that marginal cost approaches marginal revenue; one must also posit a plausible mechanism by which someone can actually expend that cost. For example, if tomorrow I announce that every day from then on I will give $100 to a randomly selected one of a given list of ten people (using my laptop's /dev/urandom as randomness), then there is simply no way for anyone to send $99 to try to get at that randomness. Either they are not in the list of ten, in which case they have no chance no matter what they do, or they are in the list of ten, in which case they don't have any reasonable way to manipulate my randomness so they're stuck with getting the expected-value $10 per day.

Regarding grinding attacks in particular, nobody will waste resources on grinding attacks as long as they have negative expected value. Note that grinding attacks must be done well in advance, because validators have a minimum account age. Alphacoin's [[entropy]] system ensures that future blockchain states are not very predictable, and the more distant a future state, the less predictable it is.

So in a grinding attack, an attacker would need to acquire multiple addresses corresponding to all the possible future states that the attacker wants to bet on. Acquiring these addresses requires transaction fees. Depending on all the variables (minimum account age, confidence in future state predictions, transaction fees), grinding attacks may be entirely unprofitable.

Alphacoin's minimum account age is currently TBD pending some analysis work, but rest assured that it will be chosen in such a way as to ensure that grinding attacks have negative expected value. This means that block rewards will normally go to random stakeholders rather than grinders.



# Will Alphacoin be too centralized?

Alphacoin is likely have a small number of full nodes compared to lower-volume systems like Bitcoin. However, Alphacoin's security model only relies on having access to a single well-behaved full node. This well-behaved node will inform us about the highest-scoring blockchain. Other nodes could try to censor the highest-scoring chain while promoting a malicious fork, but their forks would be ignored because they wouldn't score as highly as the main chain. See [[proof of stake]] for details.

The main concern that has been raised regarding low node counts is that [[Sybil attacks|https://en.wikipedia.org/wiki/Sybil_attack]] become more feasible. An attacker could flood the network with many malicious nodes, and if your node connects to 10 random nodes from the network, you might happen to get 100% malicious nodes.

There are a couple simple solutions. First, you could hardcode the address of a node that you trust, such as the Alphacoin Foundation's node. If you don't want to trust any single entity, you can pick several semi-trusted entities. As long as any one of those hardcoded nodes is honest and well-connected, you'll receive the real (highest-scoring) blockchain data. If those preferred entities become unreachable, then you should consider new chains suspicious, and not consider their transactions confirmed until you are able to sync with your preferred entities.

Second, you can examine block scores to judge whether you're receiving the winning chain data or a lesser fork. If the median block score in general is 0.8, and the median score for the last 100 blocks suddenly drops to 0.2, then it's very likely that you're seeing a lesser fork. It's not necessarily due to a Sigil attack -- it could be an Internet partition, for example, especially if your node runs like Australia -- but in any case, you should not consider any transactions confirmed until block scores return to normal.