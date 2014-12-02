[home](https://github.com/sjdayday/PIPECore/wiki)
or [back](https://github.com/sjdayday/PIPECore/wiki/Hierarchical-Nets)

### External Interfaces

So far, we've talked about how to make multiple Petri nets talk to one another in the same include hierarchy, through merge places.  Next, we talk about how a Petri net can interface to an external system.  Two mechanisms are proposed.  First, another system can listen for changes in the marking of a given place, or can request an update to the marking of a place.  Second, a type of transition can be configured, which when fired, passes control to an external system for processing, prior to marking the outbound places of the transition.  In some cases, these two mechanisms are equivalent.  

#### External places

To make a place externally accessible, it is added to the interface for its include hierarchy, and flagged for external access.  Just as for the merge case discussed above, adding a place to the interface changes the status of the place, but otherwise does not affect its behavior -- all interface-related behavior is implemented through the PlaceStatus associated with each Place.  Providing access to a given place is accomplished through collaboration with the Runner interface (see [[Execution outside GUI]]), which builds and runs executable Petri nets.  The runner enables an external system to listen for changes to the marking of a given place, or to request that a given place be marked.  Only places whose PlaceStatus is set for external access are available.  Because what is being accessed through the runner is the executable Petri net, external requests are made using the fully-qualified name for the place.

A typical interaction might look as follows.  To begin with, the external system requests to be informed at any point in the future of changes to the token counts for an externally accessible place of interest, in this case, a.b.P1.  The runner registers this listener request, internally, and then registers itself as a listener for token changes in a.b.P1. 
[[images/external1.png]]
_The blue square around a.b.P1 indicates it is an external place. The blue triangle in the lower right indicates it is an [output-only place](#only) and the blue triangle to the upper right of a.b.P0 indicates it is an [input-only place](#only).  These are just thoughts on how these components might be rendered in the GUI; nothing has been implemented yet._

Next, the external system requests that external place a.b.P0 be marked.
[[images/external2.png]]

The runner marks a.b.P0, triggering processing of the executable Petri net.
[[images/external3.png]]

The executable Petri net runs some number of steps and marks the external place a.b.P1.
[[images/external4.png]]

The runner is notified of the updated marking of a.b.P1, and in turn notifies the external system.
[[images/external5.png]]
 



#### <a name="only"></a>Input-only and Output-only places

The design of a Petri net is more clear when entry and exit places are distinct.  When a place is added to the interface of its include hierarchy, it can be designated as either "input-only" or "output-only".  This designation applies to both merge places and external places.  

For access by an external system, an input-only place is an entry point, which the external system will mark to initiate Petri net processing.  An output-only place is an exit point, to which the external system will listen for updates.  

For the merge case, input-only and output-only are implemented through an "arc constraint" maintained by the place status, which controls what kind of arcs a place will accept, when it is accessed outside of its home Petri net.    A place with an input-only arc constraint will only accept an inbound arc, and a place with an output-only arc constraint will only accept an outbound arc.  

* Merge input:  away place accepts only inbound arcs
* Merge output:   away place accepts only outbound arcs
* External input:  home place receives the marking
* External output:  home place generates the marking
* External input, merge:  home place receives the marking, away place accepts only inbound arcs
* External output, merge:  home place generates the marking, away place accepts only outbound arcs 


If neither input-only nor output-only are flagged, the place will accept any arc.  There may be times when this is necessary, but it should probably be discouraged.  

arc constraints
#### External transitions
* so far, interface among PNs w/in same IH.  
* interfaces to / from external systems:  two approches 
* External places 
* start by adding a place to home net
  image
* 

[Continue to Execution outside the GUI](https://github.com/sjdayday/PIPECore/wiki/Execution-outside-GUI)