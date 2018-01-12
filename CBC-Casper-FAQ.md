## What is correct-by-construction (CBC) Casper?
CBC Casper is a method for "deriving" [consensus protocols](https://en.wikipedia.org/wiki/Consensus_(computer_science)). Using this method, a family of protocols have been created that enjoy a variety of benefits over traditional consensus protocols. These benefits include:

1. A (relatively) simple [consensus safety proof](https://github.com/ethereum/research/blob/master/papers/cbc-consensus/AbstractCBC.pdf)!
2. No "in-protocol" finality threshold.
3. The ability to trade off latency to finality with number of validators, rather than just network overhead.
4. Theoretically optimal network overhead in the certain cases.

We will explore these benefits (and tradeoffs) throughout the rest of this FAQ!

## What is a "consensus protocol"?
Imagine you are the owner of 10 computers, and you want these computers to agree on a random number between 1 and 100 (for some reason). They aren't very reliable computers, and so you want to make sure that even if some computers act unexpectedly (or totally crash) that the rest of the computers will still be able to agree on a value.

How can you make sure that all non-faulty computers will agree on the same value? This is the fundamental problem of consensus - getting different nodes to decide on the same "output."

To be considered an interesting, a consensus protocol must satisfy a variety of properties. For example, we can't just hardcode every single process to pick the number "1" (this would be super boring), so we only consider non-trivial protocols where nodes must communicate to coordinate their choice.

Furthermore, a consensus protocol must satisfy agreement. This means that any two nodes who decide must decide on the same value (e.g. it's no good if one computer decides "11" and another decides "12"). We will call any consensus protocol that satisfies agreement "safe." That is, a consensus protocol is “safe” (in some context) if it is impossible for two (protocol-following) nodes to make different decisions (in said context).

This definition is littered with the “context” because consensus protocols might fail to be safe in the context of unpredictable network message delays and nodes crashing or misbehaving. For example, if all-but-one of your computers fail, it may be impossible for this lonely one to decide on a number :(.

Note that the "output" of a consensus protocol is not limited to a single number. It could a bit, a number, or an ordered set of transactions - which gives you a reason to find them interesting in the first place!

## Hold up. Isn't CBC Casper just a Proof of Stake (PoS) consensus protocol for a blockchain?

While CBC Casper research started as an exploration of Proof of Stake consensus protocols for public blockchains, it has evolved into a more general branch of research. Currently, there are a four consensus protocols that exist in the CBC family:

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
You can read a wonderful FAQ about PoS [here](https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ).

## How does Casper the Friendly GHOST (TFG) relate to other branches of Ethereum PoS research?
The other main branch of Ethereum PoS research is known as Casper the Friendly Finality Gadget (Casper FFG - aka "Vitalik's Casper"). Both Casper TFG and Casper FFG are both PoS consensus protocols for public blockchains. However, the two protocols approach this in dramatically different ways.

Casper FFG is designed as an overlay to an existing PoW blockchain (or any chain with some "block proposal mechanism"). There are epochs of some specified lengths (currently, 50 blocks) where validators are required to "vote" on the chain that they believe to be the canonical one, where two consecutive epochs with >2/3 votes-by-weight results in the first epoch being "finalized". This approach is heavily inspired by existing BFT consensus algorithms like [PBFT](http://pmg.csail.mit.edu/papers/osdi99.pdf) and [Tendermint](https://tendermint.com/static/docs/tendermint.pdf), although FFG is much simpler than these protocols due to it's single message type (a vote). You can read read more about Casper FFG [here](https://ethresear.ch/t/casper-ffg-with-one-message-type-and-simpler-fork-choice-rule/103/40).

Casper TFG is a much more dramatic overhaul to blockchain consensus and cannot be layered on top of an existing PoW chain. Fundamentally, it differs from the finality gadget because the votes themselves become blocks. Along with this change, there is no concept of an epoch; validators make, send and receive blocks while detecting "finality" on blocks further back in the chain.

As a result of these differences, the finality gadget is much easier to implement on the existing Ethereum chain, and so will likely be the first PoS protocol used by Ethereum (yay!). In the future, the two branches of research will continue to inform each other as PoS continues to evolve and improve.

## What is a decision, and how does they relate to PoS consensus protocols?

Let's return to our previous example about consensus. You have 10 computers that are attempting to agree on a number between 1 and 100. In traditional consensus literature, at the end of the consensus protocols execution, nodes "decide" on an output. In the case of our example, this means nodes would decide on a value like "76."

If you're coming from the blockchain world, the concept of a decision might seem a bit strange. For Proof-of-Work blockchains that exist today, instead of permanently deciding that block X will be at height Y, this block becomes "increasingly safe" as other blocks are built on top of it. It's easy to imagine that deciding on a block in a PoW blockchain and refusing to revert might lead permanent forks in the blockchain.

Thus, instead of having a permanent "decision" on what block will be at what height (ignoring checkpointing), nodes maintain an "estimate" of what they think the blockchain is, where this estimate becomes more sure over time (hopefully!).

However, in the case of a PoS protocol (at least any of the Casper flavor), we attempt to give nodes the ability to make decisions that are safe in some context. That is, it is impossible for two (protocol-following) nodes to make different decisions (in said context).

## Wait, are you talking about adding developer checkpointing to PoS?

No. Casper PoS protocols give nodes the ability to a) detect finality on blocks, and b) decide on these blocks. After deciding, nodes will refuse to revert from these blocks.

## Wait, what is finality?

In all current Casper iterations (and any good PoS protocol), there is a concept of economic finality. Generally, this means that, if a block has economic finality of X, then the only way the canonical history will contain a conflicting block is if someone (or some group) burns at least X.

TODO: Explain more... tie this into the proof outline below!


## How do estimates and decisions relate to the consensus safety proof for all CBC Casper protocols?
Although the consensus safety proof for all CBC Casper protocols is relatively simple (check out [Paxos](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf) :D), it's still worth working through without any notation. The goal of a consensus safety proof is to show that, for any two nodes (we may say validators) that make a decision on some value, they are deciding on the same value.

Here is an very-rough outline of the CBC Casper safety proof:

1. Each validator has seen some set of messages, including the messages from themselves. This set of messages is called a "view" or some "protocol state".
2. From this protocol state, a validator can make an "estimate" about what the result of the consensus protocol will be. For example, in binary consensus, a validator might make an estimate that says "0" or "1". In blockchain consensus, a validator would make an estimate that says "The tip of the blockchain is the block with hash 0xaf42b...".
3. Now, we can define something called estimate safety. An estimate is safe in a protocol state if it will be the estimate in all future protocol states. For example, for binary consensus, if a validator can say "My estimate is 1, and no matter what messages I receive in the future, my estimate will be 1", then the estimate "1" is safe.

The final step of the proof is to show that deciding on an estimate when it has estimate safety is consensus safe. That is, if validator 1 detects their estimate E_1 is safe, and validator 2 detects their estimate E_2 is safe, then it must be that E_1 and E_2 do not conflict with each other. For example, in binary consensus, if two validators detect estimate safety, they must both have estimates of "0" or both of "1".

The intuition to show this is fairly straight forward. First, notice that we can construct a shared future protocol state for these two validators by having them each show each other all of the messages that they have seen. Now, as this a future protocol state, their estimates cannot have changed (due to the definition of estimate safety), and thus, they must not be conflicting estimates (as we cannot have conflicting estimates from the same protocol state).

It's worth noting that we left out any mention of byzantine faults from our consensus safety proof for clarity reasons. These can be added in pretty simply, by saying that a protocol state stops being a future protocol state if there too many byzantine faults in it. For more detail here, we recommend checking out the [Casper TFG spec](https://github.com/ethereum/research/blob/master/papers/CasperTFG/CasperTFG.pdf).


## How do validators actually detect estimate safety?
In the above safety proof, we just assumed that validators were able to detect when their estimates are safe. However, to actually give a complete specification for a consensus protocol, we need to give these validators a way of detecting estimate safety.

We do this by specifying a variety of "safety oracles" for validators to use. These safety oracles are run on the protocol state (or view) a validator is currently in along with some estimate. They return true or false depending on if this estimate is safe in this view. Some safety oracles can explicitly calculate the (minimum amount of) fault tolerance that the passed in estimate has, as well.

Currently, all existing safety oracles have been inspired by the ideal adversary.

## What is the ideal adversary?
The ideal adversary is a certain type of safety oracle. Essentially, an ideal adversary safety oracle works by simulating the entire rest of the network trying to convince you that your estimate is not the valid estimate.

The intuition is that if this ideal adversary cannot convince you to change your estimate, then certainly nothing will be able to convince you to change your estimate. After all, nothing else is as perfect as the ideal adversary <3.


## What safety oracles exist today?
Currently, there are three safety oracles that exist in the PoC codebase.

1. [Adversary Oracle](https://github.com/ethereum/cbc-casper/blob/master/casper/safety_oracles/adversary_oracle.py)
This oracle follows from the ideal adversary. Given a view and some estimate to attack, the ideal adversary creates models of all other validators in the network. It then proceeds to simulate an "attack" on the given estimate. If it can change the estimate in the view to a different estimate by message passing between the other simulated validators, then the attack succeeds, and the estimate is not safe. Else, the estimate is safe.

Note that this oracle is not an "ideal" adversary, as this would likely be too inefficient to run. Instead, this oracle converts any given view to a "binary version" and runs the attack on this. For example, you can imagine the estimate "Block 0x1b532... is the block at height 100" can be reframed as "True or False, Block 0x1b532... is the block at height 100." This allows us to make some efficiency gains in regards to the adversaries attack, as well as making reasoning about the effectiveness of the adversary easier.

This technique of using a lower-bound on the oracle is used in a variety of safety oracles, as in general it makes reasoning about the oracle easier and running them more efficient.

2. [Clique Oracle](https://github.com/ethereum/cbc-casper/blob/master/casper/safety_oracles/clique_oracle.py)
This oracle also descends from the ideal adversary, but in a different way than the Adversary oracle above. This oracle can be thought of to be the ideal adversary looking at a given view and deciding if it is worth attacking in the first place.

First, from the view and given candidate estimate, we construct a graph in the following way:
1. Create a node for each validator in the graph.
2. Consider each pair of validators.
3. If this pair of validators each have a latest message from each other with the candidate estimate, and cannot see a message from each other in the future that is not on the candidate estimate, create an edge between them.

The name of this oracle gives a good clue as to the next step: we search for the biggest clique of validators that are "stuck" on the candidate estimate. If this clique is greater than 50% by weight, then we can say that we have some degree of fault tolerance on this estimate. Otherwise, the majority of validators are not locked into this estimate, and we cannot say this estimate is safe.

Note that this oracle is also a lower bound and will only recognize safety in certain situations.

3. [Turan Oracle](https://github.com/ethereum/cbc-casper/blob/master/casper/safety_oracles/turan_oracle.py)
This oracle uses a very similar process to the Clique oracle in that it considers edges between validators in graph. However, instead of performing a search for the largest clique in this graph (or even constructing the graph), this graph uses [Turan's Theorem](https://en.wikipedia.org/wiki/Tur%C3%A1n%27s_theorem) to find the minimum size of a clique that must exist in this graph.

From there, it uses the same process as above to detect if the estimate is safe as well as calculate the (minimum amount of) fault tolerance that must exist on this estimate.

There are many other designs for oracles that may/will exist in the future that should be explored!


## Isn't it easy to recognize other trivial cases where we have safety?
For example, if all of the validators have the same estimate, can we safely decide on that estimate? Surprisingly, no. It's worth talking about this because it's actually fairly unintuitive.

To detect safety, we need to be able to say more than just "validators latest messages have the same estimate," as there may be as-of-yet-undelivered messages floating around the network. This is a result of wanting to be able to have a consensus protocol that is safe with no timing assumptions!

Reasoning about the possible existence of these messages (and figuring out if there's any possibility they will change validator's estimates) is exactly what the oracles described above do.


## How does Casper TFG relate to other Proof of Stake protocols that exist today?
TODO

This excludes Casper FFG. It is asynchronously safe, and provides explicit safety guarantees.


## What is an "in-protocol" finality threshold?
TODO

No defined 1/3

## Why is not having an "in-protocol" finality threshold useful?
TODO

Removes incentives for cartelization (autocorrect tries to say caramelization here, which I hope it removes incentives for as well :) )


## Is CBC Casper efficient?
When considering the efficiency, there are two main considerations: network overhead and validator overhead.

Network overhead can be reduced in a variety of ways.


For validator overhead, there are a couple ways we can make things better:
1. Forkchoice efficiency gains
2. More efficient safety oracles

# How does the CBC approach relate to sharding?

Sharding is a proposed method for scaling blockchains. You can read an FAQ about it [here](https://github.com/ethereum/wiki/wiki/Sharding-FAQ). 

In general, this is a very active area of research. It's possible that a sharding approach will fit nicely into the CBC approach.

Info is sparse, but you can read (a little bit) more [here](https://twitter.com/VladZamfir/status/945358660187893761).
