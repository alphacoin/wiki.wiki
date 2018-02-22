# Bitcoin

Bitcoin can only support about 3 average-sized transactions per second. Bitcoin Cash increases this 8x with its larger block size. The block size could be increased further, but only up to a point.

The Lightning Network can also help, by combining a sequence of transactions between the same two entities into just two on-chain transactions.


# Ethereum

Some members of the Etereum community have at least been thinking about scalability; see their [[sharding FAQ|https://github.com/ethereum/wiki/wiki/Sharding-FAQ]]. As far as I can tell though, they don't have a real solution, let alone a migration plan or timeline. The sharding FAQ doesn't address the key questions raised in [[sharding challenges]].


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