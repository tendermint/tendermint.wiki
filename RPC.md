Tendermint supports the following RPC protocols:
* Rest over HTTP
* JSONRPC over HTTP
* JSONRPC over websockets

### Configuration

Set the `rpc_laddr` config parameter in the $TMROOT/config.toml file or the `--rpc-laddr` command-line flag to the desired listener:port setting.  Default: `0.0.0.0:46657`.

### Rest/HTTP

Example request:
```bash
TXBYTES=<HEXBYTES>
curl "http://localhost:46657/broadcast_tx_sync?tx=%22$TXBYTES%22" | jq
```

### JSONRPC/HTTP

### JSONRPC/websockets

### Endpoints

An HTTP Get request to the root RPC endpoint (e.g. `http://localhost:46657`) shows a list of available endpoints.

```
Available endpoints:
http://localhost:46657/dump_consensus_state
http://localhost:46657/genesis
http://localhost:46657/net_info
http://localhost:46657/num_unconfirmed_txs
http://localhost:46657/status
http://localhost:46657/unconfirmed_txs
http://localhost:46657/unsafe_stop_cpu_profiler
http://localhost:46657/validators

Endpoints that require arguments:
http://localhost:46657/block?height=_
http://localhost:46657/blockchain?minHeight=_&maxHeight=_
http://localhost:46657/broadcast_tx_async?tx=_
http://localhost:46657/broadcast_tx_sync?tx=_
http://localhost:46657/dial_seeds?seeds=_
http://localhost:46657/subscribe?event=_
http://localhost:46657/unsafe_set_config?type=_&key=_&value=_
http://localhost:46657/unsafe_start_cpu_profiler?filename=_
http://localhost:46657/unsafe_write_heap_profile?filename=_
http://localhost:46657/unsubscribe?event=_
```