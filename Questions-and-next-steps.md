[home](https://github.com/sjdayday/PIPECore/wiki) or
[back](https://github.com/sjdayday/PIPECore/wiki/Execution-outside-GUI)


### Questions and next steps

For the most part, the design described above has been implemented in the current code, although many test cases are pending, as well as some refactoring.  Now seems a good time to get a sanity check on the approach, and to discuss areas where I'm unsure.  In no particular order:

* I have little background in PNML, so the current XML / PNML persistence is rudimentary.  The format for the include hierarchy is just XML; I have no idea how or whether it could be integrated with the PNML standards.  Within the Petri net itself, the new  ExternalTransition and PlaceStatus classes have to be persisted.  I followed a mechanism used in the existing persistence for Transitions, and added an attribute for external transitions to a field called "toolspecific", where other PIPE-specific attributes are stored.  Along similar lines, I then added a "toolspecificplace" field to the AdaptedPlace class to persist the PlaceStatus information.  Any suggestions on how to improve this approach would be welcome. 
* The current implementation does not allow Petri nets to call themselves recursively through the include hierarchy.  Is this too restrictive?  Perhaps recursion could be allowed with an explicit limit on the depth.  
* PIPECore rarely distinguishes between id and name fields for Petri net components.  Is this for simplicity, or a deliberate decision?  The ICSI modifications to PIPE allowed the name field to be used to give more meaning to components.  
* The current Runner implementation is single-threaded.  It would probably be useful in the future to have a "PIPEServer" project that enables multiple clients to interact with single or multiple Petri nets.
* The current implementation of Runner only allows a client to "read" the tokens in a place, not to "read and consume" the tokens.  That seems like a nice feature to have; perhaps it's a "must-have"?  
* The include hierarchy concept seems a reasonable step on the path to enabling Petri nets to be treated as components, available for reuse in multiple contexts.  But for component reuse to actually be feasible, some sort of version control would be required, and some mechanism for central storage of versioned components.  
* I haven't spent any time working out the details of what would be needed to make these capabilities available in a clear and simple way through the GUI.  I have a few high-level thoughts on the GUI, some of which I introduced above, but a great deal needs to be done. 
* The executable Petri net uses fully-qualified names exclusively, whereas the interface mechanism relies on minimally-unique names.  It seems like it would be less verbose to convert executable Petri net to use minimally-unique names as well. 