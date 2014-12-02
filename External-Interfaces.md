[home](https://github.com/sjdayday/PIPECore/wiki)
or [back](https://github.com/sjdayday/PIPECore/wiki/Hierarchical-Nets)

### External Interfaces

So far, we've talked about how to make multiple Petri nets talk to one another in the same include hierarchy, through merge places.  Next, we talk about how a Petri net can interface to an external system.  Two mechanisms are proposed.  First, another system can listen for changes in the marking of a given place, or can request an update to the marking of a place.  Second, a type of transition can be configured, which when fired, passes control to an external system for processing, prior to marking the outbound places of the transition.  For some purposes, these two mechanisms are equivalent.  

#### External places

To make a place externally accessible, it is added to the interface for its include hierarchy, and flagged for external access.  Just as for the merge case discussed above, adding a place to the interface changes the status of the place, but otherwise does not affect its behavior -- all interface-related behavior is implemented through the PlaceStatus associated with each Place.  Providing access to a given place is accomplished through collaboration with the Runner interface (see [[Execution outside GUI]]), which builds and runs executable Petri nets.  The runner enables an external system to listen for changes to the marking of a given place, or to request that a given place be marked.  Only places whose PlaceStatus is set for external access are available.  Because what is being accessed through the runner is the executable Petri net, external requests are made using the fully-qualified name for the place.

A typical interaction might look as follows.  To begin with, the external system requests to be informed at any point in the future of changes to the token counts for an externally accessible place of interest, in this case, a.b.P1.  The runner registers this listener request, internally, and then registers itself as a listener for token changes in a.b.P1. 
[[images/external1.png]]
_The blue square around a.b.P1 indicates it is an external place. The blue triangle in the lower right indicates it is an [output-only place](#only) and the blue triangle to the upper left of a.b.P0 indicates it is an [input-only place](#only).  These are just thoughts on how these components might be rendered in the GUI; nothing has been implemented yet._

Next, the external system requests that external place a.b.P0 be marked.
[[images/external2.png]]

The runner marks a.b.P0, triggering processing of the executable Petri net.
[[images/external3.png]]

The executable Petri net runs some number of steps and marks the external place a.b.P1, causing the runner to be notified of the updated marking.
[[images/external4.png]]

The runner notifies the external system.
[[images/external5.png]]

#### <a name="only"></a>Input-only and Output-only places

The design of a Petri net is more clear when entry and exit places are distinct.  When a place is added to the interface of its include hierarchy, it can be designated as either "input-only" or "output-only".  This designation applies to either external places or merge places or both.  The restriction does not apply to the home network, but to the external system or the away network, as applicable.  This captures the notion that a place participates in the logic of its home network, which often means supporting both input and output arcs, but should generally play only one role when accessed by an external system or away network.      

The example above illustrates the meaning of the input-only and output-only designation for external places:
* input-only:  the external place will only accept requests to update its marking (and will reject requests to listen for marking updates).
* output-only:  the external place will only accept requests to listen for marking updates (and will reject requests to update its marking).

For merge places, input-only and output-only are implemented through an "arc constraint" maintained by the place status, which controls what kind of arcs a place will accept, when it is accessed outside of its home Petri net:
* input-only: the away place will only accept an inbound arc.  (Inbound and outbound are defined from the perspective of the transition; e.g., an inbound arc runs from the place to the transition.)
* output-only: the away place will only accept an outbound arc.  

In this example, the top shows an input-only away place, with an inbound arc, and its corresponding input-only home place.  Below it is an output-only example.
[[images/only1.png]]

After merging, the executable Petri net shows the inbound arc connecting directly to the input-only home place, and similarly for the output-only home place. 
[[images/only2.png]]


Finally, for places that are both external and merge places, the restrictions are combined:
* input-only:  the external place will only accept marking requests, and its away place will only accept inbound arcs.
* output-only:  the external place will only accept listening requests, and its away place will only accept outbound arcs. 

The example shows that the home place accepts marking requests, and the away place has an inbound arc.  Below, the home place accepts listening requests, and the away place has an outbound arc.  
[[images/only3.png]]

After merging into the executable Petri net, the away places drop out, which is why they were not depicted as external -- the external system has no knowledge of their existence.
[[images/only4.png]]

If neither input-only nor output-only are designated, the away place will accept any arc, or external systems may both listen and mark the external place.  There may be times when this is necessary, but to limit confusion and race conditions, it should be discouraged.  

#### External transitions

The second way that external systems may integrate with Petri net processing is through the use of an "external transition."  An external transition is added to the Petri net, and specifies a client class that implements the ExternalTransition interface.  
[[images/transition1.png]]

Optionally, the client may provide a context object to the runner, to be passed to the transition's client class.
[[images/transition2.png]]

The input place(s) to the transition are marked, enabling it.
[[images/transition3.png]]

The transition's "fire" method is invoked, passing control to the client class for whatever processing is appropriate.  In addition to the context, the transition also has access to the executable Petri net.    
[[images/transition4.png]]

Upon completion of the fire method, control returns to the executable Petri net, and the output place(s) of the transition are marked.  
[[images/transition5.png]]

#### Comparison of external places and external transitions

Both mechanisms can be used to accomplish the same functional processing.  An external system may listen for updates to an external place, then perform appropriate processing, and signal completion by marking another external place. 
[[images/compare1.png]]

Alternatively, an external system may be configured to execute as an external transition, being passed a current context at the time of execution.
[[images/compare2.png]]

Given appropriate Petri net structures, both mechanisms can control what happens between the marking of the inputs to the external system and its outputs.  From a Petri net analysis perspective, however, the external transition approach makes explicit the connection between the two places, where the approach of using external places leaves this connection implicit.  Choice of approach will depend on the application design and modeling objectives.    

[Continue to Execution outside the GUI](https://github.com/sjdayday/PIPECore/wiki/Execution-outside-GUI)