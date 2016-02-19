Tendermint removes all of the complexity of blockchain application development, allowing application developers to focus on business logic.

We provide a modular architecture for blockchain development, so that new blockchains can be built in any language.  Write your business logic to handle application state as a standalone process, make it speak TMSP to process new transactions, and when connected to Tendermint Core (this project), you have a full blockchain node.

For more information on TMSP and how it works, check out this [introductory blog post](http://tendermint.com/posts/tendermint-socket-protocol/).

You don't need to fork Bitcoind or write your smart contract in Solidity to have a fully functional and secure blockchain application.  Just write a standalone program and use database services like [MerkleEyes](http://github.com/tendermint/merkleeyes).  And check out the more advanced examples like [BaseCoin](https://github.com/tendermint/basecoin/blob/master/app/app.go), [ErisDB](https://github.com/eris-ltd/eris-db/tree/tmsp), and even [Ethereum](https://github.com/eris-ltd/geth-tmsp)

Besides the benefits from modular architecture like ease of testing and reusability, you also get the benefit of the Tendermint consensus algorithm, which was designed from the ground up for the needs of blockchains.  It works for "permissioned" blockchains, but it also works as a global public blockchain.