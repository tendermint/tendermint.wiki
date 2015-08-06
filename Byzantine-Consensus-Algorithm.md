## Terms
- The network is composed of optionally connected _nodes_.  Nodes directly connected to a particular node are called _peers_.
- The consensus process in deciding the next block (at some _height_ `H`) is composed of one or many _rounds_.
- `NewHeight`, `Propose`, `Prevote`, `Precommit`, and `Commit` represent state machine states of a round. (aka `RoundStep` or just "step").
- A node is said to be _at a (certain) height, round, and step_, or _at `(H,R,S)`_.  Sometimes the height is implied.  Sometimes both the height and round are implied.  Sometimes the step is omitted, as in `(H,R)`.
- To _prevote_ or _precommit_ something means to broadcast a [_prevote vote_](Block-Structure#vote) or [_precommit vote_](Block-Structure#vote) for something.
- A vote _at `(H,R)`_ is a vote signed with the bytes for `H` and `R` included in its [`sign-bytes`](Block-Structure#vote).
- _+2/3_ is short for "more than 2/3"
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
- The block proposed was valid, but +2/3 of prevotes for the proposed block were not received in time for enough validator nodes by the time they reached the `Precommit` step.  Even though +2/3 of prevotes are necessary to progress to the next step, at least one validator may have voted `<nil>` or maliciously voted for something else.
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

Between two nodes there exist a `Connection`, and multipexed on top of this connection are fairly throttled `Channel`s of information.  An epidemic gossip protocol is implemented among some of these channels to bring peers up to speed on the most recent state of consensus.  For example,

- Nodes gossip `PartSet` parts of the current round's proposer's proposed block.  A LibSwift inspired algorithm is used to quickly broadcast blocks across the gossip network.
- Nodes gossip prevote/precommit votes.  NODE_A that is ahead of NODE_B can send NODE_B prevotes or precommits for NODE_B's current round or NODE_B's next round, to enable it to progress to the next round.
- Nodes gossip prevotes for the proposed POL (proof-of-lock) round if one is proposed.
- Nodes gossip to nodes lagging in blockchain height with block [validations](Block-Structure#validation) for older blocks.
- Nodes opportunistically gossip `HasVote` messages to hint peers what votes it already has.
- Nodes broadcast their current state to all neighboring peers. (but is not gossiped further)

There's more, but let's not get ahead of ourselves here.

## Proposals

A proposal is signed and published by the designated proposer at each round.  The proposer is chosen by a deterministic and non-choking round robin selection algorithm that selects proposers in proportion to their voting power. (see [implementation](https://github.com/tendermint/tendermint/blob/develop/state/validator_set.go#L46))

A proposal at `(H,R)` is composed of a block and an optional `POLRound` which is included iff the proposer is locked on a block, and must be less than or equal to the current round.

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
Define the _justification-vote-set_ `JSet` of a [commit](Validators#Committing-a-Block) signed by a set of validators `VSet` to be all the prevotes and precommits from each validator in `VSet` from round `0` to the round of the commit (along with some votes from other validators not in `VSet`) such that each vote by a validator in `VSet` can be justified by votes in `JSet`.  For example, if `commit` includes a precommit signed by validator `VAL1`, and `VAL1` had precommitted block `B1` at `R1` and precommitted `B2` at `R2` where `R1 < R2`, then `VAL1`'s lock change at `R2` must be justified by a +2/3 set of prevotes for `B2` at `R2`.

We say that a justification-vote-set or `JSet` _justifies a set of validators_ if all of their votes at a given height are justified by votes in the `JSet` and none of these validators had signed two conflicting votes of the same kind at the same height, vote, and step.

- **Lemma 3**: When a fork is detected by the existence of two conflicting [commits](Validators#Committing-a-Block), the union of the justification-vote-sets for both commits includes double-signing by at least +1/3 of the validator set. **Proof**: TODO

As a corollary, when there is a fork, an external process can determine the blame by requiring each validator to justify all of its round votes.  The external process is not defined by the Tendermint spec, but must involve the gathering of information in a censorship-resistant medium accessible to all validators, nodes, and thin-clients.  For example, a real-world cryptocurrency blockchain might coordinate on a predetermined public forum to decide on a fork.  Private blockchains administrated jointly by multiple organizations may legally require validators to publish justifications upon blockchain fork events.

### Censorship Attacks

Due to the definition of a block [commit](Validators#committing-a-block), any +1/3 coalition of validators can halt the blockchain by not broadcasting their votes.  Such a coalition can also censor particular transactions by rejecting blocks that include these transactions, though this would result in a significant proportion of block proposals to be rejected, which would slow down the rate of block commits of the blockchain, reducing its utility and value.  The malicious coalition might also broadcast votes in a trickle so as to grind blockchain block commits to a near halt, or engage in any combination of these attacks.

If a global active adversary were also involved, it can partition the network in such a way that it may appear that the wrong subset of validators were responsible for the slowdown.  This is not a limitation of Tendermint, but rather a limitation of all consensus protocols whose network is potentially controlled by an active adversary.

### Overcoming Forks and Censorship Attacks

For both types of attacks, a subset of the validators through external means should coordinate to sign a reorg-proposal that chooses a fork and the initial subset of validators with their aggregate `JSet`.  Clients should verify the signatures on the reorg-proposal, validate the `JSet`, and make a judgement or prompt the end-user for a decision.  For example, a phone wallet app may prompt the user with a security warning, while a refrigerator may accept any reorg-proposal signed by +1/2 of the original validators.  If we further require that validators who sign such a reorg-proposal forego its collateral on all other forks, thin-clients can be assured by up to 1/6 of the bonded collateral (1/6 == 2/3 - 1/2).  Notice that no byzantine fault tolerant algorithm can come to consensus when +1/3 of validators are dishonest, yet a fork assumes that +1/3 of validators have been dishonest by double-signing or lock-changing without justification.  So, signing the reorg-proposal is a coordination problem that cannot be solved internally by any protocol -- not even Tendermint.  It must be provided externally.

Assuming that the external coordination medium and protocol is robust, it follows that forks are less of a concern than [censorship attacks](#censorship-attacks).