# ConceptNeuronModelRandom

Random Neuron Model

> As the random character of neurons is not precisely known, the Brain Simulator has made a first step by incorporating a “Random” neuron model. Neurons with this model act as IF neurons except that in the absence of any stimulation, the neuron will fire at a random interval with a given mean and standard deviation. The overall frequency of random firing is governed by the mean. If the standard deviation is set to 0, the neuron will fire at a constant rate given by the mean. If the standard deviation is negative, the neuron will be disabled. The Random neuron model is used internally to represent always-firing neurons. A random neuron with a long mean will act generally like an IF neuron except that it will occasionally emit a random spike.

* Source: Brain Simulator II _ The Guide - Charles Simon
* Chapter: Chapter 2: Modeling Neurons and Synapses, Randomness and Noise
