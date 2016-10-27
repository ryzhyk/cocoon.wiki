#Introduction

We describe an approach to stateful network verification with some initial evaluation.

We address the three main challenges in stateful verification:
- _Packet buffering and reordering:_ while in stateless verification it is sufficient to consider an individual packet traversing the network, in the stateful case, the effect of concurrent updates to network state by multiple packets may not be consistent with sequential execution and therefore cannot be safely ignored.
- _Unbounded state:_ the network may contain an unbounded (or bounded but very large) number of stateful elements (switches, routers, NFs). Besides, every stateful node may contain an unbounded number of state variables, e.g., one per network flow
- _Unbounded execution traces:_ while considering a bounded number of input packets may help find bugs, strong correctness guarantees require considering unbounded packet sequences

The above factors call for the use of conservative approximations to make the verification problem tractable.  Our proposed approach can be summarized as follows:

- As before, we are dealing with a pair of parameterized roles: the _abstract role_ and the _concrete role_. Roles can now have state that persists across multiple packets.  Abstract and concrete states can have different types, i.e., we allow _state refinement_ in addition to _behavioral refinement_.
- We rely on the user to provide a _state invariant_ relating the abstract and the concrete states.  Clearly, this places extra burden on the user, so we may consider automating it in the future.
- We model the SDN controller as a first-class entity.  This is in contrast to the stateless case where the controller is external to the Cocoon program.  The controller reconfigures the network via control transactions, which comprise a series of coordinated updates to the data plane configuration.  These updates are non-atomic, making intermediate configurations visible to packets traversing the network.  Establishing correctness of such updates is part of the verification problem.
- We model a stateful network as a _multithreaded_ system with _cooperative concurrency_. We introduce one thread per packet traversing the network (the number of such threads is unbounded).  Switches and NFs process packets _atomically_, while sending the packet over a network link corresponds to a _yield_, which allows other threads to be scheduled.  This precisely models unbounded buffering and reordering.  Likewise, the SDN controller is modeled using one or more concurrent threads that update data plane state.  Updates to individual switches or NFs are atomic; while multiple updates are separated by yields.
- We use thread-modular reasoning to reduce the undecidable problem of verifying a system with unbounded number of threads to a bounded and small number of threads.  Specifically, we only consider one packet thread.  Whenever the thread yields, we overapproximate possible changes to the network state by all other packet threads instead of evaluating those threads explicitly.  The overapproximation can be either computed automatically or be provided by the user.  We take the latter approach initially, specifically we use the state invariant as the overapproximation. We verify that every atomic block preserves the invariant assuming that the invariant is also preserved across yield's.  Intuitively, we assume that concurrent threads can arbitrarily modify any state variables as long as the concrete and abstract states of the system remain in sync.
- We only consider controllers with a small bounded number of threads for the moment (e.g., single-threaded controllers). We enforce that atomic blocks of controller threads also preserve the state invariant. Thus, the model of the system consists of a packet thread and one or more controller threads.
- The state invariant is also used to conservatively reduce the unbounded verification problem to a bounded one.  We would like to verify that, given an unbounded sequence of input packets, the concrete role produces the same output on each packet as the abstract role (in the deterministic case). We need to consider unbounded packet sequences in order to explore all reachable states of the system. Instead, we use the state invariant to overapproximate the set of reachable states: instead of executing the system for an unbounded number of steps from the initial state, we execute it for exactly one iteration (i.e., for one iteration of the packet thread) assuming that the state invariant holds in the initial state.  We verify that concrete and abstract roles produce identical outputs given this assumption and that the state invariant still holds in the end of the iteration.  In other words, we verify that the state invariant is an _inductive invariant_ of the concurrent system.  This is sufficient to prove equivalence for an unbounded execution.

#Case study 

Consider a network with several servers connected to a single switch.  All servers execute the same stateful NF with per-flow state.  The switch is responsible for delivering each packet to the server assigned to handle the corresponding network flow.  The controller can migrate the flow to another server for load balancing.  Flow migration from server 1 to server 2 involves the following steps, which make sure that all packets in a flow are handled by the same logical NF instance:

1. Configure server 2 to buffer all packet belonging to the flow
1. Read flow state on server 1 and start redirecting all packet in the flow to server 2
1. Install flow state on server 2, stop buffering and start processing flow packets
1. Reconfigure the network fabric to direct th flow to server 2 instead of server 1
1. Wait for all in-flight packets to be delivered to server 2
1. Remove the redirect from server-1

