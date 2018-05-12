Welcome to the Alphacoin wiki!


# Why another cryptocurrency?

Alphacoin's raison d'être is scalability. Digital currencies have the potential to revolutionize commerce, but existing designs won't scale to meet the demands of global commerce. Bitcoin can only handle about 3 average-size transactions per second (TPS). Some altcoins fare a bit better —
 Ethereum can handle about 15 TPS, for example — but this is still a far cry from Visa's peak volume, which is at least 11,000 transactions per second ([[source|https://www.visa.com/blogarchives/us/2011/01/12/visa-transactions-hit-peak-on-dec-23/index.html]]).

Alphacoin's network can scale with no practical limits. Its sharded blockchain design, named [[BigChain]], can support millions of transactions per second, with unlimited cross-shard communication. Other crytpocurrencies tend to claim scalability, but fall short in reality; see [[critiques of other currencies]].

Alphacoin also has best-in-class security. Alphacoin makes no assumptions about network security; eclipse attacks can be detected by examining block scores. See [[Eclipse and Sybil attacks]] for details.

The caveat is that as transaction volume grows, verifying transactions and generating blocks will require a cluster of several machines, which will only be cost-effective for a handful of large entities. As a result, the number of verifier nodes will be low compared to e.g. Bitcoin full nodes.

Alphacoin still retains all the benefits of decentralization, however. Censorship is impossible as long as there is one well-behaved verifier accepting transactions from any sender. A low node count makes Sybil attacks a bit more practical, but there are simple and effective defenses; see [[Criticisms#low-node-counts-mean-too-much-centralization-risk]].


# Security

Alphacoin's blockchain is based on [[proof of stake]], so creating an arbitrary-length fork to outscore the main blockchain would require a coordinated majority of stake power.