Related: [[ConceptNeuronFrequencyDetection]], [[SoftwareNeuronServer]]

Software that simulates a large array of [[ConceptNeuron]]s and [[ConceptSynapse]]s and calculates their states (e.g., charge, firing). (Ensures that when a neuron fires, all of its outgoing synapses are activated and the corresponding target neurons are affected.)

The neuron engine itself doesn't need to know about module-functions or a graph.

**CalculationFrequency**

Every neuron just once in a “[[SoftwareNeuronEngineCycle]].”

**Display**

The Brain Simulator user interface displays the neuron array (or some portion of it) so you can see what’s going on and view or edit the pattern of connections.

**NeuronActivation**

Only a fraction of all the neurons of a UKS are active/firing at any given time ([[ConceptGraphEnergyEfficiency]]).

