Related: [[ConceptLearning]], [[ConceptNeuronModel]], [[ConceptSynapse]], [[ConceptSynapseWeight]]

# List

### Fixed Synapse Model

'Fixed' weight ("no plasticity") of a synapse. 

The default model for synapses (in BS).

Form the basic architecture of a circuit. Their task can be described as to "control" the signal flow in a predefined, stable manner and to define the structure of the network. They could be regarded as the fixed, unchangeable cabling of a system. If the “control” synapses were to change as well like the Hebbian synapses, the entire architecture of the network could become too complex.

### Hebbian Synapse Model

(More generally: "spike-timing-dependent plasticity")

'Variable' weight ("plasticity") of a synapse.

They are responsible for storing the actual information—the “content”— and forming/loosening associations (in a circuit).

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

"While the ratios of weight increases to decreases are dictated by the desire for stable synapse weights, the absolute amounts of change are dictated by the desire for weights to change as quickly as possible to facilitate rapid learning."
