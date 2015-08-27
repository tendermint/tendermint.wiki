The code base can be broken down essentially into seven parts (corresponding package names in brackets): 

- binary codec (`wire`) 
- merkle tree (`merkle`, `db`)
- state mechanics (`types`, `account`, `mempool`, `state`, `permission`, `events`)
- p2p-layer (`p2p`)
- consensus (`blockchain`, `consensus`)
- vm (`vm`)
- rpc (`rpc`)

The [consensus module](https://github.com/tendermint/tendermint/wiki/Byzantine-Consensus-Algorithm) is the main contribution.

The [merkle tree](https://github.com/tendermint/tendermint/wiki/Merkle-Trees) is also novel and valuable. 

The state mechanics are very similar to [ethereum's](https://ethereum.org/) (the vm is a port of ethereum's), but with some additional transaction types.

The [p2p-layer](https://github.com/tendermint/tendermint/wiki/P2P) is relatively generic - it covers basic peer exchange and authenticated encryption, and supports a set of "reactors" which manage protocols on top of it.

The [codec](https://github.com/tendermint/tendermint/wiki/Wire-Protocol) is a generic, golang-inspired encoding scheme for serializing and unserializing deterministic types.

The rpc package exposes HTTP, JSON-RPC (over HTTP), and websocket interfaces to the tendermint daemon.