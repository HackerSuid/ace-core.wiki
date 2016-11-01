#### Advanced motor encoding technique

##### Overview and statement of original problem

The first implementation of the function encoder was very simplistic. It was only meant to add basic motor context into the existing L2/3 sequence memory algorithm as a way to somewhat model and test a form of L4 sensorimotor inference, so simply creating a fixed representation for each function was sufficient. However, HTM and the cortex both exploit semantically similar structure within patterns, and function code definitely contains structured patterns similar to vision and touch. So in order to prepare for a true model of L4, and eventually L6 and L5, a more sophisticated and robust technique needs to be developed for encoding functions.

Program functions certainly possess various semantic meanings that are derived from the characteristics and properties given to them by programmers and compilers. Programmers normally think about functions from the perspective of high-level source code and programming language syntax, or possibly even at the level of the ABI. However, crafting a method for extracting all of the possible semantic features from any arbitrary function is a very difficult problem, but one for which machine learning techniques are designed (if the problem can be appropriately framed).

The goal of this new technique is to represent functions as sparse distributed representations (SDRs) that are derived from their raw, binary machine code. There are two main reasons that would obligate ElfCodec to encode motor patterns into true semantic SDRs:

1. If each and every function of the target executable altered or influenced ACE's sensory perception, then the custom ELF sections would be unnecessary since every function is sensorimotor (the old technique would still work here, but it's still not ideal).

2. If an undefined, possibly infinite number of functions were possible, allowing ACE to modify the program's function API by creating new functions while running live.

These two conditions would make ACE become quite equivalent to biological intelligence. Each bit in a motor representation would provide meaning to the pattern, allowing the HTM to learn the meaning of functions and their composition. With a distributed model of function calls the HTM will be able to generate novel motor behavior, executing new code on the machine.

Even though compiled machine code already exists in binary form, there are a few problems that need solved.

1. The machine code of different functions are not the same dimensionality, so there needs to be a way to start with varying numbers of bits in the original, raw pattern but always end up with a bit pattern having a fixed size dimensionality.

2. The bits of the machine code have no inherent meaning.

3. This is possibly not so much a problem as it is something to consider along with the problem. The number of bits that compose a function is unlimited, and the sheer number of them in most functions is huge. For example, the simple sensory function in one of ACE's example programs is 384 bytes, or 3072 bits, in size. Its unclear how feasible it would be to scale a codec for this.

##### The solution

In order to solve the first and second problems, a dimensionality reduction technique is applied to the set of all function definitions. The functions will be cleverly modified in a way that normalizes their dimensionality to be equal, with the resulting functions remaining equivalent to the originals. This will allow me to represent each function with the same number of bits while still retaining their meaning.  The third problem does not appear as long as the dimensionality reduction algorithm can handle a potentially huge number of inputs. Once all of the functions can be encoded to a single, reduced dimension, then the resulting encoded pattern can be provided to the HTM.

There are many dimensionality reduction techniques, but the one I have chosen to implement in ElfCodec is the unsupervised autoencoder. Autoencoders are a type of deep neural network, similar to RBM and convolutional networks, having an input node layer, at least one hidden node layer, and an output node layer. They exploit properties of deep networks in an attempt to learn an approximation of the identity function. Typically, the architecture of backpropagation neural networks does not define the number of nodes in the input or output layers, and they learn a function that predicts a target value Y given an input X. In both of these respects, autoencoders are different. Given an input X, autoencoders try to reconstruct X in the output layer, which means that the input and output layers contain the same number of nodes.

The clever idea underlying autoencoders is the combination of approximating the identity function and restricting the hidden layer nodes such that the identity function is never completely learned. If there are fewer hidden nodes than input/output nodes or if sparse activation is enforced on the hidden nodes, then the autoencoder is forced to try learning a "compressed" representation, or code, of the input. The hidden layer is able to learn the underlying structure of the data, and the hidden nodes will extract the salient features within that structure. This feature extraction property of autoencoders solves problem number 2.