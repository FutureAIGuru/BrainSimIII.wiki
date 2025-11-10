Related: [[ConceptSynapseModel#Hebbian Synapse Model]], [[ConceptSynapseWeight]]

**WeightAdaptionAmount**

"A precise formula for the amount of increase or decrease of biological synapse weights is not known and within the Brain Simulator is controlled by a lookup table which is subject to change. The selection of the model simply selects the lookup table to use. As of this writing, there are three weight control tables.

# List of ConceptSynapseWeightAdaptions

(Additional models are anticipated)

### Binary

simultaneous firing causes the synapse weight to be set to 1. Firing the target without the source sets the weight to 0.

### Hebbian1

Weights range from 0 to 1 such that all single synapses are stable (see below).

### Hebbian2

Weights range from -1 to 1. Weights are varied so pattern recognition is learned with an arbitrary number of input spikes. The synapse weight is limited by the number of incoming synapses to the target neuron.
