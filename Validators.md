# Validators

Validators are responsible for committing new blocks in the blockchain.
These validators participate in the consensus protocol by broadcasting `votes` which contain cryptographic signatures signed by the validators' `PubKeys`.

As we'll see in the next section, not all validators have the same `voting power`.

## Becoming a Validator

There are two ways that validators come to be.

1. They can be pre-established in the [genesis state](Genesis-State)
2. Regular accounts can submit a specially crafted [`BondTx`](Block-Structure#transactions) transaction.

The `BondTx` freezes the coin as collateral or "bond deposit" and gives the validator "voting power" equal to the amount of coins bonded.  Once bonded, the coins are not transferrable until after the ["unbonding period"](#unbonding).

## Committing a Block

A set of validators with at least 2/3 of total voting power is also
called a 2/3 majority of validators. Similarly, a set of validators with at least 1/3 of
total voting power is called a 1/3 majority of validators.

## Unbonding

Bonded coins remain frozen until the Validator unbonds either by submitting an `UnbondTx` transaction or by becoming automatically unbonded upon extended absence or "timing-out" (and paying a small penalty for being unexpectedly absent).  Even then, the coins are not immediately fungible, but remain locked for a predetermined period of time called the "unbonding period".

The "unbonding period" is long enough to provide guaranteed security for nodes and light-clients that may not be online for an extended duration of time. (see [light client security](Light-Client-Protocol#security)).

## Active vs Unbonding Validators

After a `BondTx` gets committed in the blockchain at height `H`, the new validator is immediately active and should participate in voting for the next height at `H+1`.  All the active validators (for a given height) should participate in voting for the next block.  (But only +2/3 of the voting power is required to [commit a block](#committing-a-block)).

Validators that have posted an `UnbondTx` transaction and validators that have "timed-out" (absent) are called "unbonding" validators.  These validators do not participate in consensus voting, but can either wait the duration of the unbonding period to get their coins unfrozen, or they can submit a `RebondTx` to become active again.

## Agreeing on the Validator Set

All changes to the active validator set are completely determined by the blockchain as `BondTx`, `UnbondTx`, `RebondTx` transactions or (the absence of) vote signatures in the blockchain.  Therefore, if the validators agree on the last block of the blockchain, they agree on the active validator set responsible for deciding on the next block.

## Evidence of Bad Behavior

## Punishment for Bad Behavior