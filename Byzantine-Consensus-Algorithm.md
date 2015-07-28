## State Machine Overview

At each height of the blockchain a round-based protocol is run to determine
the next block. Each round is composed of three "steps" (`Propose`, `Prevote`, and
`Precommit`), along with two special steps `Commit` and `NewHeight`.  _NOTE: We use the term "step" rather than "state" here to distinguish from application state in the rest of the documentation and code._

In the optimal scenario, the order of steps is:
```
NewHeight -> (Propose -> Prevote -> Precommit)* -> Commit -> NewHeight -> etc...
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
- `NewHeight`, `NewRound`, `Propose`, `Prevote`, `Precommit` represent state machine states. (aka `RoundStep`).
- To "prevote" or "precommit" something means to broadcast a [`prevote vote`](Block-Structure#vote) or [`precommit vote`](Block-Structure#vote) for something.
- `(H,R)` refers to the consensus round R to decide a block at height H.
- A vote "at `(H,R)`" is a vote signed with `(H,R)` in the [`sign-bytes`](Block-Structure#vote).
- +2/3 is short for "2/3 or more"
- A set of +2/3 of prevotes for a particular block or <nil> at (H,R) is called a POL (proof-of-lock).

## Background Gossip

Upon connection initiation and after each state machine transition, a peer broadcasts its new state (height, round, step) to all neighboring peers.

Furthermore, there is constant and fairly throttled streams of information in the background, depending on the node's current height/round/step state, and the peer's professed height/round/step state.

- Nodes gossip `PartSet` parts of the current round's proposer's proposed block.  A LibSwift inspired algorithm is used to quickly broadcast blocks across the gossip network.
- Nodes gossip prevotes/precommits.  NODE_A that is ahead of NODE_B can send NODE_B prevotes or precommits for NODE_B's current round or NODE_B's next round, to enable it to skip forward sooner.
- Nodes gossip prevotes for the proposal's `POL` (proof-of-lock) round if proposed.
- Nodes gossip to nodes lagging in blockchain height with block validations.
- Nodes opportunistically gossip `HasVote` messages to hint peers as to which votes it has.

## Proposals

A proposal is signed and published by the designated proposer at each round.  The proposer is chosen by a deterministic and non-choking round robin selection algorithm that selects proposers in proportion to their voting power. `TODO document and link to RR algorithm`

A proposal at `(H,R)` is composed of a proposed block of height H, and optionally a `POL` round number.
- The `POL` round number `R'` (where `R'` < `R`) is set to the latest `POL` round known to the proposer.
- If the proposer is locked on a block, it must include a `POL` round for the proposal.

## POL and Justification of votes
  A set of +2/3 of prevotes for a particular block or <nil> at (H,R) is called a POL (proof-of-lock).
  A POL for <nil> might instead be called a proof-of-unlock, but it's better to have a single terminology for both.
  Each precommit which changes the lock at round R must be justified by a POL
  where +2/3 prevoted for some block or <nil> at some round, equal to or less than R,
  but greater than the last round at which the lock was changed.
    POL = Proof-of-Lock = +2/3 prevotes for block B (or +2/3 prevotes for <nil>) at (H,R)
    lastLockChangeRound < POLRound <= newLockChangeRound
  Without the POLRound <= newLockChangeRound condition, an unlock would be possible from a
  future condition that hasn't happened yet, so it destroys deterministic accountability.
  The point of the above inequality is to ensure that changes in the lock (locking/unlocking/lock-changing)
  are always justified by something that happened "in the past" by round numbers, so if there is a problem,
  we can deterministically figure out "when it was caused" and by who.
  If there is a blockchain halt or fork, the blame will fall on +1/3 of Byzantine voting power =
	who cannot push the blame into earlier rounds. (See lemma 4).

### NewRound Step (height:H,round:R)
- Set up new round.                                              --> goto `Propose(H,R)`
- NOTE: Not much happens in this step. It exists for clarity.

### Propose Step (height:H,round:R)
Upon entering `Propose`:
- The designated proposer proposes a block at (H,R).

The `Propose` step ends:
- After `timeoutPropose` after entering `Propose`.               --> goto `Prevote(H,R)`
- After receiving proposal block and all POL prevotes.           --> goto `Prevote(H,R)`
- After any +2/3 prevotes received at (H,R+1).                   --> goto `Prevote(H,R+1)`
- After any +2/3 precommits received at (H,R+1).                 --> goto `Precommit(H,R+1)`
- After +2/3 precommits received for a particular block.         --> goto `Commit(H)`

### Prevote Step (height:H,round:R)
Upon entering `Prevote`, each validator broadcasts its prevote vote.

- If the validator is locked on a block, it prevotes that.
- Else, if the proposed block from `Propose(H,R)` is good, it prevotes that.
- Else, if the proposal is invalid or wasn't received on time, it prevotes `<nil>`.

The `Prevote` step ends:
- After +2/3 prevotes for a particular block or `<nil>`.         --> goto `Precommit(H,R)`
- After `timeoutPrevote` after receiving any +2/3 prevotes.      --> goto `Precommit(H,R)`
- After any +2/3 prevotes received at (H,R+1).                   --> goto `Prevote(H,R+1)`
- After any +2/3 precommits received at (H,R+1).                 --> goto `Precommit(H,R+1)`
- After +2/3 precommits received for a particular block.         --> goto `Commit(H)`

### Precommit Step (height:H,round:R)
Upon entering `Precommit`, each validator broadcasts its precommit vote.
- If the validator had seen +2/3 of prevotes for a particular block from `Prevote(H,R)`, it locks (changes lock to) that block and precommits that block.
- Else, if the validator had seen +2/3 of prevotes for `<nil>`, it unlocks and precommits `<nil>`.
- Else, if +2/3 of prevotes for a particular block or `<nil>` is not received on time, it precommits what it's locked on, or `<nil>`.

The Precommit step ends:
- After +2/3 precommits for a particular block.                  --> goto `Commit(H)`
- After +2/3 precommits for `<nil>`.                             --> goto `NewRound(H,R+1)`
- After `timeoutPrecommit` after receiving any +2/3 precommits.  --> goto `NewRound(H,R+1)`
- After any +2/3 prevotes received at `(H,R+1)`.                 --> goto `Prevote(H,R+1)`
- After any +2/3 precommits received at `(H,R+1)`.               --> goto `Precommit(H,R+1)`

### Commit Step (height:H)
- Set `CommitTime = now()`
- Wait until block is received.                                  --> goto `NewHeight(H+1)`

### NewHeight Step (height:H)
- Move `Precommits` to `LastCommit` and increment height.
- Set `StartTime = CommitTime+timeoutCommit`
- Wait until `StartTime` to receive straggler commits.           --> goto `NewRound(H,0)`

## Proofs

### Proof of Safety
If a good validator commits at round R, it's because it saw +2/3 of precommits at round R.
This implies that (assuming tolerance bounds) +1/3 of honest nodes are still locked at round R+1.
These locked validators will remain locked until they see +2/3 prevote for something
else, but this won't happen because +1/3 are locked and honest.

### Proof of Liveness
- Lemma 1: If +1/3 good nodes are locked on two different blocks, the proposers' `POLRound` will eventually cause nodes locked from the earlier round to unlock.

`timeoutProposalR` increments with round `R`, while the block.size && POL prevote size are fixed, so eventually we'll be able to "fully gossip" the block & POL.

- Lemma 2: If a good node is at round `R`, neighboring good nodes will soon catch up to round `R`.

- Lemma 3: If a node at `(H,R)` receives +2/3 prevotes for a block (or +2/3 for `<nil>`) at `(H,R+1)`, it will enter `NewRound(H,R+1)`.

## Accountability

TODO