Related: [[ConceptSynapse]], [[ConceptSynapseModel#Hebbian Synapse Model]],  [[ConceptSynapseWeightAdaption]]

"While the ratios of weight increases to decreases are dictated by the desire for stable synapse weights, the absolute amounts of change are dictated by the desire for weights to change as quickly as possible to facilitate rapid learning."

"As currently implemented, a 0.0-weight synapse can be brought to a weight of 1.0 with 11 spikes but returning it to zero requires 33. Using a 4 ms neuron cycle time, this means that it takes up to 44 ms to set a 0.0-weight synapse to an arbitrary value. While this timing is plausible, note that it restricts the synapse weight to only 11 discrete values. Increasing the number of possible synapse weight values would require smaller weight changes for each spike. This can be done by changing entries in the lookup table but would result in correspondingly slower learning rates."

"Synapse weights do offer higher precision the smaller they are, but, once again, this leads to a corresponding reduction in speed or increase in complexity as it takes progressively more incoming spikes to stimulate a neuron to fire."

"Note also that even when attempting to set a synapse weight to some precise value, there is no practical way, within the network, to learn what the precise value is. A synapse weight of 0.5 will cause a target neuron to spike on every other cycle—but so will a weight of 0.75 or 0.9. So you may observe that a neuron is firing every other cycle but this only gives a general indication of the aggregate incoming synapse weight, never precise values."
