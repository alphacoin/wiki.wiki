# Entropy

Each block in a chain contributes a single bit of entropy. The bit is derived from the address of the block owner. The exact function is TBD, but it will be something similar to `hash(owner_address + parent_block) & 1`.

When calculating the [[score of a block|proof of stake]], the random function is seeded with the entropy bits of all the block's ancestors.

Grinding attacks are practical only insofar as the entropy stream is predictable. The entropy stream will not be perfectly predictable because sometimes the owner of an account with a winning score misses their opportunity to create a block.

If these "misses" are not happening frequently enough to mitigate grinding attacks, the minimum account age can be increased. If it's already high, the Alphacoin Foundation or other benevolent actors can always help contribute true entropy by occasionally skipping blocks at random.


## Entropy takeover attacks

Consider the binary tree of possible entropy states. Each node in this tree has two parents, corresponding to

Now, suppose that an attacker controls _.