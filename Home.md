Welcome to the ultraviolet wiki!


# Components

Each component is represented with a Java class that abstracts some functional aspects of the related concepts usually  
found in a Lightning Network environment.

## UVNode

UVNode models both the software element, e.g., lnd implementation running on some hardware, but also the operational/management aspects.  
This includes:

*   UVNode behavior: opening/closing the channels, choosing peers etc, can be probabilistically characterized when initializing the UVNode instance.
*   Identity: abstracted to coincide with pubkey,.e.g., no need of having IP/tor addresses, since all network  
    communication is done by method calls between synchronized threads that implement the exchange of BOLT protocol messages. Notice that pubkey should be derived from a root private key, not required, since trust is not an issue in UV,i.e., Nothing is “signed”.
*   Inside each UVNode other nodes as seen throught the "lens" of LNode or P2PNode interfaces, that expose the services that would have been seen in a real scenario. For example, I can see the balance of my channel's peer, but not its balance for other channels etc...

## UVChannel

*   Single object instance, one per existing channel, accessed from both initiator and peer UVNode threads using synchronized method calls.
*   The initiator UVNode creates an instance of a new UVChannel object and call a method of a peer. If criteria and requirement are matched (e.g. sufficient liquidity) the channel reference is stored at each UVNode.

## Topology

*   The topology is describes by the Topology Graph, with is different for each node and represents its own "view" of the network, according to the channel updates and announcements received from the P2P network.

# UVNetworkManager

Represents a vision of the network, abstracting all the info and services that are achieved by broadcasting requests or collecting info via APIs, explorer sites like Amboss, 1ML etc. Example: I’m UVNode X find me a peer with these features

An simple UVDashboard to interact with UVNetworkManager is provided, but different client implementations are possible (e.g. GUI)

# Timechain

This component consistis of that thread modeling a running blockchain, just to model the timing.  
Notice that no actual time is used, but only block-related such as current block number is required to the other components.  
Indeed, all the events in the Lightning Network are not related to some real-work time, but to the sequence of block.  
This include channel opening confirmation, routing HTLC deadline used in routing etc...  
By the decoupling the "real" (e.g.10 minutes) time from the one used in simulation, a large sequence of events can be simulated using a virtual "blocktime"
