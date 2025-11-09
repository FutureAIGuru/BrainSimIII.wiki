The Brain Simulator supports any number of models and new ones can be added easily.

## Models
* Source: Brain Simulator II _ The Guide - Charles Simon, * Chapter: Chapter 2

### Always Firing Neuron Model

> For convenience, this neuron model fires at a consistent rate every n Neuron Engine cycles. The “Always” neuron model can be useful for some digital circuit prototypes where continuous firing is needed. In practice, it is the same as the Random model with a standard deviation of zero.

### Burst Neuron Model

> Some biological neurons appear to fire bursts rather than individual spikes. Within the Brain Simulator, the “Burst” model performs a similar function. There are two parameters, one of which governs the number of spikes in the burst and the other the rate of spikes (in cycles). In other respects, the Burst neuron model acts as an IF neuron.

### Color Neuron Model

> The eye receives light and emits spikes down the optic nerve corresponding to (among other things) the color detected at any point in the visual field. The eye has separate sensors to detect different colors (red, green, blue, and gray intensity) and signals from these neurons seem to remain separate through the optic nerve. The computer stores the RGB (or aRGB) triples in single memory words and decodes them as needed—a process that is not biologically plausible. For convenience, there is a “Color” neuron model. It does not spike but simply stores an integer value that could represent a color. As an added convenience, the color of the neuron display in the user interface is governed by the RGB value, so if you have an array of Color neurons, you can see the color image in the user interface. Also, the internal value is displayed or modified in hexadecimal as the “Charge” of any Color neuron.

### FloatValue Neuron Model

> Like Color, there are times that a high-precision floating-point number is useful. Biological neurons have a limited range of possible, discernible values, because high noise levels (and leakage) limit the number of discrete values a neuron might represent. Also, representing a signal in a neuron’s spiking rate is limited by the speed at which a signal must be represented. Like the Color neuron, neurons with the FloatValue model do not spike and must be accessed via a software module.

### Integrate and Fire Neuron Model

""

### Leaky Integrate and Fire Neuron Model

> The idealized neuron of the [ConceptNeuronModelIntegrateAndFire](ConceptNeuronModelIntegrateAndFire.md) will store its internal charge value indefinitely. In the real world, charge leaks away at some rate, and in neurons, leakage can be significant. This leads to an extension to the model, Leaky Integrated and Fire (LIF).

> With the LIF model, incoming spikes still contribute to the internal charge of a neuron but between incoming spikes, the charge “leaks” or decays away a little. If the incoming spikes stop, the internal charge will gradually return to 0.0.

> In the model, the leakage rate defines the fraction of charge which is subtracted in each [SoftwareNeuronEngineCycle](SoftwareNeuronEngineCycle.md). In the Brain Simulator, you can set the leakage rate for individual neurons. If you set the leakage rate to 0, then the LIF neuron acts as an IF neuron because there will be no leakage. If you set the leakage rate to 1, then no charge is maintained from one cycle to the next.

### Random Neuron Model

> As the random character of neurons is not precisely known, the Brain Simulator has made a first step by incorporating a “Random” neuron model. Neurons with this model act as IF neurons except that in the absence of any stimulation, the neuron will fire at a random interval with a given mean and standard deviation. The overall frequency of random firing is governed by the mean. If the standard deviation is set to 0, the neuron will fire at a constant rate given by the mean. If the standard deviation is negative, the neuron will be disabled. The Random neuron model is used internally to represent always-firing neurons. A random neuron with a long mean will act generally like an IF neuron except that it will occasionally emit a random spike.
