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
- `LastBlockHash ([]byte)`: [`block hash`](#block-hash) of the previous block at height `Height-1` 
- `LastBlockParts (PartSetHeader)`: [`partset header`](#partset-header) of the previous block
- `StateHash ([]byte)`: [`state hash`](#state-hash) of the state after processing this block

### Data
The block `Data` is composed of:
- `Txs ([]Tx)`: a list of [`transactions`](#transaction)

### Validation
The block `Validation` is composed of:
- `Precommits ([]Vote)`: a list of [`precommit votes`](#vote)

### Vote
A `Vote` is composed of:
- `Height (int)`: The block height being decided on
- `Round (int)`: The consensus round number, starting with 0
- `Type (byte)`: The type of vote, either a `prevote` or a `precommit`
- `BlockHash ([]byte)`: The [`block hash`](#block-hash) of a valid block, or `nil`
- `BlockParts (PartSetHeader)`: The corresponding [`partset header`](#partset-header), or `x0000` if the `block hash` is `nil`
- `Signature (Signature)`: The signature of this `Vote`'s [`sign-bytes`](#vote-sign-bytes)

#### Vote Sign Bytes
The `sign-bytes` of a transaction is produced by taking a [`stable-json`](https://github.com/substack/json-stable-stringify)-like deterministic JSON [`wire`](Wire-Protocol) encoding of the vote (excluding the `Signature` field), and wrapping it with `{"chain_id":"tendermint","vote":...}`.

For example, a precommit vote might have the following `sign-bytes`:

```json
{"chain_id":"tendermint","vote":{"block_hash":"611801F57B4CE378DF1A3FFF1216656E89209A99","block_parts_header":{"hash":"B46697379DBE0774CC2C3B656083F07CA7E0F9CE","total":123},"height":1234,"round":1,"type":2}}
```

### Block Hash

The block hash is the [Simple Tree hash](Merkle-Trees#simple-tree-with-dictionaries) of the fields of the block `Header` encoded as a list of `KVPair`s.

### State Hash

The state hash is the [Simple Tree hash](Merkle-Trees#simple-tree-with-dictionaries) of the state's fields (e.g. `BondedValidators`, `UnbondingValidators`, `Accounts`, `ValidatorInfos`, and `NameRegistry`) encoded as a list of `KVPair`s.  This state hash is recursively included in the block `Header` and thus the [block hash](#block-hash) indirectly.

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
A transaction input is composed of:
- `Address ([]byte)`: The account address from which coins are sent
- `Amount (int64)`: The amount of coins to send
- `Sequence (int)`: A sequentially incrementing nonce for the account
- `Signature (Signature)`: The signature produced by signing the transaction's [`sign-bytes`](#tx-sign-bytes)
- `PubKey` (PubKey)`: The public key corresponding to the address if it isn't already known

#### Tx Output
A transaction output is composed of:
- `Address ([]byte)`: The account address to send coins to
- `Amount (int64)`: The amount of coins to send

#### Tx Sign Bytes
The `sign-bytes` of a transaction is produced by taking a [`stable-json`](https://github.com/substack/json-stable-stringify)-like deterministic JSON [`wire`](Wire-Protocol) encoding of the transaction (excluding the `Signature` and `PubKey` input fields), and wrapping it with `{"chain_id":"tendermint","tx":...}`.

For example, a `SendTx` with two inputs, one output, and a fee of 10 might have the following `sign-bytes`:

```json
{"chain_id":"tendermint","tx":[1,{"inputs":[{"address":"9FBF9C5E226DB3E018EEA6B3E1EA91260BBB39DA","amount":12345,"sequence":123},{"address":"FD12D95A5A488212F10496A8EE60057B59C3A95D","amount":111,"sequence":222}],"outputs":[{"address":"E3C56114E679B1D4EA88E0F0EC52B399F87E6A7C","amount":12446}]}]}
```


### Common Data Structures

#### PartSet
##### PartSet Header