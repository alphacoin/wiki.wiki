Welcome to the Alphacoin wiki!


# Why another cryptocurrency?

Digital currencies have the potential to revolutionize commerce, but existing blockchain designs simply don't scale. Bitcoin can only handle about 3 average-size transactions per second (TPS). Some altcoins fare a bit better —
 Ethereum can handle about 15 TPS, for example — but this is still a far cry from Visa's peak volume, which is at least 11,000 transactions per second ([[source|https://www.visa.com/blogarchives/us/2011/01/12/visa-transactions-hit-peak-on-dec-23/index.html]]).

A lot of altcoins promise scalability, but most of their designs fall short. Often the claim is made that a currency will be sharded or otherwise made more scalable in the future, but the designers underestimate the difficulty. See [[sharding challenges]] and [[critiques of other currencies]].

Alphacoin was designed to scale from the start. Its sharded blockchain design, named [[BigChain]], can support millions of transactions per second, with unlimited cross-shard communication.

So what's the catch? The caveat is that as transaction volume grows, verifying transactions and generating blocks will require a cluster of several machines, which will only be cost-effective for a handful of large entities. As a result, the number of verifier nodes will be low compared to e.g. Bitcoin full nodes.

This should not cause any problems as long as there is at least one well-behaved verifier. A low node count makes Sybil attacks a bit more practical, but there are simple and effective defenses; see [[FAQ#will-alphacoin-be-too-centralized]].


# Security

Alphacoin's blockchain is based on [[proof of stake]], so creating an arbitrary-length fork to outscore the main blockchain would require a coordinated majority of stake power.