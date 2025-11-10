Related: [[ConceptLearning]], [[ConceptNeuronModel]]

"Within the "Brain Simulator", only certain synapses are designated as Hebbian. A circuit typically has fixed-weight synapses and only “content” synapses are plastic." 

"For testing purposes, one can select an area of a network and reset all the Hebbian synapses within that area without affecting the fixed-weight synapses. This can be convenient for resetting memory."

# List

### Fixed Synapse Model

'Fixed' weight ("no plasticity") of a synapse. 

The default model for synapses (in BS).

### Hebbian Synapse Model

(More generally: "spike-timing-dependent plasticity")

'Variable' weight of a synapse.

**Mechanism**

- If a neuron A targets another neuron B and 'does' fire immediately prior to the firing neuron B, we could assume that neuron A caused the firing of neuron B (or should-have if it didn’t). Therefore, the 'synapse-weight' should/will be 'increased'.
- If a neuron A targets another neuron B and 'doesn't' fire immediately prior to the firing neuron B, then neuron A did not cause the firing of neuron B. Therefore, the 'synapse-weight' should/will be 'decreased'.

**Result**

  - Increase: "remembering" an apparently useful/probable causality of neuron A to B more.
  - Decrease: "remembering" the probable no-causality of neuron A to B more.

**WeightAdaptionAmount**

"A precise formula for the amount of increase or decrease of biological synapse weights is not known and within the Brain Simulator is controlled by a lookup table which is subject to change. The selection of the model simply selects the lookup table to use. As of this writing, there are three weight control tables.
- Binary: simultaneous firing causes the synapse weight to be set to 1. Firing the target without the source sets the weight to 0.
- Hebbian1: Weights range from 0 to 1 such that all single synapses are stable (see below).
- Hebbian2: Weights range from -1 to 1. Weights are varied so pattern recognition is learned with an arbitrary number of input spikes. The synapse weight is limited by the number of incoming synapses to the target neuron.
- Additional models are anticipated."
