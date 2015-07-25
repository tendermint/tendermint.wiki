### Block
A `Block` is composed of:
- [`Header`](#header): basic information about the chain and last state
- [`Data`](#data): transactions and other data
- [`LastValidation`](#validation): validation signatures for the previous block

### Header
The block `Header` is composed of:
- `ChainId (string)`: name of the blockchain, e.g. "tendermint"
- `Height (int)`: sequential block number starting with 1
- `Time (time)`: local time of the proposer who proposed this block
- `LastBlockHash ([]byte)`: [`blockhash`](#block-hash) of the previous block at height `Height-1` 
- `LastBlockParts (partset-header)`: [`partset-header`](#partset-header) of the previous block
- `StateHash ([]byte)`: [`statehash`](#state-hash) of the state after processing this block

### Data
The block `Data` is composed of:
- `Txs ([]Tx)`: a list of [`transactions`](#transaction)

### Validation

### Block Hash

### State Hash

### Transaction
There are several transaction types:
- `SendTx`: Send coins from [`inputs`](#tx-input) to [`outputs`](#tx-output)
- `CallTx`: Call an EVM contract
- `NameTx`: Set the value of a name in the name-registry
- `BondTx`: Bond coins to become an active validator
- `UnbondTx`: Explicitly drop out of the active validator set and begin the unbonding period
- `RebondTx`: Re-join the active validator set after an `UnbondTx` or after timing out
- `DupeoutTx`: Simple double-signing evidence submission
- `PermissionsTx`: Update the permissions/roles of an account or the global default

#### Tx Input

#### Tx Output

### Common Data Structures

#### PartSet Header