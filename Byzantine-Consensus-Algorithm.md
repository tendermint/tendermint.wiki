## Terms
- The network is composed of optionally connected _nodes_.  Nodes directly connected to a particular node are called _peers_.
- The consensus process in deciding the next block (at some _height_ `H`) is composed of one or many _rounds_.
- `NewHeight`, `Propose`, `Prevote`, `Precommit`, and `Commit` represent state machine states of a round. (aka `RoundStep` or just "step").
- A node is said to be _at a (certain) height, round, and step_, or `(H,R,S)`.  Sometimes the height is implied.  Sometimes both the height and round are implied.  Sometimes the step is omitted, as in `(H,R)`.
- To _prevote_ or _precommit_ something means to broadcast a [_prevote vote_](Block-Structure#vote) or [_precommit vote_](Block-Structure#vote) for something.
- A vote _at `(H,R)`_ is a vote signed with the bytes for `H` and `R` included in its [`sign-bytes`](Block-Structure#vote).
- _+2/3_ is short for "2/3 or more"
- A set of +2/3 of prevotes for a particular block or `<nil>` at `(H,R)` is called a _proof-of-lock_ or _POL_ for short. _NOTE: A POL for `<nil>` may better be called a proof-of-unlock_

## State Machine Overview

At each height of the blockchain a round-based protocol is run to determine
the next block. Each round is composed of three _steps_ (`Propose`, `Prevote`, and
`Precommit`), along with two special steps `Commit` and `NewHeight`.

In the optimal scenario, the order of steps is:
```
NewHeight -> (Propose -> Prevote -> Precommit)+ -> Commit -> NewHeight ->...
```

The sequence `(Propose -> Prevote -> Precommit)` is called a _round_. There may be more than one round required to commit a block at a given height.  Examples for why more rounds may be required include:

- The designated proposer was not online.
- The block proposed by the designated proposer was not valid.
- The block proposed by the designated proposer did not propagate in time.
- The block proposed was valid, but +2/3 of prevotes for the proposed block were not received in time for enough validator nodes by the time they reached the `Precommit` step.  Even though +2/3 of prevotes are necessary to progress to the next step, at least one validator may have voted `<nil>`.
- The block proposed was valid, and +2/3 of prevotes were received for enough nodes, but +2/3 of precommits for the proposed block were not received for enough validator nodes.

Some of these problems are resolved by moving onto the next round & proposer.  Others are resolved by increasing certain round timeout parameters over each successive round.

## State Machine Diagram
```
                            +-------------------------------------+
                            v                                     |(Wait til `CommmitTime+timeoutCommit`)
                      +-----------+                         +-----+-----+
         +----------> |  Propose  +--------------+          | NewHeight |
         |            +-----------+              |          +-----------+
         |                                       |                ^
         |(Else, after timeoutPrecommit)         v                |
   +-----+-----+                           +-----------+          |
   | Precommit |  <------------------------+  Prevote  |          |
   +-----+-----+                           +-----------+          |
         |(When +2/3 Precommits for block found)                  |
         v                                                        |
   +--------------------------------------------------------------------+
   |  Commit                                                            |
   |                                                                    |
   |  * Set CommitTime = now;                                           |
   |  * Wait for block, then stage/save/commit block;                   |
   +--------------------------------------------------------------------+
```

## Background Gossip

A node may not have a corresponding validator private key, but it nevertheless plays an active role in the consensus process by relaying relevant meta-data, proposals, blocks, and votes to its peers.  A node that has the private keys of an active validator and is engaged in signing votes is called a _validator-node_.  All nodes (not just validator-nodes) have an associated state (the current height, round, and step) and work to make progress.

Between two nodes there exist a `Connection`, and multipexed on top of this connection are fairly throttled `Channel`s of information.  Among some of these channels is implemented an epidemic gossip protocol to bring peers up to speed on the most recent state of consensus.  For example,

- Nodes gossip `PartSet` parts of the current round's proposer's proposed block.  A LibSwift inspired algorithm is used to quickly broadcast blocks across the gossip network.
- Nodes gossip prevote/precommit votes.  NODE_A that is ahead of NODE_B can send NODE_B prevotes or precommits for NODE_B's current round or NODE_B's next round, to enable it to progress to the next round.
- Nodes gossip prevotes for the proposed POL (proof-of-lock) round if one is proposed.
- Nodes gossip to nodes lagging in blockchain height with block [validations](Block-Structure#validation) for older blocks.
- Nodes opportunistically gossip `HasVote` messages to hint peers what votes it already has.
- Nodes broadcast their current state to all neighboring peers. (but not not gossiped further)

There's more, but let's not get ahead of ourselves here.

## Proposals

A proposal is signed and published by the designated proposer at each round.  The proposer is chosen by a deterministic and non-choking round robin selection algorithm that selects proposers in proportion to their voting power. (see [implementation](https://github.com/tendermint/tendermint/blob/develop/state/validator_set.go#L46))

A proposal at `(H,R)` is composed of a proposed block of height `H`, and optionally a POL round number `POLRound`.
- `POLRound` is set to the latest POL round known to the proposer where `POLRound` <= Proposer's current round.
- If the proposer is locked on a block, it must include a `POLRound` in the proposal.

### NewHeight Step (height:H) (Link)
This is [declared at the bottom](#newheight-step-heighth) for clarity.

### Propose Step (height:H,round:R)
Upon entering `Propose`:
- The designated proposer proposes a block at `(H,R)`.

The `Propose` step ends:
- After `timeoutProposeR` after entering `Propose`.              --> goto `Prevote(H,R)`
- After receiving proposal block and all prevotes at `POLRound`. --> goto `Prevote(H,R)`
- After any +2/3 prevotes received at `(H,R+1)`.                 --> goto `Prevote(H,R+1)`
- After any +2/3 precommits received at `(H,R+1)`.               --> goto `Precommit(H,R+1)`
- After +2/3 precommits received for a particular block.         --> goto `Commit(H)`

### Prevote Step (height:H,round:R)
Upon entering `Prevote`, each validator broadcasts its prevote vote.

- First, if the validator is locked on a block proposed at round `OldLockRound` but now has a proof-of-lock for something else at round `POLRound` where `OldLockRound < POLRound <= R`, then it unlocks.
- If the validator is still locked on a block, it prevotes that.
- Else, if the proposed block from `Propose(H,R)` is good, it prevotes that.
- Else, if the proposal is invalid or wasn't received on time, it prevotes `<nil>`.

The `Prevote` step ends:
- After +2/3 prevotes for a particular block or `<nil>`.         --> goto `Precommit(H,R)`
- After `timeoutPrevote` after receiving any +2/3 prevotes.      --> goto `Precommit(H,R)`
- After any +2/3 prevotes received at `(H,R+1)`.                 --> goto `Prevote(H,R+1)`
- After any +2/3 precommits received at `(H,R+1)`.               --> goto `Precommit(H,R+1)`
- After +2/3 precommits received for a particular block.         --> goto `Commit(H)`

### Precommit Step (height:H,round:R)
Upon entering `Precommit`, each validator broadcasts its precommit vote.
- If the validator had seen +2/3 of prevotes for a particular block from `Prevote(H,R)`, it locks (changes lock to) that block and precommits that block.
- Else, if the validator had seen +2/3 of prevotes for `<nil>`, it unlocks and precommits `<nil>`.
- Else, if +2/3 of prevotes for a particular block or `<nil>` is not received on time, it precommits what it's locked on, or `<nil>`.

The Precommit step ends:
- After +2/3 precommits for a particular block.                  --> goto `Commit(H)`
- After +2/3 precommits for `<nil>`.                             --> goto `Propose(H,R+1)`
- After `timeoutPrecommit` after receiving any +2/3 precommits.  --> goto `Propose(H,R+1)`
- After any +2/3 prevotes received at `(H,R+1)`.                 --> goto `Prevote(H,R+1)`
- After any +2/3 precommits received at `(H,R+1)`.               --> goto `Precommit(H,R+1)`

### Commit Step (height:H)
- Set `CommitTime = now()`
- Wait until block is received.                                  --> goto `NewHeight(H+1)`

### NewHeight Step (height:H)
- Move `Precommits` to `LastCommit` and increment height.
- Set `StartTime = CommitTime+timeoutCommit`
- Wait until `StartTime` to receive straggler commits.           --> goto `Propose(H,0)`

## Proofs

### Proof of Safety
- Assume that at most -1/3 of the voting power of validators is malicious (e.g. not honest).
- If a good validator commits at round `R`, it's because it saw +2/3 of precommits at round `R`.
- This implies that +1/3 of honest nodes are still locked at round `R+1`.
- These locked validators will remain locked until they see +2/3 prevote for something
else, but this won't happen because +1/3 are locked and honest.

### Proof of Liveness
- **Lemma 1**: If +1/3 good nodes are locked on two different blocks, a proposers' `POLRound` will eventually cause nodes locked from the earlier round to unlock.
**Proof**: `timeoutProposalR` increments with round `R`, while the size of a proposal are capped, so eventually we'll be able to "fully gossip" the block & POL.

- **Lemma 2**: If a good node is at round `R`, neighboring good nodes will soon catch up to round `R`.
**Proof**: TODO

### Proof of Fork Accountability
Define the _justification-vote-set_ `JSet(Commit)` of a [commit](Validators#Committing-a-Block) signed by a set of validators `VSet` to be all the prevotes and precommits from each validator in `VSet` from round `0` to round `round(Commit)` (along with some votes from other validators not in `VSet`) such that each vote by a validator in `VSet` can be justified.  For example, if `commit` includes a precommit signed by validator `VAL1`, and `VAL1` had precommitted block `B1` at `R1` and precommitted `B2` at `R2` where `R1 < R2`, then `VAL1`'s lock change at `R2` must be justified by a +2/3 set of prevotes for `B2` at `R2`.

- **Lemma 3**: When a fork is detected by the existence of two conflicting [commits](Validators#Committing-a-Block), the union of the justification-vote-sets for both commits includes double-signing by at least +1/3 of the validator set. **Proof**: TODO

Though no protocol is provided here (yet) for the collection of justification votes in the event of a fork, for now let us note that for blockchains managed by publicly identified validators who can be externally incentivized to justify their votes (e.g. in the court of law or in the court of a public forum), forks are less of a concern than the [halting attack](#Halting-Attack).

## Halting Attack

TODO