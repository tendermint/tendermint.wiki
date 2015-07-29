## State Machine Overview

At each height of the blockchain a round-based protocol is run to determine
the next block. Each round is composed of three "steps" (`Propose`, `Prevote`, and
`Precommit`), along with two special steps `Commit` and `NewHeight`.  _NOTE: We use the term "step" rather than "state" here to distinguish from application state in the rest of the documentation and code._

In the optimal scenario, the order of steps is:
```
NewHeight -> (Propose -> Prevote -> Precommit)* -> Commit -> NewHeight ->...
```

The sequence `Propose -> Prevote -> Precommit` is called a "round". There may be more than one round required to commit a block at a given height.  For example,

- The designated proposer who was supposed to propose was not online.
- The block proposed by the designated proposer was not valid.
- The block proposed by the designated proposer did not propagate in time.

It is also possible for nodes to skip forward in rounds if sufficient evidence exists for it to do so safely.  These conditions are documented in the state transition section later.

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
## Terms
- `NewHeight`, `Propose`, `Prevote`, `Precommit`, and `Commit` represent state machine states. (aka `RoundStep`).
- To "prevote" or "precommit" something means to broadcast a [`prevote vote`](Block-Structure#vote) or [`precommit vote`](Block-Structure#vote) for something.
- `(H,R)` refers to the consensus round `R` to decide a block at height `H`.
- A vote "at `(H,R)`" is a vote signed with `(H,R)` in the [`sign-bytes`](Block-Structure#vote).
- +2/3 is short for "2/3 or more"
- A set of +2/3 of prevotes for a particular block or `<nil>` at `(H,R)` is called a "proof-of-lock" or "POL" for short. _NOTE: A POL for `<nil>` may better be called a "proof-of-unlock"_

## Background Gossip

Upon connection initiation and after each state machine transition, a peer broadcasts its new state (height, round, step) to all neighboring peers.

Furthermore, there is constant and fairly throttled streams of information in the background, depending on the node's current height/round/step state, and the peer's professed height/round/step state.

- Nodes gossip `PartSet` parts of the current round's proposer's proposed block.  A LibSwift inspired algorithm is used to quickly broadcast blocks across the gossip network.
- Nodes gossip prevotes/precommits.  NODE_A that is ahead of NODE_B can send NODE_B prevotes or precommits for NODE_B's current round or NODE_B's next round, to enable it to skip forward sooner.
- Nodes gossip prevotes for the proposed POL (proof-of-lock) round if one is proposed.
- Nodes gossip to nodes lagging in blockchain height with block validations from past blocks.
- Nodes opportunistically gossip `HasVote` messages to hint peers what votes it already has.

## Proposals

A proposal is signed and published by the designated proposer at each round.  The proposer is chosen by a deterministic and non-choking round robin selection algorithm that selects proposers in proportion to their voting power. _TODO: document and link to RR algorithm_

A proposal at `(H,R)` is composed of a proposed block of height `H`, and optionally a POL round number `POLRound`.
- `POLRound` is set to the latest POL round known to the proposer where `POLRound <= Proposer's CurrentRound`.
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

- First, if the validator is locked on a block proposed at round `R` but now has a proof-of-lock for something else at a round `R' > R`, then it unlocks.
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

## Accountability

### POL and Justification of Vote Changes

A node may prevote something at round `R`, but precommit something else at the same round `R`. Or, a node may precommit something at round `R`, but prevote something else at round `R+1`. Lets call such a change in vote a "lock-changing" vote.  Each lock-changing prevote or precommit must be associated with a corresponding proof-of-lock.  We say that the lock-changing vote is _justified_ by a corresponding proof-of-lock.

The round `POLRound` of the justifying POL for a corresponding lock-changing vote at round `R` must satisfy the inequality `POLRound <= R` to preserve strict causality.  The `POLRound` must also be greater than the last round `R'` at which the lock was changed.

``` R' < POLRound <= R ```

The point of the above inequality is to ensure that changes in the lock are justified by something that happened "in the past" by lower round numbers, so if there is a problem, we can deterministically figure out which validators caused a blockchain fork or halt.