# ConceptNeuronModelLeakyIntegrateAndFire

Leaky Integrate and Fire Neuron Model

> The idealized neuron of the [ConceptNeuronModelIntegrateAndFire](ConceptNeuronModelIntegrateAndFire.md) will store its internal charge value indefinitely. In the real world, charge leaks away at some rate, and in neurons, leakage can be significant. This leads to an extension to the model, Leaky Integrated and Fire (LIF).

> With the LIF model, incoming spikes still contribute to the internal charge of a neuron but between incoming spikes, the charge “leaks” or decays away a little. If the incoming spikes stop, the internal charge will gradually return to 0.0.

> In the model, the leakage rate defines the fraction of charge which is subtracted in each [ConceptCycle](ConceptCycle.md). In the Brain Simulator, you can set the leakage rate for individual neurons. If you set the leakage rate to 0, then the LIF neuron acts as an IF neuron because there will be no leakage. If you set the leakage rate to 1, then no charge is maintained from one cycle to the next.

* Source: Brain Simulator II _ The Guide - Charles Simon
* Chapter: Chapter 2: Modeling Neurons and Synapses, Adding Leakage, p.36
