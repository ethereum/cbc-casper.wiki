# CBC Casper Resource List

The following resources contain an overview of the talks, papers, blog posts, and tweets that are most relevant to understanding CBC Casper.

Note that the research has been in a constant state of evolution for the past 3 or so years. As such, some of the information in the videos, papers, etc, might be outdated. That being said, each category is organized with relevance in mind, with the most introductory resources (hopefully) towards the top.

P.S. If you have a resource that you think would be helpful that isn't already on the list, let us know about it [here](https://gitter.im/cbc-casper/Lobby). Thanks!

## Recent Presentations on Casper
Here are the most recent presentations, so you can jump into the current bleeding-edge research.

#### [EDCON Toronto Slides](https://docs.google.com/presentation/d/1aQhdfjTgmoD4Q_arTjcr9_07O4fDjnLCrzrB_Dn-mhI/edit?usp=sharing) (1 hr slides)
Understand CBC Casper protocol states and their relationship to the safety proof as well as the FLP impossibility result.

#### [RChain Developer's Conference Slides](https://docs.google.com/presentation/d/1I15PD5cV-OxL9I45B-cX6KTPwQJQu4BYgHfLwLthByg/edit?usp=sharing) (1 hr slides)
A similar presentation to above, understand the safety proof and more about Casper protocol states.

#### [ETHCC Slides](https://docs.google.com/presentation/d/1rK23UeddFVHRbJNHpPj6RvMc5KP0eCQOaczFgJGgQbs/edit?usp=sharing) (2 hr slides)
A very-thorough introduction to both parts of the safety proof as well as specifications of specific Casper protocols


## Introductions to Casper
Great starting points for understanding the problem of consensus, Casper terminology, and the structure of CBC Casper protocols!

#### [Casper the Friendly Binary Consensus Protocol](https://www.youtube.com/watch?v=4LhC-jDaI00) (21 min video)
This CBC Casper protocol, unsurprisingly, has nodes agree on a single bit (either 0 or 1). This video provides an introduction to the [problem of consensus](https://github.com/ethereum/cbc-casper/wiki/CBC-Casper-FAQ#what-is-a-consensus-protocol), a lot of terminology, and the most basic CBC Casper protocol there is!


#### CBC Casper Safety Proof: [Part 1](https://www.youtube.com/watch?v=6boQSQ7IuNY) and [Part 2](https://www.youtube.com/watch?v=o6-XwnnHT8U) (40 min video)
Walks through the CBC Casper safety proof. If you're not sure what a safety proof is, or you want to walk through the proof again, see [here](https://github.com/ethereum/cbc-casper/wiki/FAQ#how-do-estimates-and-decisions-relate-to-the-cbc-casper-consensus-safety-proof-also-whats-a-consensus-safety-proof).


#### [Casper the Friendly Ghost Overview and Specification](https://www.youtube.com/watch?v=z3sY8zZRPtw) (26 min video)
Casper The Friendly Ghost is the blockchain version of CBC Casper. This video provides a comprehensive overview of the specification for the blockchain protocol, as well as some nice visualizations of a blockchain being built!


#### [CBC Casper FAQ](https://github.com/ethereum/cbc-casper/wiki/FAQ) (20 min read)
Provides an answer to many of the common questions about CBC Casper. If you have questions that aren't answered, feel free to ask them [here](https://gitter.im/cbc-casper/Lobby)!


## Casper and Sharding
Introduction to how blockchain sharding fits into the CBC approach. You can find a great FAQ on sharding [here](https://github.com/ethereum/wiki/wiki/Sharding-FAQ)

#### [CBC Casper / Sharding](https://www.youtube.com/watch?v=qDa4xjQq1RE) (46 min video)
A video that gives an overview of the CBC approach and formal safety proof, as well as provides an introduction to a sharded blockchain in the context of CBC Casper.
#### [Initial Sharding Ideas Pictures](https://twitter.com/VladZamfir/status/945358660187893761) (1 tweet :D)
A tweet with some nice visualizations of what a CBC Sharded blockchain might look like.

#### [WIP Sharding Definitions](https://raw.githubusercontent.com/wiki/ethereum/cbc-casper/graphics/Always-Final.jpg)
Definitions for specifying a sharding solution that allows for cross-shard atomic transactions based on "merge" blocks, which are blocks created on two different shards. A WIP :) !


## Specifications
Much-more rigorous specifications of the CBC Casper framework and protocols!

#### [A Template for Correct-by-Construction Consensus Protocols](https://github.com/ethereum/research/blob/master/papers/cbc-consensus/AbstractCBC.pdf) (X min read)
Provides the formal safety proof that all CBC Casper protocols share, as well as uses parts of proof to provide insight into the problem of consensus.

#### [Casper the Friendly Ghost: A Correct-by-Construction Blockchain Consensus Protocol](https://github.com/ethereum/research/blob/master/papers/CasperTFG/CasperTFG.pdf) (X min read)
Uses the above safety proof to create two protocols: one for coming to consensus on a bit, and the other for coming to consensus on a blockchain. Contains formal specifications for all the intricate details of the protocols, the forkchoice, and a safety oracle!


## Miscellaneous
Various resources that might be interesting and relevant to understanding CBC Casper, consensus in general, or other branches of Ethereum PoS research.

#### [Ethereum Sharding: Overview and Finality](https://medium.com/@icebearhww/ethereum-sharding-and-finality-65248951f649) (9 min read)
A great overview of Casper FFG and it's relationship to Ethereum's initial sharding plans, with some comparisons to CBC Casper as well.


#### [Consensus Compare: Casper vs. Tendermint](https://blog.cosmos.network/consensus-compare-casper-vs-tendermint-6df154ad56ae) (16 min read)
Comparison between Tendermint consensus and Casper, both FFG and CBC.
