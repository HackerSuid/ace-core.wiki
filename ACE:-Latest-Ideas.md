## Reinforcement Learning with HTM
Thoughts about integrating HTM with Q-learning algorithm.

### RL and Q-learning Overview
1. The general idea behind reinforcement learning algorithms is to start with an environment composed of a set of states and a set of possible actions. Each action is associated with a reward value, given the current state. The goal is to learn which actions lead to maximum reward through a process of exploration and exploitation.  
2. The definition of RL is literally to solve a Markov decision process by figuring out the optimal policy that maximizes reward by transitioning between stochastic states. A state transition function might be known for the MDP environment, which will give the probability of moving to the next state given the current state and chosen action.  
3. Some RL algorithms assume the state transition function is known (model-based), while others do not (model-free).  
4. Q-learning is one such model-free RL algorithm. The algorithm begins making decisions from a randomly initialized Q-table and updates the Q values over time while building a state-action table representing the policy it has learned for obtaining the maximum reward value.

(Evolutionary algorithms could also be used to "search" for HTM-based agents that get closest to succeeding at a particular goal.)  

### Problem Definition ###

Potential goal?: use RL algorithm to reward the compiler for generating programs that meet specified goals. During the RL, the HTM will learn a model of that process. This will give the agent an understanding of how programs can be built to achieve those goals. At that point, the MDP states can be retrieved directly from the HTM instead of environment? Or some sort of combination?

Let's start with something a bit easier and see if it works first: Q-learning algorithm that uses a set of functions in an executable to explore an environment of objects. Each object provides a certain reward metric.

#### Markov decision process definition

Environment: a set of objects composed of feature patterns  
States: an individual state is a feature pattern of one of the objects within the environment, which the actions might alter, influence, or move between i.e. memory locations, system resource, network resource, etc.   
Actions: set of functions in an executable.  
Rewards: the value of the state after an action. Will depend on the intermediate and terminal goal state(s).  

#### A Few Other Ideas

Easy: small set of functions that manipulate a memory area, which can solve basic arithmetic with a single numeric value within a range as the terminal goal answer (e.g. solution that produces X in range 0-100).  
Moderate: small set of fcns that can solve basic arithmetic with a single terminal goal, but with one or more intermediate goals (e.g. solutions that produces X in range 0-100, then Y in range 200-300, then Z in range 400-500).  
Harder: something not mathematical?

## HTM implementation

Column C1  
**Sensory pattern**: single CPU instruction  
**Location**: Relative offset from current instruction pointer to the base address of the procedure  
**Object**: Procedure of code, the object representation is essentially a function pointer that can be dereferenced to call that code

Column C2  
**Sensory pattern**: object feature pattern (same as the RL state)  
**Location**: location of feature relative to object  
**Object**: not sure yet, could just be a set of random patterns, or could be something with actual meaning  

1. Can these 2 columns vote together on a representation? I think yes, the code procedure is useful context for what external objects are being inferred.

During the learning phase, we theoretically don't even need to PTRACE_SINGLESTEP through the whole ELF. We can simply use libelf to locate all of the procedures, and then PTRACE_PEEKTEXT through every individual instruction. This wouldn't be simple though, because then we would have to compute the address of the next instruction every step.

## RL+HTM Algorithm
Q table format:
```
    A1    A2   A3
   +---+---+---+----
S1 | Q | Q | Q | ...
   +---+---+---+----
S2 | Q | Q | Q | ...
   +---+---+---+----
S3 |...|...
```

```
LR, DISCOUNT, EPISODES, DONE = 0.1, 0.95, X, False
q_table = init_qtable_random()
curr_feature = get_next_state(None) // current/initial state
for i from 0 to EPISODES-1
  while not DONE
    action = argmax(q_table[curr_feature]) // action index in qtable
    next_feature, reward, DONE = get_next_state(action)
    if not DONE
      max_next_q = max(q_table[next_feature])
      curr_q = q_table[curr_feature, action]
      new_q = (1-LR)*curr_q + LR*(reward+DISCOUNT*max_next_q)
      q_table[current_feature, action] = new_q
    curr_feature = next_feature
```