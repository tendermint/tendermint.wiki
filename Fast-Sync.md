In a proof of work blockchain, syncing with the chain is the same process as staying up-to-date with the consensus: download blocks, and look for the one with the most total work. In proof-of-stake, the consensus process is more complex, as it involves rounds of communication between the nodes to determine what block should be committed next. Using this process to sync up with the blockchain from scratch can take a very long time. It's much faster to just download blocks and check the merkle tree of validators than to run the real-time consensus gossip protocol. 

To support faster syncing, tendermint offers a `fast-sync` mode, which can be enabled in the config file. In this mode, the tendermint daemon will sync hundreds of times faster than if it used the real-time consensus process. Once caught up, we'd like the daemon to switch out of fast sync and into the normal consensus mode. However, determining that we've "caught up" can be tricky. 

Here's how we do it now. Every 10 seconds, we check on our requests for blocks. If all available requests are pending and peerless, and we have at least 3 peers, it's a good indication that there are no more known blocks on the network. In other words, we're synced.

Note this is a  very strict condition. If just a single peer tells us about some block, we will not join the consensus. However, if we check the block and its invalid, the peer will be punished. So rather quickly we should find out if there are any more legitimate blocks on the network. It may be necessary to tune the parameters.

NOTE: this means that if you have less than 3 peers, you will NEVER get out of fast-sync mode, and hence will never join consensus. If you are running a chain with a single validator, the chain will make no progress unless fast-sync is disabled!

We may need to finesse these requirements eg. to handle smaller networks (maybe then we check if we're connected to enough validators)