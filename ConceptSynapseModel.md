Related: [[ConceptNeuronModel]]

"Within the "Brain Simulator", only certain synapses are designated as Hebbian. A circuit typically has fixed-weight synapses and only “content” synapses are plastic." 

"For testing purposes, one can select an area of a network and reset all the Hebbian synapses within that area without affecting the fixed-weight synapses. This can be convenient for resetting memory."

# List

### Fixed

Does not allow for any plasticity and this is the default model for synapses.

### Hebbian

> Thus far, the models have relied on synapses that have fixed weights but there is ample evidence for synaptic plasticity. This opens the door to the memory mechanism where information is stored in the weights of synapses.
> 
> In general, if one neuron has a synapse that targets another and it fires immediately prior to the target neuron firing, we could assume that the first neuron caused the firing of the second (or should have if it didn’t). Therefore, the synapse weight should be increased; otherwise, the weight should be decreased.

"This is more generally called spike-timing-dependent plasticity". This learning process was initially described by D. O. Hebb in 1949.

* Source: Brain Simulator II _ The Guide - Charles Simon
* Chapter: Chapter 2: Modeling Neurons and Synapses, The Hebbian Synapse

"A precise formula for the amount of increase or decrease of biological synapse weights is not known and within the Brain Simulator is controlled by a lookup table which is subject to change. The selection of the model simply selects the lookup table to use. As of this writing, there are three weight control tables.
- Binary: simultaneous firing causes the synapse weight to be set to 1. Firing the target without the source sets the weight to 0.
- Hebbian1: Weights range from 0 to 1 such that all single synapses are stable (see below).
- Hebbian2: Weights range from -1 to 1. Weights are varied so pattern recognition is learned with an arbitrary number of input spikes. The synapse weight is limited by the number of incoming synapses to the target neuron.
- Additional models are anticipated."
