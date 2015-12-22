Validators are responsible for committing new blocks in the blockchain.
These validators participate in the consensus protocol by broadcasting _votes_ which contain cryptographic signatures signed by each validator's public key.

As we'll see in the next section, not all validators have the same _voting power_.

### Terms

- +2/3 is short for "more than 2/3"

## Becoming a Validator

There are two ways to become validator.

1. They can be pre-established in the [genesis state](Genesis-State)
2. <strike>Regular accounts can submit a [`BondTx`](Block-Structure#transactions) transaction.</strike>

<strike>The `BondTx` freezes the coins as collateral and gives the validator _voting power_ in proportion to the amount of coins bonded.  Once bonded, the coins are not transferrable until after the [_unbonding period_](#unbonding).</strike>

*Validator set mutations will be re-introduced in Tendermint V2*

## Committing a Block

A block is committed when +2/3 of the [active](#active-vs-unbonding) validator set sign [precommit votes](Block-Structure#vote) for that block at the same [round](Byzantine-Consensus-Algorithm).  The +2/3 set of precommit votes is called a [_validation_](Block-Structure#validation) or a _commit_.  While any +2/3 set of precommits for the same block at the same height&round can serve as validation, the canonical validation is included in the next block (see [LastValidation](Block-Structure)).

## Agreeing on the Validator Set

<strike>All changes to the active validator set are completely determined by the blockchain as `BondTx`, `UnbondTx`, `RebondTx` transactions or (the absence of) vote signatures in the blockchain.  Therefore, if the validators agree on the last block of the blockchain, they agree on the active validator set responsible for deciding on the next block.</strike>

*Validator set mutations will be re-introduced in Tendermint V2*
