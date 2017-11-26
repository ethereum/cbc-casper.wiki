## What is correct-by-construction (CBC) Casper?
CBC Casper is a method for "deriving" [consensus protocols](https://en.wikipedia.org/wiki/Consensus_(computer_science)), as well as a family of consensus protocols that have been derived using this method. Because all of these consensus protocols are derived from the CBC approach, they satisfy the same [consensus safety proof](https://github.com/ethereum/research/blob/master/papers/cbc-consensus/AbstractCBC.pdf).

There are some benefits that consensus protocols in this family enjoy as a result of being derived by the CBC method:
1. No "in-protocol" finality threshold.
2. The ability to trade off latency to finality with number of validators, rather than just network overhead.
3. Theoretically optimal network overhead in the certain cases.
4. A (relatively) very simple safety proof!

We will explore these benefits (and tradeoffs!) throughout the rest of the FAQ.

## Is CBC Casper a Proof-of-Stake protocol?

Although CBC Casper is well suited to public blockchains as a Proof of Stake consensus algorithm, it can be used in other settings as well. If validators are all given the same weight, CBC Casper could effectively be used as a "regular" consensus protocol.

In fact, due to the theoretically optimal overhead it can offer in some situations, it may be very well suited for some traditional applications of consensus protocols.

## Wait, what's Proof of Stake?
An overview of Proof of Stake can be found [here](https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ).

## How does this relate to Casper the Friendly Finality Gadget (Casper FFG)?
Casper FFG and CBC Casper (specifically, Casper the Friendly Ghost [TFG]) are both consensus protocols that attempt to give clients the ability to "make decisions" with finality. However, the two protocols do this in dramatically different ways.

Casper FFG is designed as an overlay to an existing PoW blockchain (or any chain with some "block proposal mechanism"). There are epochs of some specified lengths (currently 50 blocks) where validators are required to "vote" on the chain that they believe to be the canonical one, where two consecutive epochs with >2/3 votes-by-weight results in finality for the first epoch. This approach is heavily inspired by existing BFT consensus algorithms like [PBFT](http://pmg.csail.mit.edu/papers/osdi99.pdf) and [Tendermint](https://tendermint.com/static/docs/tendermint.pdf), although FFG is much simpler at this point due to the single message type (a vote).

Casper TFG is more dramatic overhaul to blockchain consensus, and as a result cannot be added "on-top" of an existing protocol. Fundamentally, it differs from Casper FFG because it changes votes themselves to blocks.

The above differences make Casper FFG much easier to implement on the existing Ethereum chain (or any PoW blockchain for that matter), meaning it will likely be the first PoS protocol that is used by Ethereum. The research will likely to inform each other into the future as PoS continues to evolve an improve.  

## I don't follow the consensus safety proof. What's the intuition here, and how does estimate safety relate?
Although the consensus safety proof for all CBC Casper protocols is relatively simple (check out [Paxos](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf) :D), it's still worth working through without any notation. The goal of a consensus safety proof is to show that, for any two nodes (we may say validators) that make a decision on some value, they are deciding on the same value.

Here is an very-rough outline of the CBC Casper safety proof:

1. Each validator has seen some set of messages, including the messages from themselves. This set of messages is called a "view" or some "protocol state".
2. From this protocol state, a validator can make an "estimate" about what the result of the consensus protocol will be. For example, in binary consensus, a validator might make an estimate that says "0" or "1". In blockchain consensus, a validator would make an estimate that says "The tip of the blockchain is the block with hash 0xaf42b...".
3. Now, we can define something called estimate safety. An estimate is safe in a protocol safe if it will be the estimate in all future protocol states. For example, for binary consensus, if a validator can say "My estimate is 1, and no matter what messages I receive in the future, my estimate will be 1", then the estimate "1" is safe.

The final step of the proof is to show that deciding on an estimate when it has estimate safety is consensus safe. That is, if validator 1 detects their estimate E_1 is safe, and validator 2 detects their estimate E_2 is safe, then it must be that E_1 and E_2 do not conflict with each. For example, in binary consensus, if two validators detect estimate safety, they must both have estimates of "0" or both of "1".

The intuition to show this is fairly straight forward. First, notice that we can construct a shared future protocol state for these two validators by having them each show each other all of the messages that they have seen. Now, as this a future protocol state, their estimates cannot have changed (due to the definition of estimate safety), and thus, they must not be conflicting estimates (as we cannot have conflicting estimates from the same protocol state).

It's worth noting that we left out any mention of byzantine faults from our consensus safety proof for clarity reasons. These can be added in pretty simply, by saying that a protocol state stops being a future protocol state if there too many byzantine faults in it. For more detail here, we recommend checking out the [Casper TFG spec](https://github.com/ethereum/research/blob/master/papers/CasperTFG/CasperTFG.pdf).


## How do validators actually detect estimate safety?
In the above safety proof, we just assumed that validators were able to detect when their estimates are safe. However, to actually give a complete specification for a consensus protocol, we need to give these validators a way of detecting estimate safety.

We do this by specifying a variety of "safety oracles" for validators to use. These safety oracles are run on the protocol state (or view) a validator is currently in along with some estimate. They return true or false depending on if this estimate is safe in this view. Some safety oracles can explicitly calculate the (minimum amount of) fault tolerance that the passed in estimate has, as well.

Currently, all existing safety oracles have been inspired by the ideal adversary.

## What is the ideal adversary?
The ideal adversary is a way of generating a safety oracle. TODO

The intuition is that if this ideal adversary cannot convince you that your estimate is different, then certainly nothing will be able to convince you that you estimate is different. After all, nothing else is as perfect as the ideal adversary <3.


## What safety oracles exist today?
Mostly-ideal adversary
- showing the best messages is hard. So we make compromises and get a lower bound...

Clique Oracle
- still inspired from ideal adversary, but just looks at the state of the view without trying to attack it.

Turan Oracle
- Also looks at the view, but uses some graph theory theorems to not do search of graph.

There are others that exist hypothetically, but have not been implemented yet.


## How does Casper TFG relate to other Proof of Stake protocols that exist today?
This excludes Casper FFG. It is asynchronously safe, and provides explicit safety guarantees.

## What is an "in-protocol" finality threshold?
No defined 1/3

## Why is not having an "in-protocol" finality threshold useful?
Removes incentives for cartelization


## Is CBC Casper efficient?
When considering the efficiency, there are two main considerations: network overhead and validator overhead.

Network overhead can be reduced in a variety of ways.


For validator overhead, there are a couple ways we can make things better:
1. Forkchoice efficiency gains
2. More efficient safety oracles
