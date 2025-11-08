Network File Content.

XML file (At present) (a standard document file format). Can be examined with any basic text editor. 

> There is no need to know the internal structure of a network XML file, but knowing what information is included sheds some light on the information necessary for Brain Simulator operation. If you are familiar with the format of XML files, you’ll find fairly straightforward content.
> 
> The network file includes the complete content and state of the network. The intent is that if you are running a network, you can stop the engine and save it to a file. At some future date, you can reload the file and continue the execution of the network exactly where it was left off.
> 
> So what’s in a network?
> 
> * State of all Neurons: Model, label, internal charge, and other model-dependent parameters.
> * State of all Synapses: weight, target neuron, Model.
> * State of the User Interface: Notes, scale, position, engine state.
> * State of all modules: label, Location, function, internal state as defined by the module itself, any module dialog display.

* Source: Brain Simulator II _ The Guide - Charles Simon
* Chapter: Chapter 5: Networks, What’s in a Network File
