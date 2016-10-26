# Intro

Here we collect ideas for stateful verification case studies that we can use to validate Cocoon 2.0.  Interesting case studies involve stateful systems with non-trivial state coordination among NFs or with coordination between NF processing and routing.  

As an example of an _uninteresting_ case study, consider the standard service chaining problem where each traffic class is assigned a sequence of middleboxes it must be sent through (e.g., NAT, IPS, firewall, HTTP cache, etc.)  Although each NF in the chain may be stateful, this state is local to the particular NF.  Hence, the verification task can be decomposed into: 
- verification of the stateless forwarding plane
- verification of individual stateful middleboxes

As an example of a simple, but relevant, case study consider the problem of migrating network flow state from NF instance on server 1 to NF instance on server 2.  In order to implement such migration correctly, the controller must coordinate changes to server 1, server 2, and network switches.  The following migration algorithm avoid race conditions:

1. Configure server 2 to buffer all packet belonging to the flow
1. Read flow state on server 1 and start redirecting all packet in the flow to server 2
1. Install flow state on server 2, stop buffering and start processing flow packets
1. Reconfigure the network fabric to direct th flow to server 2 instead of server 1
1. Wait for all in-flight packets to be delivered to server 2
1. Remove the redirect from server-1

# Case study ideas

1. Service chaining in SoftCell: https://www.cs.princeton.edu/~jrex/papers/softcell13.pdf
1. Service chaining in SIMPLE 
1. Maglev stateful load balancer
1. Distributed firewall
1. iSDX
1. Minlan Yu, Jennifer Rexford, Michael J. Freedman, and Jia Wang, "Scalable flow-based networking with DIFANE" in Proc. ACM SIGCOMM, August 2010.
1. OpenNF: Enabling Innovation in Network Function Control http://opennf.cs.wisc.edu/
1. Split/Merge: System Support for Elastic Execution in Virtual Middleboxes