## What is correct-by-construction (CBC) Casper?
CBC Casper is a method for "deriving" [consensus protocols](https://en.wikipedia.org/wiki/Consensus_(computer_science)). Using this method, a family of protocols have been created that enjoys a variety of benefits over traditional consensus protocols. These benefits include:

1. A (relatively) simple [consensus safety proof](https://github.com/ethereum/research/blob/master/papers/cbc-consensus/AbstractCBC.pdf)!
2. No "in-protocol" finality threshold.
3. The ability to trade off latency to finality with number of validators, rather than just network overhead.
4. Theoretically optimal network overhead in the certain cases.

We will explore these benefits (and tradeoffs) throughout the rest of this FAQ!

## What is a "consensus protocol"?
Imagine you are the owner of 10 computers, and you want these computers to agree on a random number between 1 and 100 (for some reason). They aren't very reliable computers, so you want to make sure that even if some computers act unexpectedly (or totally crash) that the rest of the computers will still be able to agree on a value.

How can you make sure that all non-faulty computers will agree on the same value? This is the fundamental problem of consensus - or getting different nodes to decide on the same "output."

To be considered interesting, a consensus protocol must satisfy a variety of properties. For example, we can't just hardcode every single computer to pick the number "1" (this would be super boring), so we only consider non-trivial protocols where nodes must communicate in order to coordinate their choice.

Furthermore, we want to make sure that any two nodes who decide must decide on the same value (e.g. it's no good if one computer decides "11" and another decides "12"). We call any consensus protocol that satisfies agreement "safe." That is, a consensus protocol is “safe” (in some context) if it is impossible for two (protocol-following) nodes to make different decisions (in said context).

This definition is littered with the “context” because consensus protocols might fail to be safe in the context of unpredictable network message delays and nodes crashing or misbehaving. For example, if all-but-one of your computers fail, it may be impossible for this lonely computer to decide on a number :(.

Note that the "output" of a consensus protocol is not limited to a single number. It could be a bit, a number, or even an ordered set of transactions or logs, which hopefully helps you understand why we are interested in them in the first place.

## Hold up. Isn't CBC Casper just a Proof of Stake (PoS) consensus protocol for a blockchain?

While CBC Casper research started as an exploration of Proof of Stake consensus protocols for public blockchains, it has evolved into a more general branch of research. Currently, there are a five consensus protocols that exist in the CBC family:

1. Casper the Friendly Binary Consensus Protocol:
  - Validators agree on 0 or 1
2. Casper the Friendly Ordinal Consensus Protocol:
  - Validators agree on a number
3. Casper the Friendly List Orderer
  - Validators agree on the ordering of a list
4. Casper the Friendly GHOST Protocol:
  - Validators agree on a blockchain
5. Casper the Friendly Concurrent Schedule Replication Protocol:
  - Validators agree on a concurrent schedule

Casper the Friendly GHOST (Casper TFG) is designed to be a Proof of Stake consensus protocol for a public blockchain, while the other consensus protocols listed above may be appropriate for other situations.

## Wait, what's Proof of Stake?
You can read a great FAQ about PoS [here](https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ).

## How does Casper the Friendly GHOST (TFG) relate to other branches of Ethereum PoS research?
The other main branch of Ethereum PoS research is known as Casper the Friendly Finality Gadget (Casper FFG). Both Casper TFG and Casper FFG are both PoS consensus protocols for public blockchains. However, the two protocols approach this in dramatically different ways.

Casper FFG is designed as an overlay to an existing PoW blockchain (or any chain with some "block proposal mechanism"). There are _epochs_ of some specified lengths (currently, 50 blocks) during which validators are supposed to "vote" on the chain that they believe to be the canonical one. When two consecutive epochs achieve >2/3 votes-by-weight, the first epoch of these epochs is "finalized". This approach is heavily inspired by existing BFT consensus algorithms like [PBFT](http://pmg.csail.mit.edu/papers/osdi99.pdf) and [Tendermint](https://tendermint.com/static/docs/tendermint.pdf), but FFG is simpler in that it only requires one message type (a vote). You can read read more about Casper FFG [here](https://ethresear.ch/t/casper-ffg-with-one-message-type-and-simpler-fork-choice-rule/103/40).

Casper TFG is a much more dramatic overhaul to blockchain consensus and cannot be layered on top of an existing PoW chain. Fundamentally, it differs from the finality gadget because the blocks themselves become the votes. Along with this, there is no concept of an epoch; validators make, send and receive blocks while detecting "finality" on blocks further back in the chain.

As a result of these differences, the finality gadget is much easier to implement on the existing Ethereum chain, and so will likely be the first PoS protocol used by Ethereum (yay!). In the future, the two branches of research will continue to inform each other as PoS continues to evolve and improve.

## What is a decision? How do decisions relate to PoS consensus protocols?

Let's return to our previous example where we have 10 computers that are attempting to come to consensus on a number between 1 and 100. In traditional consensus literature, at the end of the consensus protocol's execution (and if things go well), protocol-following nodes decide on an output of the consensus algorithm. In our example, for example, nodes could end the protocol by deciding on a value like "76".

If you're coming from the current public blockchain world, the concept of a decision might seem strange to you. After all, for all proof-of-work blockchains that exist today, explicit decisions like this aren't made; instead of permanently deciding that some block will be at some height, blocks become increasingly safe as they get further back in the chain, but if some higher-weight chain is seen at any point in the future, this block may be reverted.

Thus, instead of ever making explicit decisions about what the value of the consensus is, nodes in PoW land maintain an "estimate" of what they think the value of consensus is. In a network where miners are mining new blocks and the network is delivering them as expected, this estimate becomes more-and-more sure over time (as more blocks are built on top).

However, the PoS protocols we discuss here (both CBC Casper and Casper FFG) attempt to give nodes the ability to make decisions on blocks. Furthermore, these decisions are "safe", in that it is impossible for two (protocol-following) nodes to make conflicting decisions (in some context). This has a number of benefits.

## Wait, making decisions on blocks? Are you talking about adding developer checkpoints?

Nope! Casper PoS protocols give nodes the ability to make decisions on blocks all by themselves. No developer checkpoints are necessary!

## How do estimates and decisions relate to the CBC Casper consensus safety proof? Also, what's a consensus safety proof?
A consensus safety proof, unsurprisingly, is what lets us call CBC Casper consensus protocols "safe." That is, it is a proof that protocol-following nodes will make the same correct decision (in some context).

There are two interesting aspects of the CBC Casper safety proof: first, it's very simple (compare it to something like [Paxos](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf)); second, this same proof is shared by every single protocol that is derived using the CBC Casper method. Here, we're going to work through the proof without any notation, but if you want a much-more-formal version, you can check out the [Abstract CBC Casper Paper](https://github.com/ethereum/research/blob/master/papers/cbc-consensus/AbstractCBC.pdf).

Here is a very rough outline of the safety proof:

1. Every validator maintains a set of message they have seen. This is called a "view" or "protocol state."
2. From this protocol state, a validator can use an "estimator function" to make an estimate about the current value of the consensus. For example, in binary consensus, the estimator would return a "0" or "1". In blockchain consensus, the estimator would say "the tip of the blockchain is the block with hash 0xaf42b...".
3. Now, we define "estimate safety". An estimate is safe in a protocol state if it will be the estimate for any future protocol state. For example in binary consensus, if a validator can say "My estimate is 1, and no matter what messages I receive in the future, my estimate will be 1", then the estimate "1" is safe.

To complete the proof, we can show that making a decision on a safe estimate is consensus safe. That is, if validator 1 detects their estimate _e1_ is safe and validator 2 detects that their estimate _e2_ is safe, it must be that _e1_, _e2_ do not conflict with each other. For example, in binary consensus, it should be impossible for one validator to detect safety on "1" while another detects safety on "0."

To show that estimate safety leads to consensus safety is fairly straight forward. First, notice that we can construct a future-protocol state that both validators share by having each of them share all the messages they've seen with the other. By the definition of estimate safety, the estimate in the protocol state must be the same as both of their previous estimates. As one protocol state cannot have two conflicting estimates, thus these two validators must have not had conflicting estimates when they detected estimate safety!

It's worth noting that we left out any mention of byzantine faults from our consensus safety proof. These can be added in fairly easily by saying that a protocol state stops being a future protocol state if there too many byzantine faults in it. For more details, we recommend checking out the [Casper TFG spec](https://github.com/ethereum/research/blob/master/papers/CasperTFG/CasperTFG.pdf).


## How do validators actually detect estimate safety?
In the above safety proof, we said that validators could make decisions on estimates that are safe. Thus, to complete the specification of our CBC Casper protocols, we must give validators a technique for detecting when their estimates are safe, so they can actually make decisions!

We do this by specifying a variety of "safety oracles" for validators to use. Safety oracles take as input a protocol state and some estimate, and return true if the estimate is safe in that view and false otherwise.

Furthermore, we specify some safety oracles that can explicitly calculate the "amount of safety" that an estimate has.


## What is the ideal adversary?
The ideal adversary is a type of safety oracle. Essentially, the ideal adversary safety oracle works by simulating the entire rest of the network trying to convince you to change your estimate.

The intuition is that if this ideal adversary cannot convince you to change your estimate, then certainly no set of new messages will be able to convince you to change your estimate. After all, nothing else is as perfect as the ideal adversary <3.


## What safety oracles exist today?
Currently, there are three safety oracles that exist in the PoC codebase.


### [Adversary Oracle](https://github.com/ethereum/cbc-casper/blob/master/casper/safety_oracles/adversary_oracle.py)
This oracle follows directly from the ideal adversary. Given a protocol state and some estimate, the adversary oracle creates models of all other validators in the network and simulates these validators conspiring to change this estimate.

If it can simulate some protocol execution that leads to this estimate changing, then the attack has succeed, and the oracle will return false, as the estimate is not safe. If it can find no future protocol state where the estimate is different, then the estimate is safe, and the oracle returns true.

Note that this adversary oracle is not the ideal adversary. Simulating _every_ possible future protocol state would take a bit too much work, so instead this oracle only considers a subset of all future possible states. It does this by converting a view into a "binary version," and then attacking this. For example, you can imagine the estimate "Block 0x1b532... is the block at height 100" can be reframed as "True or False, Block 0x1b532... is the block at height 100."

This technique of making the oracle a lower-bound is used in all current safety oracles, as it generally makes reasoning about the oracle easier and running them more efficient.

### [Clique Oracle](https://github.com/ethereum/cbc-casper/blob/master/casper/safety_oracles/clique_oracle.py)
This oracle is also a descendant of the ideal adversary. The Clique Oracle can be thought of as the ideal adversary looking at a given view and deciding if it is worth attacking in the first place.

First, from the protocol state and given estimate, we construct a graph in the following way:
1. Create a node for each validator in the graph.
2. Consider each pair of validators.
3. If this pair of validators each have a latest message from each other with the given estimate and cannot see a message from each other in the future that is not on the given estimate, create an edge between them.

The name of this oracle gives a good clue as to the next step: we search for the biggest clique of validators in the graph. If this clique is greater than 50% by weight, then we can say that we have some degree of fault tolerance on this estimate. Otherwise, the majority of validators are not locked into this estimate, and we cannot say this estimate is safe.

The intuition for this oracle is fairly straight forward: as the estimator functions are determined by validator weight, if the majority of validator weight is locked into seeing a single estimate, this estimate is safe.

Note that this oracle is also a lower bound and only recognizes safety in certain situations.

### [Turan Oracle](https://github.com/ethereum/cbc-casper/blob/master/casper/safety_oracles/turan_oracle.py)
This oracle uses a very similar process to the Clique oracle, in that it considers edges between validators in graph. However, instead of performing a search for the largest clique in this graph (or even constructing the graph), the oracle uses [Turan's Theorem](https://en.wikipedia.org/wiki/Tur%C3%A1n%27s_theorem) to find the minimum size of a clique that must exist in this graph.

From there, it uses the same process as above to detect if the estimate is safe as well as calculate the (minimum amount of) safety that must exists on this estimate.


There are many other designs for oracles that may/will exist in the future that should be explored (go for it :) ).

## Isn't it easy to recognize some trivial cases where an estimate is safety? For example, if all of the validators have the same estimate, can we safely decide on that estimate?
Surprisingly, no. It's worth talking about this because it's actually fairly unintuitive.

To detect safety, we need to be able to say more than just "validators latest messages have the same estimate," as there may be as-of-yet-undelivered messages floating around the network. This is a result of wanting to be able to have a consensus protocol that is safe with no timing assumptions!

Reasoning about the possible existence of these messages (and figuring out if there's any possibility they will change validator's estimates) is exactly what the oracles described above do.


## How does Casper TFG relate to other Proof of Stake protocols that exist today?
TODO

## What is an "in-protocol" finality threshold?
TODO


## Why is the usual finality threshold 1/3?
As we explore above, we need two things to be true. First, we don't want validators that are following the protocol to make different decisions (safety), and we don't want them to never be able to make a decision (liveness).

Now, let's say we have `n` total nodes who are trying to reach consensus. Let's say that there are `f` byzantine nodes, which means there are `n - f` non faulty nodes. Finally, we say that at least `t` nodes must agree for these to be a decision.

First, let us consider safety. Let's say that the `n - f` nodes are split into two equally sized groups of `(n - f) / 2`. Because the `f` nodes may act arbitrarily and tell each equal sized group different things, we want to make sure that `(n - f) / 2 + f` nodes isn't enough to make a decision. If it is, the two equal sized groups could decide different things, and we would have a safety failure. Thus, `(n - f) / 2 + f < t`.


Now, let us consider liveness. We want to make sure that the `n - f` nodes can continue to make progress in the case that the `f` faulty nodes totally go offline. Thus, we know that as `t` nodes must be in agreement to reach consensus, `n - f >= t`.

Thus, we can combine our two constraints: `n - f >= t`, and `(n - f) / 2 + f < t`:

`n - f > (n - f) / 2 + f`

`n/3 > f`

Thus, we know that we can tolerate at most less than `n / 3` faults. A more rigorous proof can be found here: where?


## Why can't other consensus protocols have a out of protocol finality threshold?
TODO: Points about PBFT, Tendermint, and rounds (and not knowing when to advance). Talk about how FFG may be able to remove the safety threshold.


## Why is not having an "in-protocol" finality threshold useful?
When there is an in-protocol defined 1/3 safety threshold, this creates some easily found size for cartels for form around.

For example, a cartel a little bigger than 2/3 has the ability to finalize any / all blocks while ignoring the other validators, and a cartel a little bigger than 1 / 3 has the ability to stop any / all blocks from being finalized.

Furthermore, let's consider the cartel that's a little bigger than 2/3 by weight. In this case, the addition of more validators does not contribute any extra safety (is this true?)

TODO!

## Is CBC Casper efficient?
When talking about efficiency (specifically for Casper TFG), there's two important efficiency considerations: validator overhead and network overhead.

For validators, there are two main sources of work: running the forkchoice and detecting safety. In both cases, there are efficiency optimizations we can make.

The optimizations to the forkchoice are fairly straight forward. As the forkchoice follows the Greedy Heaviest Observed Subtree Rule, you can imagine we can take some graph G that represents the blocks and reduce it to some graph G', where G' is a graph with the minimal number of nodes that are needed for the forkchoice to run.

For example, let's imagine we have a super simple graph G, with blocks A, B, and C, where A <- B <- C. Let's call A the genesis block. In this case, it's clear that determing the forkhoice is pretty easy: the intermediate node B isn't really needed - and so we could remove it in graph G'.


The safety oracle optimizations are described in more detail above. In general, safety oracles can be make more efficient by making them a lower bound. (NOTE: interesting tradeoff of forkchoice and safety. Something that's bad at reognzing safety makes the forkchoice work harder.)

For network overhead, CBC Casper is actually quite unique. We can dance around the triangle: TODO: Add the tradeoff triangle!
2. More efficient safety oracles

# How does the CBC approach relate to sharding?

Sharding is a proposed method for scaling blockchains. You can read an FAQ about it [here](https://github.com/ethereum/wiki/wiki/Sharding-FAQ).

In general, this is a very active area of research. It's possible that a sharding approach will fit nicely into the CBC approach. At a high level, you can imagine that higher security shards constrain the forkchoice of lower security shards to specific blocks.

Info is sparse, but you can read (a little bit) more [here](https://twitter.com/VladZamfir/status/945358660187893761).
