Related: [[ConceptNeuronFrequencyDetection]], [[SoftwareNeuronServer]]

Software that manages/simulates a large array of [[ConceptNeuron]]s and [[ConceptSynapse]]s and calculates their states (e.g., charge, firing). (Ensures that when a neuron fires, all of its outgoing synapses are activated and the corresponding target neurons are affected.)

The neuron engine itself doesn't need to know about module-functions or a graph.

**CalculationFrequency**

Every neuron just once in a “[[SoftwareNeuronEngineCycle]].”

"For now, we’ll assume that the cycle time is equal to the refractory period (4 ms) and that all neuron firing is synchronized. Later, I’ll explain how to relax this limitation for greater precision."

**Display**

The Brain Simulator user interface displays the neuron array (or some portion of it) so you can see what’s going on and view or edit the pattern of connections.

**NeuronActivation**

"Each neuron is evaluated to determine if the internal value exceeds a threshold. If it does, then the synapses list is processed and the weight of each synapse is added to the internal value of the corresponding target neuron."

"For convenience, the resting state of the neuron is defined as 0.0 (floating-point number) and the threshold is defined as 1.0—these are different from the actual voltages observed in biological neurons and are arbitrary values since all other values within the system are scaled accordingly."

After a spike of a neuron the internal value is set to 0.0 Even if incoming values from synapses went over 1.0, no rest is left. 

**NeuronActivationAmount**
Only a fraction of all the neurons of a UKS are active/firing at any given time ([[ConceptGraphEnergyEfficiency]]).

