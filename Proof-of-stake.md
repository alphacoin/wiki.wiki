Alphacoin's blockchain is based on proof of stake, meaning that


# Block scoring

When a validator proposes a new block, every node in the network will assign it a score based on an agreed-upon formula. At a high level, the block scoring formula looks like

    score = validator_stake / random(0,1]

where `validator_stake` is the validator account's fraction of the total currency supply, and `random(0,1]` is a random value between 0 (exclusive) and 1 (inclusive). The source of randomness is detailed in the [[entropy]] page.

`validator_stake` can be rewritten as `validator_coins / total_supply`, and the random value can be computed as `(rand(n) + 1) / n` for some large `n`. This gives us

    score = (validator_coins / total_supply) / ((rand(n) + 1) / n)
          = validator_coins * n / total_supply / (rand(n) + 1)

The random integer limit, `n`, can be anything as long as it's large enough to give us a granular random function. To simplify the formula, we pick `n = total_supply`. After simplifying, we get

    score = validator_coins / (rand(total_supply) + 1)


## Incentive to consolidate

Consider a validator who holds a stake of `stake` in a single account. In a given block round where the highest score among the rest of the network is `target`, the probability that this validator will win is

    P(win) = P(validator_score > target)
           = P(stake / random(0,1] > target)
           = P(random(0,1] < stake / target)

In general `P(random(0,1] < x) = min(x, 1)`, but for the sake of brevity I'll assume `stake &lt;= target`, which makes the `min` unnecessary. Thus we have

    P(win) = stake / target

Now, let's consider how this would change if the validator split their stake into two accounts, `a` and `b`, each with a stake of `stake / 2`. Their probability of winning then becomes

    P(win) = P(a_win | b_win)
           = P(stake / 2 / random_a(0,1] > target | stake / 2 / random_b(0,1] > target)
           = P(random_a(0,1] < stake / 2 / target | random_b(0,1] < stake / 2 / target)

Applying De Morgan's law, this becomes

    P(win) = P(!(!(random_a(0,1] < stake / 2 / target) & !(random_b(0,1] < stake / 2 / target)))
           = 1 - P(!(random_a(0,1] < stake / 2 / target) & !(random_b(0,1] < stake / 2 / target))

Note that `random_a` and `random_b` here are independent, and for independent events, `P(a & b) = P(a) * P(b)`. Applying this rule, we get

    P(win) = 1 - P(!(random_a(0,1] < stake / 2 / target)) * P(!(random_b(0,1] < stake / 2 / target))
           = 1 - (1 - P(random_a(0,1] < stake / 2 / target)) * (1 - P(random_b(0,1] < stake / 2 / target))

And `P(random(0,1] < x)` is just `x`, so we have

    P(win) = 1 - (1 - stake / 2 / target) * (1 - stake / 2 / target)
           = stake / target - stake^2 / target^2 / 4

which is less than the probability with one consolidated account (`stake / target`), implying that consolidation is advantageous.

Intuitively, we can think of this `stake^2 / target^2 / 4` term as a penalty for having our two accounts compete with one another. If both of our accounts beat the target score, we still receive only one block reward.

How significant is the penalty? The percent that `P(win)` decreases is

    penalty = stake^2 / target^2 / 4 / (stake / target)
            = stake / target / 4


# Chain scoring

When comparing two valid chains, we first determine their lowest common ancestor, and consider only the portion of each chain beneath that ancestor block. Then we compute the median score of each subchain's blocks, and the chain with the highest median score wins.

Why the median? It's simple, fast to compute (see quickselect), and doesn't give too much weight to individual block scores. If we used arithmetic mean or geometric mean, validators could occasionally create rather large forks by waiting to get a rare block with an extremely high score.


# Checkpoints

Alphacoin has no regular checkpoints, but there will be a one-time checkpoint after the ICO completion, and possibly other one-time checkpoints in exceptional cases. See the [[checkpoints]] article for more details.