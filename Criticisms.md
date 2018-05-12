# Proof of stake isn't actually more efficient

The idea has been posited, notably by [[Paul Sztorc|http://www.truthcoin.info/blog/pow-cheapest/?q=1]], that marginal costs always approach marginal revenue. So in a proof of stake system with a block reward of $X, users will somehow (perhaps with grinding attacks) expend an average of approximately $X per block in attempts to influence the block reward.

First, it is simply not true that expected costs *necessarily* approach expected rewards. As Ethereum's [[proof of stake FAQ|https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ]] says,

> It's not enough to simply say that marginal cost approaches marginal revenue; one must also posit a plausible mechanism by which someone can actually expend that cost. For example, if tomorrow I announce that every day from then on I will give $100 to a randomly selected one of a given list of ten people (using my laptop's /dev/urandom as randomness), then there is simply no way for anyone to send $99 to try to get at that randomness. Either they are not in the list of ten, in which case they have no chance no matter what they do, or they are in the list of ten, in which case they don't have any reasonable way to manipulate my randomness so they're stuck with getting the expected-value $10 per day.

Regarding grinding attacks in particular, nobody will waste resources on grinding attacks as long as they have negative expected value. Note that grinding attacks must be done well in advance, because validators have a minimum account age. Alphacoin's [[entropy]] system ensures that future blockchain states are not very predictable, and the more distant a future state, the less predictable it is.

So in a grinding attack, an attacker would need to acquire multiple addresses corresponding to all the possible future states that the attacker wants to bet on. Acquiring these addresses requires transaction fees. Depending on all the variables (minimum account age, confidence in future state predictions, transaction fees), grinding attacks may be entirely unprofitable.

Alphacoin's minimum account age is currently TBD pending some analysis work, but rest assured that it will be chosen in such a way as to ensure that grinding attacks have negative expected value. This means that block rewards will normally go to random stakeholders rather than grinders.


# Low node counts mean too much centralization risk

Alphacoin is likely have a small number of full nodes compared to lower-volume systems like Bitcoin. Although many members of the Bitcoin community seem to think that a high node count is important, there really isn't a good justification for it. Let's consider some of the arguments for high node counts:

> A higher node count increases the difficulty of eclipse or Sybil attacks.

Relying on network size is a very weak defense anyway; an attacker can create as many nodes as they want. We could try to connect to peers with a diverse range of IPs, as the Bitcoin client does, but an attacker who has tapped into the cable outside my home can impersonate as many IPs as they like. See [[Eclipse and Sybil attacks]] which describes some better defense strategies.

> Centralization makes 51% attacks more practical

Thanks to the [[block delegation]] mechanic, a 51% attack would require the participation of a majority of stakeholders, not just a majority of block producers.

> Centralized networks can sensor certain actors

Individual block producers may refuse to include transactions from certain blacklisted accounts, possibly for legal reasons. However, such censorship is futile as long as there is a single block producer willing to include the blacklisted accounts.

> A large, diverse set of full nodes keeps miners honest

First, miners have an incentive to keep one another honest. Olivier Janssens [argues this point|https://medium.com/@olivierjanss/why-non-mining-full-nodes-are-a-terrible-idea-ad3c49f7a7b6] effectively. Furthermore, the running a full node is not helpful in and of itself; the node must have some political power in order for its validation decisions to have any effect. Political power is mainly held by large actors, such as exchanges and CoinMarketCap. These large actors can easily justify the cost of running a full node, whether it involves one server or a cluster of servers.