Related: [[ConceptNeuronFrequency]]

> Rate-based signals at the inputs and outputs of the brain have led many to presume that all the internal processing of the brain is likewise rate-based. But when you consider the types of things your brain needs to do, though, you can convince yourself that interior signals of the brain represent meaning in individual neural spikes or clusters of redundant spikes.
> 
> * Source: Brain Simulator II _ The Guide - Charles Simon
> * Chapter: Chapter 4: Applications of Neurons, Frequency/Rate Detection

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


# 
> It’s worth considering a special case where neuron values and synapse weights are restricted to represent digital circuits, to either 1 or 0. With a synapse weight of 1, any individual neuron will cause its synapse target neurons to spike and, conversely, a neuron will fire if any incoming spike is received. If you consider a neuron with multiple incoming synapses, it acts as an OR gate…it will spike if any incoming signal spikes. Likewise, a neuron that is connected to itself will spike indefinitely if it ever receives an incoming spike. Here’s where the -1 synapse comes in. Connect an incoming synapse with a weight of -1 and it will cause the neuron to stop spiking.
> 
> With this simple network, we’ve created a single bit of memory. The spiking state of neuron O can represent either a 1 (spiking) or a 0 (non-spiking). There are other mechanisms that offer some advantages over this one which will be discussed later.
> 
> Appropriate selection of synapses can create networks that implement any basic logic component.
> 
> The point is to show that even this simple model with synapses restricted to one of two values is sufficient to represent any digital circuit. All the complexity of the biological neuron may add some efficiency but as more complex models are described, recall there is no theoretical need for them—you could do everything with the IF model and fixed-weight synapses.

* Source: Brain Simulator II _ The Guide - Charles Simon
* Chapter 4: Applications of Neurons, Digital Logic in Neurons