We formalize this in Boogie and verify with Corral (I simplified it a bit for readability). The source code can be found [here](https://github.com/ryzhyk/cocoon/blob/state/experiments/migrate.bpl)

We start with the abstract role definition:

***
    // packet type: We model packets as a struct with two fields: flow id and the payload modeled as mathematical integer
    type Packet = struct {flow: FlowId, payload: int};

    // abstract state: map from flow ID to (Maybe int).  
    type AbsState = [FlowId] MaybeInt;
    var absState: AbsState;

    // uninterpreted constant that represents initial state of a flow
    const MInitState: int;
    
    // variable that stores output of the abstract role
    var absRes: Packet;

    // Abstract role
    procedure AbsRole(packet: Packet)
    {
        var res: (int, Packet);
        // first packet in the flow: initialize per-flow state to MInitState
        if (absState[packet.flow] == Nothing()) {
            absState[packet.flow] := Just(MInitState);
        } 
        // M is an uninterpreted function that models the NF operation: it takes the per-flow NF state and a packet and returns the updated state and the output packet.
        (state', absRes) := M(v#Just(absState[packet.flow]), packet);
        absState[packet.flow] := Just(state');
    }
***

Next, we define concrete state variables:

***
    // - controller state: maps flow id to id of the server currently assigned to handle the flow
    var flowmap: [FlowId] ServerId;

    // - switch state: maps flow id to the server id where flow packets are forwarded.  Note that this can temporarily diverge from the controller state (flowmap) during flow migration.
    var routingTable: [FlowId] ServerId;

    // - server state: maps flow id to local state stored for this flow in the server (only the server assigned to handle the flow will have state associated with the flow; otherwise it maps to Nothing).
    var serverFlows: [ServerId, FlowId] MaybeInt;

    // - server state: maps flow id to id of the server where packets in the flow are to be forwarded.  This is only set during flow migration.
    var serverForward: [ServerId, FlowId] MaybeInt;

    // - server state: maps flow id to true iff flow packets are to be temporarily buffered by the server
    var serverBuffer: [ServerId, FlowId] bool;
***

Note that only the serverFlows variable can be modified by the packet arrival event; all other variables are controlled by the SDN controller, as detailed below.

We define the state invariant relating concrete and abstract states.  This invariant must hold before and after every atomic block in any program thread.  It can only be temporarily violated within an atomic block, as these violations are not visible to the rest of the program:
***
    // State invariant: the server currently assigned to handle the flow (flowmap[flow]) must contain an up-to-date version of the flow state OR it must be configured to buffer flow packets until correct state is installed.
    forall flow: FlowId :: 
        serverFlows[flowmap[flow], flow] == absState[flow]
        || serverBuffer[flowmap[flow], flow]

    // auxiliary procedures that respectively assume and assert that this invariant holds
    procedure assumeStateRefinement();
    procedure assertStateRefinement();
***

Next, we specify concrete behavior. It consists of two procedures that model switch and server roles respectively. Each role executes atomically.  We model sending between roles with a yield.

***
    // switch
    procedure ConcSwitch(packet: Packet)
    {
        var server: ServerId;
        // assume that the state invariant holds in the beginning of the atomic block
        call assumeStateRefinement();
  
        // forward according to the routing table
        server := routingTable[packet.flow];

        // Check that the state invariant still holds at the end of atomic block 
        call assertStateRefinement();
       
        yield;
        
        call ConcServer(server, packet);
    }

    procedure ConcServer(server: ServerId, packet: Packet)
    {
        var server': ServerId;
        var res: StatePacket;
        var packet': Packet;

        // after yield, concurrent packet threads may have changed values of all state variables writable by packet threads (in this case, serverFlows is the only such variable); however the state invariant must still hold.
        havoc serverFlows;
        call assumeStateRefinement();

        // postpone packet processing while (and if) the server is buffering incoming packets
        wait !serverBuffer[server, packet.flow];
        // is the server configured to forward the flow to a different server?
        if (serverForward[server, packet.flow] != Nothing()) {
            // yes -- forward to the new destination
            server' := v#Just(serverForward[server, packet.flow]);
            call assertStateRefinement();
 
            yield;
             
            call ConcServer(server', packet);
        } else {
            // no -- handle the packet locally
            if (serverFlows[server, packet.flow] == Nothing()) {
                // first packet in the flow: initialize per-flow state at the server
                serverFlows[server, packet.flow] := Just(MInitState);
            } 
            // handle the packet and update the state of the NF
            (state', packet') := M(v#Just(serverFlows[server, packet.flow]), packet);
            serverFlows[server, packet.flow] := Just(state');

            // assert that the state invariant between updated concrete state and updated abstract state is preserved.  To this end, push the same packet to the abstract role first to update the abstract state.
            call AbsRole(inpPkt);
            call assertStateRefinement();

            // concrete and abstract outputs must match
            assert absRes == concRes;
        }
    }
***

Next, we model the controller.  In this example, we consider a single-threaded controller that migrates one flow at a time.  We define an inductive invariant on the control state, which allows us to verify the controller by considering a single control transaction.  We verify that migrating a single flow preserves the invariant.  Provided that the invariant also holds in the initial state, this guarantees that it holds after any number of control transactions.

***
    // Controller invariant
    (forall flow: FlowId :: routingTable[flow] == flowmap[flow]) &&
    (forall server: ServerId, flow: FlowId :: serverBuffer[server, flow] == false) &&
    (forall server: ServerId, flow: FlowId :: serverForward[server, flow] == Nothing())

    // auxiliary procedures that respectively assume and assert that this invariant holds
    procedure assumeControllerInvariant();
    procedure assertControllerInvariant();
***

The following procedure models a single control transaction that migrates a flow across servers.  It consists of several atomic actions listed above.  We check that all atomic actions preserve the state invariant, as this invariant must be preserved by all atomic actions in the system.  In contrast, the controller invariant must hold in the beginning and the end of the control transaction only.

***
    // controller thread: models a single control transaction
    procedure controller()
    {
        var flowstate : MaybeInt;
        var flow: FlowId;
        var dst: ServerId;
        var src: ServerId;

        // Assume that the controller invariant holds before the transaction
        call assumeControllerInvariant();

        call assumeStateRefinement();
        // pick a flow
        havoc flow;
        src := flowmap[flow];

        // pick a new destination for the flow
        havoc dst;
        assume dst != src;

        // - start buffering at the destination
        serverBuffer[dst, flow] := true;
        call assertStateRefinement();

        yield;

        // - start redirecting at the source; remove state at the source
        call assumeStateRefinement();
        serverForward[src, flow] := Just(dst);
        flowstate := serverFlows[src, flow];
        serverFlows[src, flow] := Nothing();
        flowmap[flow] := dst;
        call assertStateRefinement();

        yield;

        // - install state on the destination
        call assumeStateRefinement();
        serverFlows[dst, flow] := flowstate;
        serverBuffer[dst, flow] := false;
        call assertStateRefinement();

        yield;

        // - redirect in the switch
        call assumeStateRefinement();
        routingTable[flow] := dst;
        call assertStateRefinement();

        yield;

        // - wait for all buffered packets to be delivered, remove redirect
        call assumeStateRefinement();
        assume concRunning == false;
        serverForward[src, flow] := Nothing();
        call assertStateRefinement();
        
        // verify that the invariant still holds, i.e., it is an inductive invariant
        call assertControllerInvariant();
    }
***

Finally, we define the main procedure, which spawns packet and controller threads:

***
    // Flag set to true by the packet thread when the packet is in the network and used by the controller thread to wait for all packets that where in flight during the control transaction to be delivered.

    var concRunning: bool;

    // packet thread
    procedure pkt_thread(p: Packet)
    {
        concRunning := true;
        call ConcSwitch(p);
        concRunning := false;
    }

    // input packet
    var inpPkt: Packet;

    procedure {:entrypoint} main() 
    {
        // generate random input packet
        havoc inpPkt;
        
        // spawn packet and controller threads
        async call pkt_thread(inpPkt);
        async call controller();
    }
***

Corral verifies this program in 2.5s. 

#Discussion

- I believe that this approach to network verification is sound (does not miss any bugs), but of course incomplete (may reject correct programs due to overapproximation).
- We rely on user-provided inductive state and controller invariants to bound the number of threads (to 2) and the number of thread iterations (to 1).  However, the state of the program is still unbounded.  Instead of employing some form of abstraction, we rely on Z3's symbolic decision procedure for arrays to handle the unbounded state.
- In this example, the controller only appears at the concrete level, i.e., control transactions do not change the abstract behavior.  This may not always the case.  We will explore controller refinements in subsequent case studies.