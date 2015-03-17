Tendermint exposes the following restful endpoints to its JSON RPC.

### /net_info

### /status

### /blockchain

```
curl -X POST http://localhost:8081/get_block
```

Returns:

```
{
    "Data": {
        "BlockMetas": [],
        "LastHeight": 0
    },
    "Status": "OK"
}
```

### /get_block

### /broadcast_tx

### /get_account

### /get_storage

### /list_validators

### /call

### /develop/list_accounts

### /develop/sign_tx
/develop/gen_priv_account
/develop/get_logs