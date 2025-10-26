# ConceptNeuronLogicality
 
It’s worth considering a special case where neuron values and synapse weights are restricted to represent digital circuits, to either 1 or 0 (**fixed-weight synapses**).

With a synapse weight of 1, any individual neuron will cause its synapse target neurons to spike and, conversely, a neuron will fire if any incoming spike is received.

Likewise, a neuron that is connected to itself will spike indefinitely if it ever receives an incoming spike. Here’s where the -1 synapse comes in. Connect an incoming synapse with a weight of -1 and it will cause the neuron to stop spiking.

As an alternative, with the slightly more complex [ConceptNeuronModelLeakyIntegrateAndFire](ConceptNeuronModelLeakyIntegrateAndFire.md), identical logic functions can be implemented with a different scheme. Instead of continuous firing representing a logic 1, let any single spike represent a 1.

## Logicalities

**OR**
Structure: A neuron with multiple incoming synapses.
Gate: It will spike if any incoming signal value is enough to create a spike.

**AND**
Structure: A neuron with multiple incoming synapses.
Gate: It will spike only if specific incoming signals together are enough to create a spike.

**XOR**

**NAND**
