## ACE Overview

ACE brings together my two greatest intellectual passions: machine intelligence and computer hacking. ACE stands for Auto-Cognitive ELF. It is my own C/C++ application of the theoretical model of intelligence as implemented in the biological neocortex called Hierarchical Temporal Memory (HTM). HTM is based on a theory of intelligence and the neocortex, first described in the book _On Intelligence_ by Jeff Hawkins.

I created ACE for primarily two purposes: 1) to test my own understanding of HTM theory, and 2) to apply it in a way that I believe demonstrates the true power and flexibility of the HTM and cortical algorithms within a computer system. ACE is composed of three main components: a shared library implementation of HTM generically called _libhtm_ (I don't want my HTM implementation to be bound to any specific application), a Qt4-based user interface called _libqthtm_, and a sensorimotor codec (called an encoder in HTM theory nomenclature, but I prefer codec).

### What is ACE?

The basic idea behind the Auto-Cognitive ELF is to take a Linux ELF executable program and learn a cortical model of its sensorimotor interface to its input/output environment, leading to emergent intelligent behavior.

#### Behavior & Motor commands

A program executable interacts with other programs through its function API of reusable machine code. This provides it with expressions of behavior necessary to perform arbitrary tasks. The function API defines the program's motor behavior, where each function call represents a different motor command. ACE discovers and learns this API linked to or defined by a program conforming to the System V R4 ELF ABI. ACE's HTM model will then be able to learn sequences of calls to these functions and perceive the effects they cause in its environment through sensory input patterns representing input into the program.

#### Sensorimotor Input Signals

So far in HTM theory, there are two input signals: 1) sensory input representing object features, and 2) an allocentric location signal representing the location of the feature pattern relative to the object being sensed.

Just as the function API of a program reduces to raw machine code executed by a CPU, every source of input into a program reduces down to a file. A file descriptor may represent many forms of external inputs, such as a text file, a network socket, stdin, etc. Input data from a file provides ACE with sensory patterns that correspond to a higher level object within the environment. What these objects are and how the sensory patterns are obtained is rather arbitrary. They can be virtually anything.

The allocentric signal is simply a binary representation of the location of a sensory feature relative to the object. It must be a consistent metric applicable to all sensory features, though they don't have to be unique. It's actually expected that different sensory feature patterns have the same allocentric signal. Imagine a button that changes texture when pushed. The sensory pattern perceived by the finger differs, but the location of the feature relative to the button remains the same.

#### Conclusion

The ELF executable itself essentially represents a reptilian organism, meaning that it already demonstrates the intelligence and behavior level analogous to a reptile but lacks the cortical power of mammalian brains. The executable should have predefined, "pre-wired" behavior to achieve some arbitrary goals, but this primitive agent is limited in success, efficiency, and complexity in achieving or modifying its goals. After ACE has been given adequate time to observe and experiment with the program, it will then take near-full control of the program and continue learning as it explores the virtual domain it is exposed to. The ACE intelligence algorithms become embodied within the primal program in a sort of ascension event.

In the future, after the ELF ACE has matured, and if there is sufficient motivation, ACE could be designed to learn the API of programs in other object formats (PE/COFF, Mach-O). If this occurs, then ACE will be redefined as the Auto-Cognitive Executable. It's also possible to extend ACE to things other than object formats. Concepts such as DWARF, REST, and SOAP could enrich ACE's interaction with cyberspace.

Here is a draw.io diagram depicting ACE: https://drive.google.com/file/d/0Byi1NfkwUrZpQUI3Ymd0UGU1UTQ/view

### libhtm

libhtm is a shared library for GNU/Linux (or any platform that supports ELF object files) that exposes an API for building HTM applications. With this library, HTMs can theoretically be constructed and configured for any application. It takes a variety of parameters from an XML configuration file using the rapidxml XML parser. libhtm is not dependent on the specifics of HTM applications, and the shared library does not provide sensory codecs or behavioral actuators to any application linking with it, just as the cerebral cortex does not provide an organism with sensory organs or motor systems. libhtm is an independent and distinct library that can be linked with any executable, but it provides the mediation of knowledge and learning to ACE.

