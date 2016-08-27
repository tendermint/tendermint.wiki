# Background

This wiki expects you to have some background, namely to have read [the TMSP blog post](http://tendermint.com/blog/tendermint-socket-protocol/) and have [run your first TMSP application](http://tendermint.com/guide/run-your-first-tmsp-application/). Here we'll provide more details about writing TMSP applications and implementing TMSP servers to support new programming languages.

# TMSP Design

The purpose of TMSP is to provide a clean interface between state transition machines on one computer and the mechanics of their replication across multiple computers. The former we call 'application logic' and the latter the 'consensus engine'. Application logic validates transactions and optionally executes transactions against some persistent state. A consensus engine ensures all transactions are replicated in the same order on every machine. We call each machine in a consensus engine a 'validator', and each validator runs the same transactions through the same application logic. In particular, we are interested in blockchain-style consensus engines, where transactions are committed in hash-linked blocks.

The TMSP design has a few distinct components:

- message protocol
    - pairs of request and response messages
    - consensus makes requests, application responds
    - defined using protobuf
- server/client
    - two implementations:
        - async raw bytes
        - grpc
    - consensus engine runs the client
    - application runs the server
- blockchain protocol
    - tmsp is connection oriented
    - currently, Tendermint Core maintains two connections: 
        - mempool connection: for checking if transactions should be relayed before they are committed
        - consensus connection: for executing transactions that have been committed
    - mempool connection only uses CheckTx
    - consensus connection sends the following sequence of requests with every new block committed: { BeginBlock, [AppendTx, ...], EndBlock, Commit }

<img src="https://github.com/ebuchman/thesis/raw/master/figures/diagrams/tmsp.png" width="600">

The mempool and consensus logic act as clients, and each maintains an open TMSP connection with the application, which hosts a TMSP server. Shown are the request and response types sent on each connection.

# Message Protocol

The message protocol consists of pairs of requests and responses. Some messages have no fields, while others may include byte-arrays, strings, or integers. See the `message Request` and `message Response` definitions in [the protobuf definition file](https://github.com/tendermint/tmsp/blob/master/types/types.proto), and the [protobuf documentation](https://developers.google.com/protocol-buffers/docs/overview) for more details.

For each request, a server should respond with the corresponding response, where order of requests is preserved in the order of responses.

# Server

To use TMSP in your programming language of choice, there must be a TMSP server in that language.
Tendermint supports two forms of server:

- Asynchronous, raw socket server
- GRPC

Both can be tested using the `tmsp-cli` by setting the `--tmsp` flag appropriately (ie. to `socket` or `grpc`).

See examples, in various stages of maintenance, in [go](https://github.com/tendermint/tmsp/tree/master/server), [javascript](https://github.com/tendermint/js-tmsp), [python](https://github.com/tendermint/tmsp/tree/master/example/python3/tmsp), [c++](https://github.com/mdyring/cpp-tmsp), and [java](https://github.com/jTMSP/jTMSP).

## GRPC

If GRPC is available in your language, this is the easiest approach, 
though it will have significant performance overhead.

To get started with GRPC, copy in the [protobuf file](https://github.com/tendermint/tmsp/blob/master/types/types.proto) and compile it using the GRPC plugin for your language.
For instance, for golang, the command is `protoc --go_out=plugins=grpc:. types.proto`. See the [grpc documentation for more details](http://www.grpc.io/docs/). `protoc` will autogenerate all the necessary code for TMSP client and server in your language, including whatever interface your application must satisfy to be used by the TMSP server for handling requests.

## Async Raw

If GRPC is not available in your language, or you require higher performance,
you may implement your own TMSP server.
The first step is still to auto-generate the relevant data types and codec in your language using `protoc`.
Messages coming over the socket are Protobuf3 encoded, but additionally length-prefixed to facilitate use as a streaming protocol. Protobuf3 doesn't have an official length-prefix standard, so we use our own. The first byte in the prefix represents the length of the Big Endian encoded length. The remaining bytes in the prefix are the Big Endian encoded length.

For example, if the Protobuf3 encoded TMSP message is 0xDEADBEEF (4 bytes), the length-prefixed message is 0x0104DEADBEEF. If the Protobuf3 encoded TMSP message is 65535 bytes long, the length-prefixed message would be like 0x02FFFF....

Note this prefixing does not apply for grpc.

A TMSP server must also be able to support multiple connections, as Tendermint uses at least two connections.

# Client

There are currently two use-cases for a TMSP client.
One is a testing tool, as in the `tmsp-cli`, which allows TMSP requests to be sent via command line.
The other is a consensus engine, such as Tendermint Core, which makes requests to the application every time a new transaction is received or a block is committed.

It is unlikely that you will need to implement a client. For details of our client, see [here](https://github.com/tendermint/tmsp/tree/master/client). 

# Blockchain Protocol

In TMSP, a transaction is simply an arbitrary length byte-array.
It is the application's responsibility to define the transaction codec as they please,
and to use it for both CheckTx and AppendTx.

Note that there are two distinct means for running transactions, corresponding to stages of 'awareness'
of the transaction in the network. The first stage is when a transaction is received by a validator from a client into the so-called mempool or transaction pool - this is where we use CheckTx. The second is when the transaction is successfully committed on more than 2/3 of validators - where we use AppendTx. In the former case, it may not be necessary to run all the state transitions associated with the transaction, as the transaction may not ultimately be committed until some much later time, when the result of its execution will be different.
For instance, an Ethereum TMSP app would check signatures and amounts in CheckTx, but would not actually execute any contract code until the AppendTx, so as to avoid executing state transitions that have not been finalized.

To formalize the distinction further, two explicit TMSP connections are made between Tendermint Core and the application: the mempool connection and the consensus connection. 

## Mempool Connection

The mempool connection is used *only* for CheckTx requests. 
Transactions are run using CheckTx in the same order they were received by the validator.
If the CheckTx returns `OK`, the transaction is kept in memory and relayed to other peers in the same order it was received. Otherwise, it is discarded.

CheckTx requests should run against a copy of the main application state which is reset after every block.
This copy is necessary to track transitions made by a sequence of CheckTx requests before they are included in a block. When a block is committed, the application must ensure to reset the mempool state to the latest committed state. Tendermint Core will then filter through all transactions in the mempool, removing any that were included in the block, and re-running the rest using CheckTx against the reset mempool state. 

## Consensus Connection

The consensus connection is used only when a new block is committed, to communicate all information from the block. It consists of the following set of messages: BeginBlock, [AppendTx, ...], EndBlock, Commit.
That is, when a block is committed in the consensus, we send a list of AppendTx requests (one for each transaction) sandwiched by BeginBlock and EndBlock requests, and followed by a Commit.

Note that Tendermint sends the AppendTx requests asynchronously. After sending the Commit request, it will block waiting for all responses. The mempool may run concurrently with block processing, but is locked for the Commit request so that its state can be reset.

The BeginBlock and EndBlock requests can be used to run some code at the beginning and end of every block. In addition, the EndBlock response may contain a list of validators, which can be used to update the validator set. To add a new validator or update an existing one, simply include them in the list returned in the EndBlock response. To remove one, include it in the list with a `power` equal to `0`.