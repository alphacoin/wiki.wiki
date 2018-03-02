Because Alphacoin full nodes will become expensive to run, most individuals and small businesses will need an easily way to verify transactions. There are several options.


# SPV clients

SPV clients verify the Merkle proof of a transaction, but do not fully verify the validity of the block that includes it. It can an acceptable verification strategy for low-risk transactions, e.g. where the payer is known and somewhat trusted, or where a merchant's marginal cost is near-zero (as with games, news sites, etc.) so there is little risk.


# Judging chain scores

Block producers are penalized for building on top of invalid blocks, so in general, they will not do so. There will likely be occasional exceptions due to software bugs, though. For a historical example, see this [[alert|https://bitcoin.org/en/alert/2015-07-04-spv-mining]] about Bitcoin miners generating some invalid blocks.

If a transaction has many confirmations with normal block scores, it's fairly safe to assume that the chain is valid. The only concern is that a large majority of block producers could be validating improperly.


# Trusted partners

As long as it exists, the [[Alphacoin Foundation]] will provide a free verification service.

Users who do not want to trust the Alphacoin Foundation can pick another third party service, or check multiple services to make sure they are in agreement.

Some services may charge for verification, but the fees will probably be minimal since the marginal cost is zero.


# A combination

To be extra safe, a recipient can always combine these options. They could use an SPV client to verify the Merkle proof, check that the chain scores were normal, and also use one or more full verification services.