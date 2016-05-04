TendermintCore can be configured via a TOML file in `$TMROOT/config.toml`.  Some of these parameters can be overridden by command-line flags.

### Config parameters

* `genesis_file`: The location of the genesis file.  _Default: `$TMROOT/genesis.json`_
* `proxy_app`: The TMSP app endpoint.  _Default: `tcp://127.0.0.1:46658`_
* `moniker`: Name of this node.  _Default: `anonymous`_
* `node_laddr`: TendermintCore listen address.  _Default: `0.0.0.0:46656`_
* `fast_sync`: Whether to sync faster from the block pool.  _Default: `true`_
* `skip_upnp`: Skip UPNP detection.  _Default: `false`_
* `addrbook_file`: Peer address book.  _Default: `$TMROOT/addrbook.json`_.  **NOT USED**
* `priv_validator_file`: Validator private key file.  _Default: `$TMROOT/priv_validator.json`_
* `db_backend`: Database backend for the blockchain and TendermintCore state.  `leveldb` or `memdb`.  _Default: `leveldb`_
* `db_dir`: Database dir.  _Default: `$TMROOT/data`_
* `log_level`: _Default: `info`_
* `rpc_laddr`: RPC listen address. _Default: `0.0.0.0:46657`_
* `prof_laddr`: Profile listen address. _Default: none_
* `revision_file`: **TODO**
* `cswal`: Consensus state WAL.  _Default: `$TMROOT/data/cswal`_
* `cswal_light`: Whether to use light-mode for Consensus state WAL.  _default: `false`_
* `block_size`: Maximum number of block txs.  _Default: `10000`_
* `disable_data_hash`: Disable Merkle-izing block txs. _Default: `false`_
* `timeout_*`: Various consensus timeout parameters **TODO**
* `mempool_*`: Various mempool parameters **TODO**

**TODO** Document command-line flag parameters