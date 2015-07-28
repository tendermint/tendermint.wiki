Validators are responsible for committing new blocks in the blockchain.
These validators participate in the consensus protocol by broadcasting _votes_ which contain cryptographic signatures signed by each validator's public key.

As we'll see in the next section, not all validators have the same _voting power_.

## Becoming a Validator

There are two ways that validators come to be.

1. They can be pre-established in the [genesis state](Genesis-State)
2. Regular accounts can submit a specially crafted [`BondTx`](Block-Structure#transactions) transaction.

The `BondTx` freezes the coin as collateral and gives the validator _voting power_ in proportion to the amount of coins bonded.  Once bonded, the coins are not transferrable until after the [_unbonding period_](#unbonding).

## Committing a Block

NOTE: +2/3 is short for "at least 2/3".

A block is committed when +2/3 of the [active](#active-vs-unbonding) validator set sign [precommit votes](Block-Structure#vote) for that block at the same [round](Byzantine-Consensus-Algorithm).  The +2/3 set of precommit votes is called a [_validation_](Block-Structure#validation) or a _commit_.  While any +2/3 set of precommits for the same block at the same height and round can serve as validation, the canonical validation is included in the next block (see [LastValidation](Block-Structure)).

## Unbonding

Bonded coins remain frozen until the Validator unbonds either by submitting an `UnbondTx` transaction or by becoming automatically unbonded upon extended absence or "timing-out" (and paying a small penalty for being unexpectedly absent).  Even then, the coins are not immediately fungible, but remain locked for a predetermined period of time called the "unbonding period".

The "unbonding period" is long enough to provide guaranteed security for nodes and light-clients that may not be online for an extended duration of time. (see [light client security](Light-Client-Protocol#security)).

## Active vs Unbonding

After a `BondTx` gets committed in the blockchain at height `H`, the new validator is immediately active and should participate in voting for the next height at `H+1`.  All the active validators (for a given height) should participate in voting for the next block.  (But only +2/3 of the voting power is required to [commit a block](#committing-a-block)).

Validators that have posted an `UnbondTx` transaction and validators that have "timed-out" (absent) are called "unbonding" validators.  These validators do not participate in consensus voting, but can either wait the duration of the unbonding period to get their coins unfrozen, or they can submit a `RebondTx` to become active again.

## Agreeing on the Validator Set

All changes to the active validator set are completely determined by the blockchain as `BondTx`, `UnbondTx`, `RebondTx` transactions or (the absence of) vote signatures in the blockchain.  Therefore, if the validators agree on the last block of the blockchain, they agree on the active validator set responsible for deciding on the next block.

## Evidence of Bad Behavior

## Punishment for Bad Behavior