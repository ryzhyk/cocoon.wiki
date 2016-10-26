#Introduction

We describe an approach to stateful network verification with some initial evaluation.

We address the two main challenges in stateful verification:
- _Packet buffering and reordering:_ while in stateless verification it is sufficient to consider an individual packet traversing the network, in the stateful case, the effect of concurrent updates to network state by multiple packets may not be consistent with sequential execution and therefore cannot be safely ignored.
- _Unbounded state:_ the network may contain an unbounded (or bounded but very large) number of stateful elements (switches, routers, NFs). Besides, every stateful node may contain an unbounded number of state variables, e.g., one per network flow
- _Unbounded execution traces:_ while considering a bounded number of input packets may help find bugs, strong correctness guarantees require considering unbounded packet sequences

The above factors call for the use of conservative approximations to make the verification problem tractable.  Our proposed approach can be summarized as follows:

- We model a stateful network as a _multithreaded_ system with _cooperative concurrency_. We introduce one thread per packet traversing the network (the number of such threads is unbounded).  Switches and NFs process packets _atomically_; sending the packet over a network link corresponds to a _yield_, which allows other threads to be scheduled.  This precisely models unbounded buffering and reordering.  Likewise, the SDN controller is modeled using one or more concurrent threads that update data plane state.  Updates to individual switches or NFs are atomic; while multiple updates are separated by yields.
- We use thread-modular reasoning to reduce the undecidable problem of verifying a system with unbounded number of threads to a bounded and small number of threads.  Specifically, we only consider one packet thread.  Whenever the thread yields, we overapproximate possible changes to the network state by all other packet threads instead of evaluating those threads efficiently.  The specific approximation technique we use at the moment


#Case study 