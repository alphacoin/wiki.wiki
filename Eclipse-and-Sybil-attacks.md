An eclipse attack targets a specific node and sends them blocks of a private fork, while attempting to eclipse them from the rest of the network so that they don't see the main blockchain.

A Sybil attack is similar, but targets the network as a whole. By flooding the network with attack nodes, the attacker hopes that many nodes will only sync with attack nodes and not see the main blockchain.

Once a victim has been disconnected from the honest network, they are vulnerable to double spend attacks. The attacker can spend the same coins on their private fork and the main fork, and nodes which have been eclipsed from the main fork may accept the former as valid.


# Defense via IP diversity

One idea is to treat IP diversity as a measure of attack difficulty. It would be difficult to acquire many IPs, especially on a diverse group of unique prefixes such as /16 blocks. So it we make a certain number of outbound connections, and don't connect to IPs with similar prefixes, then we will probably connect to at least one honest node.

Many clients rely on this defense. The official Bitcoin client, for example, will only connect to one node per /16. Alphacoin really cannot use this as a defense at all, since we expect the number of full nodes to be small.

However, it's a very weak defense anyway. An attacker who taps into the cable outside my home can pretend to own whatever IPs he wants.


# Defense via known peers

Another idea is to connect to `x` known peers, whose addresses and public keys we will hardcode. Before accepting any transaction as valid, we will first make sure we have synced with at least `y` of the peers. We don't need to fully trust these peers, but we trust that at least one of them will inform us about the main chain.

Now, to keep us from knowing about the main chain, an attacker would need to compromise at least `y` of the peers, either by convincing them to cooperate in the attack, or attacking them as well so that they won't know about the main chain. The remaining `x - y` peers can be DOS'd so that we won't be able to connect to them.

Choosing `y` would involve a tradeoff between security and availability. For maximum security, we would choose `y = x`, but then we wouldn't be able to accept payments while any of the known peers were unavailable. In practice we would probably use something like `x = 20` and `y = 15`.

Depending on our parameter choices, an eclipse or Sybil attack could be very difficult, but not entirely implausible. Still, this strategy is much better than simply trusting that a diverse set of peer IPs will get us an diverse set of peers.


# Defense via chain scores

The best defense is to check for suspiciously low block scores. Suppose the historical median block score is `m`. Before accepting any transaction as final, we must see a contiguous sequence of `x` blocks, descending from that transaction's block, with a median score of at least `m - ɛ` for some small `ɛ`.

Note that the `x` descending blocks don't need to immediately follow the transaction in question. Temporary dips in block scores can be caused by innocuous network partitions. That shouldn't prevent us from accepting a transaction; it just means that we should continue waiting until we see block scores return to normal.

As long as we choose a sufficiently large `x` and a sufficiently small `ɛ`, there is not much that an attacker can do against this defense. In order to convince us that their fork is the main one, they must have approximately half of the participating stake.