Other sharding schemes tend to run into two major challenges: single-shard takeover attacks and scalable, reliable cross-shard communication.


# Validator preparation


# Single-shard takeover


# Cross-shard communication

Let's start with the premise that cross-shard communication needs to scale. Ethereum's [[sharding FAQ|https://github.com/ethereum/wiki/wiki/Sharding-FAQ]] suggests that cross-shard communication could perhaps be kept minimal by pinning each app to one shard, but this is very limiting. Even if we only consider commerce and not other transactions, and even if we had optimal clusters (so that e.g. my account would likely be on the same shard as my local grocery store), platforms such as Mechanical Turk could generate a significant volume of cross-shard payments, and this is likely to increase over time due to globalization.

proof of scores on debit shard

master council