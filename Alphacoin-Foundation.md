The Alphacoin Foundation will be a nonprofit organization dedicated to the support of Alphacoin, similar to the Ethereum Foundation. Its initial funding will come from ICO proceeds; see the [[ICO plan]] for details.

By design, Alphacoin does not require the support of any philanthropic entities in order to function properly, but there are several non-essential roles that the Foundation can fulfill in order to strengthen the community.


# Client development


# Free verification service

For most individuals and small businesses, running a full node will not be practical. There are several other options for verifying payments, detailed in the [[verifying transactions]] article, but the simplest is outsourcing to a third party verification service. As long as it exists, the Foundation will provide a verification service for free.


# Censorship-free block generation

As with any blockchain, it is possible that block generators may attempt to censor certain "blacklisted" accounts, either due to government coercion or private interests. Luckily, it only takes one "good" block generator to thwart a censorship attempt. As long as it remains legally feasible, the Foundation will generate blocks wherein transactions will be included or excluded based on fees alone.


# Events


# Recommending parameters

Parameters such as the block interval are determined by vote, and major block generators are likely to vote based on what their own infrastructure can handle. Stakers who [[delegate|block delegation]] their stake are still entitled to vote, but since they don't run their own block generation infrastructure, they will likely vote for parameters that they believe are healthy for the network in general. The Foundation will recommend such parameters.


# Evil monkey

The Foundation will run an "evil monkey" node which will periodically generate invalid blocks. Each such block will contain one invalid transaction, such as an overspend, a double spend, an invalid signature, or a transaction not meeting the minimum fee.

The evil monkey's constant trickle of invalid blocks will pressure miners to fully validate chains. Without it, block generators may not bother to perform full validation if they believe that invalid chains are rare. This has been a problem in the Bitcoin community; see this [[alert|https://bitcoin.org/en/alert/2015-07-04-spv-mining]] about SPV mining causing long forks.