# Embodied Asynchronous Multi-Tier AGI Architecture
This is a new AI architecture that I developed to prove that the current AI architecture is doomed to fail at imitating Human Inteligence as we desire. This Repository states the exact model, technical requirements and the theories behind the conclusions of this thesis.

## Introduction
The goal of this thesis is to create an AI model that is theoretically capable of imitating Human Inteligence in every aspect. This theory relies heavily on Philosiphical, Biological and Engineering grounds. The core result of this theory is the Embodied-Asynchronous-Multi-Tier-AGI-Architecture. The technical and theoretical limitations that this model will face are also mentioned in this documentation along with the references to the arguments that prove the credibility of this architecture.

## Mortal Body
This is a core requirement for the emergence of consciosness in an artificial being. This idea is backed by many theories.
This mortal body must provide the EAMT-AGI Model with all the constraints that a human body has, for example,
- A vast number of receptors for signals like vision, audio, touch, smell, etc.
- A vast number of controllable parts to allow the AGI to interact with the world.
- A vast number of inputs to supply to the AGI; the inputs form receptors, battery meter, oil levels, pain of different types, internal senses. These parts will decide what 
- Limited battery
- Thermal throttling on its hardware and parts
- Parts just strong enough to allow Central Program to do anything it wants, but not enough to let it be careless.
These constraints will put pressure on the EAMT-AGI and force it to evolve with consequences of it's own actions. 
According to the theory


## EAMT-AGI Architecture
This entire architecture is formed entirely on one goal, trying to mimic the Chaotic Human Intelligence Architecture in a simplified way.
This system consists of 3 Tiers (Minimum).
### Tier 1
This system is the main EAMT-AGI model. It is the system responsible for the tasks performed by the human forebrain:
- Thinking
- Imagining
- Moving body parts
- Processing values
- Learning
- Analyzing
- Feeling
- Experiencing

What this part won't be doing:
- Access it's own program itself.

To make all these claims possible, We need to change some core features of our current LLM transformers. Before that, Current LLM transformers work like this:
- have two types of units, nodes and pathways
- Nodes do various predifined calculations that include coefficients that can be changed.
- Pathways carry signals to the nodes.
- There are many layers consisting of many nodes each.
- Each node of one layer are connected to all nodes of previous and next layer through pathways.
- We modify these coefficients or weights of all these nodes through a method called back propogation during training.
- The Neural Network learns the correct way to do the calculations so as to get to the desired results.
- AI ready

The problems:
- One node connects to all nodes, this means there is no way for the transformer to develop modules or specific blocks that process data independently to get a method of computation seperate from the rest of the transformer
	- Fix: Introduce one-to-few type of connectivity. And give the backpropogation ability to change these connections. This fix can be introduced in current architectures, but will add more complications:
		- More nodes will be needed for the lack of computation introduced by this connection standard. Number of pathways directly corelates to the number of calculations.
		- Initial model can no longer be a blank slate. It has to be a software engineered to have some initial modules that can be altered later.
		
	Advantages:
		- Give AI ability to cross reference its outputs.
		- Training is essentially same but takes more computation because usual calculus will have to take path changes into account as well.
		- Less overall computations at the cost of higher memory requirements, this means one GPU can run a higher level model with less heat, It will just need more VRAM.
- All calculations are linear, that means that signal runs from one layer to next then to next. But, All connections need not be linear. Previous stimulus should be able to affect next input and One input should also be able to affect later processes without being suppressed or amplified by another layers in between.
	- Fix: Introduce layer-skipping or layer-jumping and backwiring. In our current architecture, these will be new pathways introduced to the system that will wait for the whole wave of inputs to came and then calculated on along with the normally flowing data, like kind of a shortcut. Backwired signals will act when next prompt input comes, and layer-skipped signals act when the original signal reaches this layer.	This will work with our current hardware but will introduce complications:
		- New values to keep track of.
		- Backpropogation will become harder or impossible after every step, because the previous input influences next input.
		- Backpropogation will have to adjust to solving and modifying these unorganized layering. Might have to change the method of editing the Neural Network entirely, as this system will reach out of the bounds of determinism very quickly.
		- Memory requirements increased further.
	Advantages:
		- Gives AI ability to cross reference with it's previous decisions and states.
		- Allows AI to have more interactions among layers.
- Global Synchronization, the need for all nodes of a layer to be solved simultaneously, stops the AI from progressing until other inputs arrive. The time here is not the issue, it is the fact that synchronizing such large batches would mean that almost all of the cores get used during the processing, whenever it happens. This means any new input that tries to enter the model will either have to wait for this information to pass through or somehow squeeze in what little cores are left. This limits the max numbor of inputs it can process at once. In an Embodied architecture, this limitation means that the system wouldn't be able to process the multitude of input streams.
	- Fix: This limitation is largely due to the current popular hardware, GPU, that works in batch processing and is ineffecient in small sized batches and singular calculations. But even changing the hardware wont resolve these two problems; core saturation and input stream incompetance. Thus, we introduce adjustable artificial delays to each pathway. Complications:
		- This requires a completely new type of hardware that has a lot of cores but can also process inputs on demand rather than batch processing. Like somewhere between a CPU and GPU.
		- Backpropogating will be rendered completely unusable because this model will now be using multiple inputs (both from many parts and in time) at the same time and the backpropogation will not be able to identify the impact of any node on any output.
	Advantages:
		- This will allow for staggering of each layer, basically being able to use a small number of cores to process a lot of nodes, completely solving both the issues.
		- In our biological system, neurons have the ability to alter their delays, that is probably to improve interactions between information from two different points in time. Probably responsible for memory.
		- With the integration of asynchronous hardware and software, backwiring and layer-skipping get a real purpose by allowing for ability to form inner loops (resting states, could be core for personality determination) and interaction of next inputs with previous inputs. which might allow for complex behavioural patterns.
		- These artificial delays and their amounts can be key to forming truly inteligent beings that can naturally adapt and change their behaviours without having to edit any adjustable patterns over time, because those internal loops will be continuously editable with addition of inputs.

Final Modifications:
- Change of all-to-all connection scheme to one-to-few connection scheme, also known as sparse connectione scheme.
- Addition of a Large number of Nodes to compensate for the lack of overall number of calculations due to sparse connection scheme, and to accomodate higher number of inputs.
- Allowing for Backwiring and Layer-skipping.
- Adding asynchrony in system by introducing adjustable artificial delays to each pathway.
- Hardware change to a potential Asynchronous Array Processor from a classic GPU.

These modifications are largely inspired by biology of Human Inteligence system and limitaions of current models.
Similarities to Biology of Human inteligence:
- 
	