For implementation details about libhtm, go to [HTM implementation: libhtm](https://github.com/HackerSuid/ACE/wiki/HTM-implementation:--libhtm)

### libqthtm

For implementation details about libqthtm, go to [HTM Visualization: libqthtm](https://github.com/HackerSuid/ACE/wiki/HTM-Visualization:-libqthtm)

### Sensorimotor codec

#### Overview

The role of the sensorimotor codec is to encode raw patterns of world signals into a binary representation. In other words, codecs transduce one mode or medium of information to another. For example, the rgba color and light values of an image file must be changed into a generic binary representation to interface with HTM (with the spatial pooler to be specific). The codec handles encoding both sensory and motor patterns as the signals propagate from sensory space and central pattern generators (cpgs).

As stated above in the ACE overview, the patterns for ACE motor commands are the encoded representations of function calls that change the agent's world or the perception of it. An important attribute of function calls is that they are intrinsically hierarchical in structure. Function call stacks are arbitrarily long, limited by the memory capacity of the machine, and higher level functions often abstract out mechanical details of lower level functions. This practice makes them reusable, a benefit of hierarchies in general. Functions are also never simple, atomic mechanisms; function symbols always point to a memory address storing at least several processor instructions, even if they're as trivial as setting up the stack frame, moving a word, and returning. This means that motor command patterns represent machine code that actually executes some behavior in the system. Generated motor behavior in an ACE agent is in the form of learning to control the functions defined in an ELF executable's API.

The cortical learning algorithms that ACE is based upon work by forming associations between sensory and motor patterns. As sensory patterns stream into ACE's HTM, motor patterns that influenced those sensory patterns become associated causes of them. Hence, the sensory patterns for ACE come from sensory sources that give it the means to perceive the effects of its motor commands. Therefore, this is highly dependent upon the domain in which the agent operates, but the sensory patterns may originate from any accessible digital source.

For implementation details about the sensorimotor codec go to [Sensorimotor codec](https://github.com/HackerSuid/ACE/wiki/Sensorimotor-codec)

### ACE Incarnations


# Latest

Humans learn a model of how physical movements and ideas affect their perception of patterns and states in the world.

ACE will learn a model of how machine code instructions affect its perception of patterns and states in a computer.

Column C1  
**Sensory pattern**: single CPU instruction  
**Location**: Relative offset from current instruction pointer to the base address of the procedure  
**Object**: Procedure of code

Column C2  
**Sensory pattern**: something external to the agent  
**Location**: location of feature relative to object  
**Object**: not sure yet  

1. Can these 2 columns vote together on a representation? I think yes, the code procedure is useful context for what external objects are being inferred.

During the learning phase, we theoretically don't even need to PTRACE_SINGLESTEP through the whole ELF. We can simply use libelf to locate all of the procedures, and then PTRACE_PEEKTEXT through every individual instruction. This wouldn't be simple though, because then we would have to compute the address of the next instruction every step.

## Reinforcement Learning with HTM
Thoughts about integrating HTM with Q-learning algorithm.

### Overview ###
1. The general idea behind reinforcement learning algorithms is to start with an environment composed of a set of states and a set of possible actions. Each action is associated with a reward value, given the current state. The goal is to learn which actions lead to maximum reward through a process of exploration and exploitation.  
2. The definition of RL is literally to solve a Markov decision process by figuring out the optimal policy that maximizes reward by transitioning between states. A state transition function might be known for the MDP environment, which will give the probability of moving to the next state given the current state and chosen action.  
3. Some RL algorithms assume the state transition function is known (model-based), while others do not (model-free).  
4. Q-learning is one such model-free RL algorithm. The algorithm begins making decisions from a randomly initialized Q-table and updates the Q values over time while building a state-action table representing the policy it has learned for obtaining the maximum reward value.

(Evolutionary algorithms could also be used to "search" for HTM-based agents that get closest to succeeding at a particular goal.)  

### Problem Definition ###

Ultimate goal: use RL algorithm to reward the compiler for generating programs that meet specified goals. During the RL, the HTM will learn a model of that process. This will give the agent an understanding of how programs can be built to achieve those goals. At that point, the MDP states can be retrieved directly from the HTM I stead of environment? Or some sort of combination?

I need a Markov decision process to define the ACE environment.

States:  
Actions:  
Rewards:  