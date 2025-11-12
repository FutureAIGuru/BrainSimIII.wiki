Holds the complete content and state of one [[ConceptNetwork]]. 

**Format**

XML-File (at present) (a standard document-file-format). 

Can be examined with any basic text editor. 

**Includes**

- State of all modules: label, Location, function, internal state as defined by the module itself, any module dialog display.
- State of all neurons: Model, label, internal charge, and other model-dependent parameters.
	- // To save space, the file excludes unused neurons and any values which are at default levels.
- State of all synapses: weight, target neuron, Model.
- State of the user interface: Notes, scale, position, engine state.
