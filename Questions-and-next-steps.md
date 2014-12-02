[home](https://github.com/sjdayday/PIPECore/wiki) or
[back](https://github.com/sjdayday/PIPECore/wiki/Execution-outside-GUI)


### Questions and next steps

For the most part, the design described above has been implemented in the current code, although many test cases are pending, as well as some refactoring.  Now seems a good time to get a sanity check on the approach, and to discuss areas where I'm unsure.  In no particular order:

* I have little background in PNML, so the current XML / PNML persistence is rudimentary.  The format for the include hierarchy is just XML; I have no idea how or whether it could be integrated with the PNML standards.  Within the Petri net itself, the new  ExternalTransition and PlaceStatus classes have to be persisted.  I followed a mechanism used in the existing persistence for Transitions, and added an attribute for external transitions to a field called "toolspecific", where other PIPE-specific attributes are stored.  Along similar lines, I then added a "toolspecificplace" field to the AdaptedPlace class to persist the PlaceStatus information.  Any suggestions on how to improve this approach would be welcome. 
* The current implementation does not allow Petri nets to call themselves recursively through the include hierarchy.  Is this too restrictive?  Perhaps recursion could be allowed with an explicit limit on the depth.  
* PIPECore rarely distinguishes between id and name fields for Petri net components.  Is this for simplicity, or a deliberate decision?  The ICSI modifications to PIPE allowed the name field to be used to give more meaning to components.  
* The current Runner implementation is single-threaded.  It would probably be useful in the future to have a "PIPEServer" project that enables multiple clients to interact with single or multiple Petri nets.
* 
*component reuse
* FQN vs. minimally unique names for EPN
* gui thoughts
* xml / pnml 
* currently listening does not include consuming. 