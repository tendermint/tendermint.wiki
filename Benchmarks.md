**Q: How many txs/sec can Tendermint process?**

This depends on what kind of data structure holds the account data, what the persistence strategy is, how many accounts there are, and how many transactions there are in a block, and other factors.

Keeping 1M accounts *in memory* with the existing IAVLTree (which is a self-balancing) with no Merkle hashing yields about 42000 transactions per second.

```bash
$ go test -bench=. merkle/*.go
  100000	     23564 ns/op
```

Merkle hashing would be performed in batch between blocks, in this case.  Storage could run in the background.