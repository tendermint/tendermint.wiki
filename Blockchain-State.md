The blockchain state is the main application state.
It includes all the account balances and contract code & data.
It starts with the genesis state, and is incrementally updated by transactions committed on the blockchain.

## Genesis Document
The genesis document `GenesisDoc` is the precursor to the genesis state.  The initial creator of a blockchain should generate a `GenesisDoc` with the initial set of validators and account balances.  This document is said to describe the state at height 0, even though there is no block in the blockchain at height 0.

The genesis document is composed of:
- `GenesisTime (time)`: desired starting time of the genesis state
- `ChainID (string)`: blockchain identifier, e.g. "tendermint"
- `Accounts ([]GenesisAccount)`: initial accounts with balance and permissions
- `Validators ([]GenesisAccount)`: initial validators with voting power and destination address to unbond to
- `Params (GenesisParam)`: extraneous parameters including default global account permissions

## State
The blockchain state `State` at a fixed height is composed of:
- `ChainID (string)`: the ID of the chain never changes.  Each blockchain network should have a unique ID, even if they share the same set of validators
- `BondedValidators (ValidatorSet)`: the active validator set who are responsible for committing the block at height `LastBlockHeight+1`
- `UnbondingValidators (ValidatorSet)`: the inactive validator set who are waiting the _unbonding period_ to receive their bonded coins back; these validators are not expected to sign anything except for a `RebondTx` to become an active validator.
- `Accounts (MerkleTree)`: Account pubkeys and balance data (in a self-balancing merkle tree)
- `NameReg (MerkleTree)`: A global name registry provided for convenience (in a self-balancing merkle tree)

Some fields have been omitted for clarity.