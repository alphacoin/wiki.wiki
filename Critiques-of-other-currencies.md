# Bitcoin

Lightning network


# Ethereum

Some members of the Etereum community have at least been thinking about scalability; see their [[sharding FAQ|https://github.com/ethereum/wiki/wiki/Sharding-FAQ]]. As far as I can tell though, they don't have a real solution, let alone a migration plan or timeline. The sharding FAQ doesn't address the key questions raised in [[other sharding schemes|other sharding schemes]].


# Cardano

The Cardano website pays lip service to scalability, but doesn't present a real plan. They write

> Ouroboros permits a decentralized way to elect a quorum of consensus nodes, which in turn can run more traditional protocols developed over the last 20 years to accommodate the needs of large infrastructure providers such as Google and Facebook.

Google's Spanner uses Paxos for consensus. Bigtable also makes use of Paxos indirectly through Chubby, a distrubuted locking service.


Paxos isn't

Really, the only traditional distributed systems algorithm which might be useful in a trusted environment is [[Byzantine Paxos|https://en.wikipedia.org/wiki/Paxos_(computer_science)#Byzantine_Paxos]]

Suppose we're transferring money from accounts `a` and `b` to account `c`. With a traditional distributed storage system like Spanner, we might begin a transaction, lock all three accounts, debit `a` and `b`, credit `c`, and finally commit the transaction.

The locking

This whole sequence would be done by a request handler instance.

Being unable to trust request handlers changes everything.

There is a generalization 

> It is trivial to elect multiple quorums concurrently and partition transactions to different quorums.


# NEO

___.


# EOS

Block creation is a serial process with EOS's [[delegated proof of stake|https://steemit.com/dpos/@dantheman/dpos-consensus-algorithm-this-missing-white-paper]] scheme, so while it may perform a bit better than other serial blockchains, it will hit a hard ceiling at some point.


# iota

___.