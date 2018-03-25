# Bitcoin

With its current blocksize, Bitcoin can only support about 3 average-sized transactions per second. If everybody started using Bitcoin today, there would be just enough capacity for each person to create one on-chain transaction every 74 years.

The Lightning Network will help, at the cost of complicating the user experience, but it won't ultimately solve the scalability problem. Opening and closing a channel requires two on-chain transactions, so even if the block size is drastically increased, settling will be rare and expensive. It remains to be seen how often users will want to settle, but even with only one settlement per month, the block size would need to increase to about 1.8gb to accommodate users.

And that's assuming that the average transaction size stays constant. In reality, it will increase significantly when Bitcoin transitions from ECDSA to a post-quantum signing scheme. The most practical scheme currently known is XMSS, which has signature sizes of around 2 kilobytes depending on the parameters, compared to ~100 bytes for ECDSA.


# Ethereum

As far as I know, Ethereum is the only community with a plausible plan for sharding, but it comes with some undesirable security and availability tradeoffs. Casper's notion of finality is convenient, but if 34% of collators are unavailable due to a DOS attack or network partition, no collations can be finalized and no cross-shard communication is possible.

Further, if 34% of collators on any shard coordinate, they can potentially double spend by promoting collation which conflicts with a finalized collation. The 34% of coordinators who signed two conflicting collations would be penalized, but the attack can still be profitable since there is no limit to the potential rewards from double spending.

Coordinating a 34% attack may be difficult, since collators are shuffled between shards. But depending on the number of collators per shard, a group of attackers who control about 25% of validators may end up with 34% on a collation after waiting a while.

Separately, Ethereum also made the mistake of not counting uncle block toward the difficulty of the main chain, according to [Kiayias et al](https://eprint.iacr.org/2015/1019.pdf), which makes it somewhat vulnerable to proof of work attacks. Based on the model presented by [Gervais et al](https://eprint.iacr.org/2016/555.pdf), an attacker with about 34% of hash power may be able to outcompete the honest network, which would let them double spend with arbitrary length forks.


# Cardano

The Cardano website pays lip service to scalability, but doesn't present a real plan. They write

> Ouroboros permits a decentralized way to elect a quorum of consensus nodes, which in turn can run more traditional protocols developed over the last 20 years to accommodate the needs of large infrastructure providers such as Google and Facebook.

With traditional distributed storage systems, we shard on keys. Within each shard, we use a consensus algorithm to decide on proposed writes.

Google's Spanner and Bigtable (indirectly, through Chubby) use Paxos for consensus. Other systems like CockroachDB 
use Raft. Paxos assumes trust in all processors, but what if we instead used [[Byzantine Paxos|https://en.wikipedia.org/wiki/Paxos_(computer_science)#Byzantine_Paxos]]?

The problem is that such a system could only tolerate a minority of malicious processors *in each shard*. This is discussed in more depth in [[sharding challenges]].

> It is trivial to elect multiple quorums concurrently and partition transactions to different quorums.


# NEO

___.


# EOS

Block creation is a serial process with EOS's [[delegated proof of stake|https://steemit.com/dpos/@dantheman/dpos-consensus-algorithm-this-missing-white-paper]] scheme, so while it may perform a bit better than other serial blockchains, it will hit a hard ceiling at some point.


# iota

___.