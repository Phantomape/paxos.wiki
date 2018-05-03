Welcome to the paxos wiki!

# Algorithm

There are three kind of roles in Paxos, namely Proposer, Acceptor, Learner. These roles are not exclusive, which means one process can be both, e.g. Proposer and Acceptor.

In distributed system, we want different machines to agree on sth., say value in database, and the condition for settling on the value are:
1. Proposer: value accepted by a majority of Acceptors
2. Acceptor: value accepted by itself
3. Learner: value accepted by Acceptor

## Proposer

### Prepare
Before a Proposer proposes a value, it should learn whether a value can be chosen in the proposal. Only can they propose their own value if no value has been chosen in the learning process. This process is in Prepare() method.

### Accept
If the proposer receives the requested responses from a majority of the acceptors, then it can issue a proposal with number n and value v , where v is the value of the highest-numbered proposal among the
responses, or is any value selected by the proposer if the responders reported no proposals.

## Acceptor
It can receive two kinds of requests from proposers: prepare requests and accept requests. An acceptor can ignore any request without compromising safety.

## Workflow

**Phase 1**
* A _Proposer_ selects a proposal number n and sends a prepare request with number n to a majority of _Acceptors_.
* If an acceptor receives a prepare request with number n greater than that of any prepare request to which it has already responded, then it responds to the request with a promise not to accept any more proposals numbered less than n and with the highest-numbered proposal (if any) that it has accepted.

**Phase 2**
* If the proposer receives a response to its prepare requests (numbered n) from a majority of acceptors, then it sends an accept request to each of those acceptors for a proposal numbered n with a value v , where v is the value of the highest-numbered proposal among the responses, or is any value if the responses reported no proposals.
* If an acceptor receives an accept request for a proposal numbered n, it accepts the proposal unless it has already responded to a prepare request having a number greater than n.

# Reference:
1. [Paxos algorithm](http://linbingdong.com/2017/04/17/分布式系列文章——Paxos算法原理与推导/)