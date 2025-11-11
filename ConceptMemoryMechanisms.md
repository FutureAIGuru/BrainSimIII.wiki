Related: [[ConceptNeuronLogicality]]

> It’s worth considering a special case where neuron values and synapse weights are restricted to represent digital circuits, to either 1 or 0 (**fixed-weight synapses**). With a synapse weight of 1, any individual neuron will cause its synapse target neurons to spike and, conversely, a neuron will fire if any incoming spike is received.

Four.

> Because of the size and varied structure within the brain, it is likely that all of these are used.
> 
> * Source: Brain Simulator II _ The Guide - Charles Simon
> * Chapter: Chapter 4: Applications of Neurons, Four Memory Mechanisms

> Memory in Spiking State
> 
> Previously, I described how a neuron connected to itself with a synapse of weight 1.0 can act as a single bit of memory. It will begin to fire if it is stimulated and will fire continuously until it is suppressed. This has the advantage of being easy to explain, requires one neuron per bit, and is very fast (for a neuron). But we need to consider that spiking neurons consume energy. This means that storing information in continuous spiking is unlikely to be a widespread approach in the brain.

* Source: Brain Simulator II _ The Guide - Charles Simon
* Chapter 4: Applications of Neurons, Memory in Spiking State

> Memory in Internal Charge State
> 
> Let’s consider storing information in the internal charge state of a neuron. For example, a neuron represents a logical 1 if the internal charge is 0.1 or greater and a logical 0 otherwise. This memory has very fast store and retrieval times and uses no energy when it is not being read or modified. If the memory is not refreshed, it will gradually lose its content. On the other hand, this may be a useful mechanism for short-term memory in the brain.

* Source: Brain Simulator II _ The Guide - Charles Simon
* Chapter 4: Applications of Neurons, Memory in Internal Charge State

> Memory in Shifters
> 
> Another candidate for short-term or intermediate-term memory is the shifter or delay line. A delay line can be thought of as a bucket-brigade where the incoming signal, “In,” is transferred down a chain of neurons. The length of the delay-line limits the amount of memory.

* Source: Brain Simulator II _ The Guide - Charles Simon
* Chapter 4: Applications of Neurons, Memory in Shifters

> Memory in Synapses
> 
> The classic AI mechanism is storing information in the weights of synapses—you could think of a synapse of weight 1 as representing a 1 and a synapse of weight 0 representing a 0. This memory mechanism offers the advantages of being able to store much more data as there can be thousands of synapses for each neuron. Further, this is the only memory mechanism with any degree of permanence. If you want data to be stored for days or years, this is the mechanism for you because the previous mechanisms either use too much energy or decay over time. The disadvantage is that this mechanism is much slower to change, requiring many spikes to set the synapse weight.

* Source: Brain Simulator II _ The Guide - Charles Simon
* Chapter 4: Applications of Neurons, Memory in Synapses

## Functionalities

**Bit**

Using neurons to store bits of information by firing continuously

Structure: A neuron connected to itself (self-circular). And two synapses connected to it, synapse A with a weight of (+1) and synapse B with a weight of (-1).

Result: It will spike indefinitely if it ever receives a spike from synapse A, and only stop spiking if it receives a spike from synapse B. 

The spiking state of this neuron can represent either a 1 (spiking) or a 0 (non-spiking).
