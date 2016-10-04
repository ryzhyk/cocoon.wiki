The Cocoon project applies stepwise-refinement to software-defined networking design and verification.

# The Next Big Thing
> a.k.a the next direction for Cocoon research.

At the highest level, the ambition of Cocoon is to build provably
correct networks.  Modern networks have richer functionality than what
we can currently model in Cocoon.  
- First, in addition to switches and routers, they contain middleboxes, such as load-balancers, firewalls, NATs, application caches, etc.  
- Second, data plane elements can be stateful.  This is primarily the case for middleboxes, but also
increasingly for switches (e.g., both P4 and some OpenFlow extensions
support persistent state within the switch).  

Cocoon currently supports neither middleboxes nor stateful verification.

## Middleboxes
We are specifically considering software defined
middleboxes (further referred to as NFs), which have two properties of
interest to us:

1. Unlike hardware middleboxes, the placement of
NFs can be orchestrated by the SDN controller, which can construct NF
pipelines within physical servers, migrate NFs across servers, and
coordinate NF placement with routing.  We would like to formalize,
verify, and synthesize all these operations in the next version of
Cocoon.  

1. Such middleboxes tend to be simpler, more modular, and
more open than their hardware counterparts, which makes them more
amenable to verification.

In contrast to some existing approaches, which verify formal models of
middleboxes, we are interested in (partially) implementing and verifying
middleboxes in Cocoon.  Specifically, we are considering a gray-box
approach to NF programming.  Simple NFs (e.g, the Maglev example below)
can be fully implemented and verified in Cocoon.  For the more complex
ones we would like to implement enough of the high-level logic to prove
the interesting correctness properties, while abstracting the rest as
RDFs.

## Stateful verification
Many types of middleboxes store persistent
state, typically associated with a class of packets (e.g., a flow, a
specific local or remote address, etc.).  For example, a load balancer
may record associations between network flows and downstream servers
assigned to handle each flow.  This state changes in response to: 

1. packet arrival, 
1. network reconfigurations, 
1. timer events.

Statefulness complicates both specification and verification of
networks.  On the specification side of things, we can no longer model
the network as a function that operates on a single packet.  Instead, we
are now dealing with unbounded sequences of packets and reconfiguration
events, which modify the state of the data plane, potentially effecting
the processing of subsequent packets.  On the verification front, we are
now dealing with unbounded executions and effectively unbounded state
(it is actually bounded, but the bound is very large).

## What's missing in Cocoon

We would like to develop new techniques to
attack these challenges within the refinement-based paradigm of Cocoon.
In particular, we will extend the concepts of roles and modular
refinements to support _stateful roles_ and _state refinement_
(informally, the refined specification of a role can have a different
set of state variables or even partition the abstract state across
multiple roles, while ensuring that the input-output behavior of the
refined specification is a refinement of the abstract behavior).  We
will explore efficient abstraction techniques to reduce the unbounded
state space of the system to a bounded state space that can be
efficiently explored using symbolic search.  We count on the combined
power of abstraction and refinement-based decomposition to make stateful
verification tractable.

In addition, Cocoon will need to support at least two additional
backends:
1. orchestration backend, which produces instructions for the
controller to configure NF placement, and 
1. NF backend, which converts
Cocoon roles into NF implementation for a particular NF framework.
Different roles can be compiled using different backends, so that a
complete Cocoon specification produces a combination of switch flow
tables, orchestration commands, and NF implementations.

### Example: Maglev

We consider Google's Maglev load balancer as our first case
study [1].  The abstract specification of Maglev is simple: "every
packet entering the network must reach one of the worker machines; all
packets that belong to the same flow must be routed to the same worker".
The implementation consists of three tiers of machines: 
1. edge routers that forward incoming packets to one of many 
1. Maglev load balancers, which redistribute packets among 
1. workers.  

Each Maglev
instance stores a map of flow-to-worker assignments (the same flow may
be cached in multiple Maglev instances).  Whenever the set of workers
changes, Maglev re-balances flows among the new set of workers, while
enforcing previously established associations when possible.

This example describes a realistic large-scale system that involves
stateful NFs; yet it is simple enough to fully implement and verify
using Cocoon 2.0.

## Related work

There's been a lot of work recently on NFV frameworks and
on network verification in the presence of middleboxes.  Stateful
network verification is also becoming a hot topic.  We differentiate
ourselves from this previous work in the following ways:

- We aim to provide language and tool support to both program and verify
network designs without enforcing any particular architecture or
optimization strategy [2].
- Cocoon's top-down approach enables end-to-end correctness guarantees
for large networks.  In order to achieve similar guarantees without a
systematic decomposition framework, other approaches perform
decomposition manually via a laborious process that restricts the design
space and potentially introduces errors [3].
- Most previous work considers manually developed middlebox _models_.
In contrast, the gray-box approach, if successful, will avoid the gap
between what is being verified and what actually runs in the network [3].

## Non-goals

We are not aiming to verify stateful routing protocols or
general distributed systems.  Modularizing proofs of such protocols and
systems requires complex invariants relating network topology and
routing state.  These invariants are hard to write and reason about
automatically.

[1] Maglev: A Fast and Reliable Software Network Load Balancer

[2] Stratos: A Network-Aware Orchestration Layer for Virtual Middleboxes
in Clouds

[3] Verifying Isolation Properties in the Presence of Middleboxes