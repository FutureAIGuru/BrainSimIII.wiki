Related: [[ConceptNeuronFrequencyDetection]]

> A simple way to detect which of two signals is firing faster is to connect them to each of two different neurons with synapses of weight 0.5 and -.5. The neuron with the faster-spiking signal will accumulate charge faster in one and cause it to spike while suppressing the other.
> 
> [picture]

Neuron(A) --(+0,5)-> Neuron(A_Faster(Threshold: 1))

Neuron(B) --(-0,5)-> Neuron(A_Faster(Threshold: 1))

Neuron(A) --(-0,5)-> Neuron(B_Faster(Threshold: 1))

Neuron(B) --(+0,5)-> Neuron(B_Faster(Threshold: 1))

> * Source: Brain Simulator II _ The Guide - Charles Simon
> * Chapter: Chapter 4: Applications of Neurons, Frequency/Rate Detection
