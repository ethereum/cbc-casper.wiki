## Is cbc-casper a Proof-of-Stake protocol?

Although cbc-casper is well suited to public blockchains as a Proof of Stake consensus algorithm, it can be used in other settings as well. Because each validator contributes the forkchoice and safety with some amount of weight, cbc-casper can effectively be used a "regular" consensus protocol if validators are given uniform weight.

In fact, it may be very well suited to situations  , due to the fact that, in optimal conditions, it can reach an overhead of 1 message per finalize block.

## Wait, what's Proof of Stake?
An overview of Proof of Stake can be found [here](https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ).

## How does this relate to Casper the Friendly Finality Gadget (Vitalik's Casper)?
FFG is born more out of BFT literature.

It is a simpler solution.

The two branches of research influence eachother.


## Is cbc-casper efficient?
When considering the efficiency, there are two main considerations: network overhead and validator overhead.

Network overhead can be reduced in a variety of ways.


For validator overhead, there are a couple ways we can make things better:
1. Forkchoice efficiency gains
2. More efficient safety oracles
