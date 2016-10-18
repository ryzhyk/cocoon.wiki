#Intro
 
One of the complications that arise in stateful network verification, compared to the stateless case, is the need to reason about multiple concurrent behaviors. These include multiple packets traversing the network simultaneously, as well as controller-triggered configuration transactions, which can occur concurrently with respect to each other and to packet transfers. Both packets and configuration transactions can change the state of the dataplane in ways that do not appear atomic with respect to other packets and transactions. Moreover, packets can be buffered, reordered, and dropped, further increasing the state space to be explored during verification.

In order to achieve scalable verification, we want to separate problems related to concurrency and atomicity from refinement-based verification, i.e., we want to decompose the network into roles, refine each role, and verify the refinements assuming _sequential_ semantics, where the network processes each packet to completion before starting to process the next packet. We would then generate a concurrent implementation of the final specification whose externally visible behavior is consistent (in some sense, which needs to be defined) with the verified sequential behavior.  Clearly, this cannot be done in an efficient way in the general case and requires a _statically enforceable programming discipline_, which restricts both the expressible network behaviors, as well as how these behaviors are specified.

In this note, we explore what such a discipline might look like. To this end, we consider a series of examples that represent common stateful network design patterns and discuss how each of them can be formalized and verified, while abstracting away concurrency, but without sacrificing correctness.

#Example 1: Service Chaining

Consider a service chain consisting of an intrusion detector (IDS) followed by a NAT.  Using Cocoon-style pseudo-code, a high-level specification of this behavior might look as follows:

    role HostOut[] =
      if IDS.check(pkt) {
          pkt := NAT.handle_packet(pkt);
          send ExternalPort
      }

Here IDS and NAT are stateful objects whose state can potentially change with each method invocation.  One possible refinement of this specification is shown below:

IDS and NAT functionality is implemented by separate physical servers; VLAN tags are used to identify the current state of the packet (not processed by any middlebox/processed by IDS/processed by both IDS and NAT); the switching fabric is configured to forward packets based on a combination of the destination address and VLAN tag. Intuitively, this implementation correctly captures the designer's intention, but is it a correct formal refinement of the abstract specification? The answer depends on the exact semantics of the specification. In particular, if we interpret the abstract specification as a sequential program that processes each packet to completion before accepting the next packet, then the above implementation is not correct: the switching fabric may reorder packets, leading to packets being processed by IDS and NAT in different order, updating the state of the two middleboxes in a way that is not consistent with any possible sequential ordering.  Depending on the exact implementation of IDS and NAT, this may lead to externally visible behaviors that are not possible under sequential ordering.

We discuss several ways to remedy this problem:

1. We may interpret the abstract spec as a concurrent program, executed by multiple parallel threads, one thread per packet traversing the network. While the refinement relation may hold under such concurrent semantics, this is hardly a good solution, as it exposes the programmer to notoriously error-prone shared-memory programming.
1. Another option is to verify that the specific implementations of IDS and NAT used by the network are commutative, i.e., not sensitive to the order in which packets are delivered to the NF (there probably exist other sufficient correctness conditions). However in general this is not the case for many real-world NF implementations.  Besides, this approach requires access to the implementation, which may otherwise be abstracted away if we are not interested in verifying internal behavior of each NF.
1. Alternatively, we may modify the implementation to enforce consistent packet ordering across all NFs in the chain, e.g., by recording sequence numbers inside packets and reconstructing packet sequences before delivering packets to each NF.  However, this implementation introduces unnecessary overhead.  In this example, the two NFs process packets independently and do not need to be coordinated. Instead, we should relax the abstract specification to not require such coordination.
1. Our preferred solution is to relax the abstract specification along the following lines: