Debora is a library that makes a go application self upgradeable.

To run an upgradeable tendermint node, use `tendermint daemon debora`.

This node will be primed to listen for a signal from the developer, and will self upgrade herself if/when the signal is authenticated.

To run a developer node, which can broadcast the signal, use `tendermint daemon dev`.

Then to actually broadcast the signal, run `debora call --remote-port 56565 --commit c012bef03fb38a79a56692b07fd1c056854d0f35 tendermint`, where `c012bef03fb38a79a56692b07fd1c056854d0f35` can be replaced with any hash you'd like to checkout. Alternatively, using `upgrade_debora:<hash>` in place of just the hash will upgrade debora.
