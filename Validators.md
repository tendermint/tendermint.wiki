Validators are responsible for committing new blocks in the blockchain.
These validators participate in the consensus protocol by broadcasting _votes_ which contain cryptographic signatures signed by each validator's public key.

As we'll see in the next section, not all validators have the same _voting power_.

### Terms

- +2/3 is short for "more than 2/3"

## Becoming a Validator

There are two ways to become validator.

1. They can be pre-established in the [genesis state](Genesis-State)
2. The [TMSP app responds to the EndBlock message](https://github.com/tendermint/tmsp) with changes to the existing validator set.

## Committing a Block

A block is committed when +2/3 of the [active](#active-vs-unbonding) validator set sign [precommit votes](Block-Structure#vote) for that block at the same [round](Byzantine-Consensus-Algorithm).  The +2/3 set of precommit votes is called a [_commit_](Block-Structure#commit).  While any +2/3 set of precommits for the same block at the same height&round can serve as validation, the canonical commit is included in the next block (see [LastCommit](Block-Structure)).