## Reinforcement Learning with HTM
Thoughts about integrating HTM with Q-learning algorithm.

### RL and Q-learning Ovetview
1. The general idea behind reinforcement learning algorithms is to start with an environment composed of a set of states and a set of possible actions. Each action is associated with a reward value, given the current state. The goal is to learn which actions lead to maximum reward through a process of exploration and exploitation.  
2. The definition of RL is literally to solve a Markov decision process by figuring out the optimal policy that maximizes reward by transitioning between stochastic states. A state transition function might be known for the MDP environment, which will give the probability of moving to the next state given the current state and chosen action.  
3. Some RL algorithms assume the state transition function is known (model-based), while others do not (model-free).  
4. Q-learning is one such model-free RL algorithm. The algorithm begins making decisions from a randomly initialized Q-table and updates the Q values over time while building a state-action table representing the policy it has learned for obtaining the maximum reward value.

(Evolutionary algorithms could also be used to "search" for HTM-based agents that get closest to succeeding at a particular goal.)  

### Problem Definition ###

Ultimate goal: use RL algorithm to reward the compiler for generating programs that meet specified goals. During the RL, the HTM will learn a model of that process. This will give the agent an understanding of how programs can be built to achieve those goals. At that point, the MDP states can be retrieved directly from the HTM I stead of environment? Or some sort of combination?

I need a Markov decision process to define the ACE environment.

States:  
Actions:  
Rewards:  

## HTM implementation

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
