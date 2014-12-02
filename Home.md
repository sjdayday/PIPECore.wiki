## Hierarchical Petri Nets & External Interfaces

### Problems and limitations  

As Petri nets become large and complex, they become difficult to maintain and test.  It should be possible to break a problem into smaller problems, and model each smaller problem with a smaller Petri net.  It should be possible to implement and test changes in a small Petri net in at least partial isolation.  It should also be possible to test a small Petri net as part of testing a composite Petri net in which it participates.       

The current system works in isolation.  The state of a Petri net cannot be viewed or modified externally. A Petri net cannot be used to drive the behavior of some other system.  

The current system depends on the user interface for execution of a Petri net.  The separation of logic between the core and GUI projects introduces the potential for Petri net execution independent of the GUI. 

------------

The design described below, is largely based on work by researchers and graduate students at the International Computer Sciences Institute ([ICSI](http://www.icsi.berkeley.edu/icsi/)), work which was itself based on PIPE v2.  Credit for those ideas belongs to Srini Narayanan, Jerry Feldman, Leon Barrett, and Malte Schilling.  The initial implementation of the design is available in this pull request:  https://github.com/sarahtattersall/PIPECore/pull/7/   This initial implementation would not have been possible without the thorough refactoring of PIPE done last year by Sarah Tattersall.      

[[Hierarchical Nets]]

[[External Interfaces]]
### External Interfaces

So far, we've talked about how to make multiple Petri nets talk to one another in the same include hierarchy, through merge places.  Next, we talk about how a Petri net can interface to an external system.  Two mechanisms are proposed.  First, another system can listen for changes in the marking of a given place, or can request an update to the marking of a place.  Second, a type of transition can be configured, which when fired, passes control to an external system for processing, prior to marking the outbound places of the transition.  In some cases, these two mechanisms are equivalent.  

#### External places

To make a place externally accessible, it is added to the interface for its include hierarchy, and flagged for external access.  Just as for the merge case discussed above, adding a place to the interface changes the status of the place, but otherwise does not affect its behavior -- all interface-related behavior is implemented through the PlaceStatus associated with each Place.  Providing access to a given place is accomplished through collaboration with the Runner interface (see [Execution outside the GUI](#runner)), which builds and runs executable Petri nets.  The runner enables an external system to listen for changes to the marking of a given place, or to request that a given place be marked.  Only places whose PlaceStatus is set for external access are available.  Because what is being accessed through the runner is the executable Petri net, external requests are made using the fully-qualified name for the place.

#### Input-only and Output-only places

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

### <a name="runner"></a>Execution outside the GUI

The Runner interface enables execution of Petri nets and include hierarchies independently from the GUI.  The current implementation is PetriNetRunner, which supports the execution of a petri net or include hierarchy through the command line or through a Java program.  Clients may request that execution be stopped after a given number of steps.  An initial seed for pseudo-random operations can be provided; this is useful for generating repeatable test results, so that the "random" selection of the next enabled transition is in fact deterministic.   

The current implementation is single-threaded -- a separate instance of PetriNetRunner is required for each Petri net or include hierarchy to be executed. 

#### Program capabilities

The following services are only available through the Runner API, not through command line invocation. 

Program clients may listen for global events, including execution start and completion, and each "firing" -- the round (step) that has just completed, the transition that fired, and the prior and resulting marking of the executable Petri net. 

Program clients may also listen for token changes to places that have External interface status.  Clients may also request that External places be marked.  Finally, clients may provide a context for external transitions. 

### Questions and next steps

* recursion:  add limits to recursion? 
* ids vs. names
*component reuse
* multi-threading
* FQN vs. minimally unique names for EPN
* gui thoughts
* xml / pnml 
* currently listening does not include consuming. 
