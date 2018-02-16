For 


# Shard masters

A simple, practical strategy is to have each shard assigned to one server. This assignment could be done by a single master server, or by consensus.

The downside is that there's no redundancy. If one of your instances has a problem while generating a block shard, we won't succeed in generating the entire block.


# Shard worker races


# Deterministic shard workers