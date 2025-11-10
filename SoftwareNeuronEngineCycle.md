Related: [[ConceptNeuronFrequency]], [[SoftwareNeuronEngine]]

- Refractory periods (Chapter 2)

> For now, we’ll assume that the cycle time is equal to the refractory period (4 ms) and that all neuron firing is synchronized. Later, I’ll explain how to relax this limitation for greater precision."

> In the brain, all neurons can work asynchronously but in a computer, things are necessarily more sequential so synchronization is necessary. Imagine that two neurons fire at the same time and both connect to the same target neuron, one with a weight of +1 and the other with a weight of -1. In your brain, the target will never fire. In a simulator, if the +1 synapse is processed first, the target neuron will fire but if the -1 is processed first, it will not.
> 
> To eliminate this problem, the Neuron Engine algorithm imposes a discrete time step and two-phase processing. Within a time step, every neuron has the chance to fire just once, then every firing neuron processes its target synapses. By setting a long refractory period (a short cycle time), the impact of synchronization can be minimized but most of the Brain Simulator networks are built with a Refractory Period of 0. This is sufficient to represent a huge number of network capabilities but it does impose some timing limitations.
