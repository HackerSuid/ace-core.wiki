##### Trivial (current) motor command encoding

Because I didn't know how to encode any arbitrary function, the question for the trivial encoder is: how can ACE differentiate between actual sensorimotor functions and other incidental ones?

The solution I developed uses custom ELF sections to denote sensory, motor, and sensorimotor functions. This requires special code to be compiled into the program. It also requires that the compiler supports the GNU compiler section attribute. Both requirements seem reasonable enough to me.

For example, to mark a function as a sensory function, one would add the following attribute to its definition:

    __attribute__((section (".sensory")))
    int a_sensory_func()
    {
        // Sense something
    }

The symbol for `a_sensory_func()` in the symtab will now identify itself with an index to the .sensory section, and its address is taken from the symbol table entry and stored in the list of sensory functions. The exact same technique is used to sort motor and sensorimotor functions into lists within ACE.

So, what about a function makes it sensory, motor, or sensorimotor? These categories of functions differentiate the kind of code that they execute. Recall that sensory patterns arrive from open files. This means that sensory functions of the ELF executable must open and read from a file, and ACE will intercept this and direct the pattern into libhtm. Currently, ElfCodec requires the sensory functions to open a new fd with each call, but a future enhancement would allow reusing the fd and associate it with the previous open call.

Motor functions do not have any special requirements to conform to. At the moment, ACE does not do anything with purely motor functions that lack any sensory context; they just pass through, though they are marked in the motor section. This is expected because the cortical learning algorithms need sensory input with or without motor commands to build its sequence memory like the neocortex does.

In addition to sensory and motor functions are the more common sensorimotor functions. These are functions that call a motor function in a sensory context, which means it calls a sensory function afterward to observe the environmental alteration. ACE will see a call to both of these functions and send both patterns to libhtm in a sensorimotor pattern object.

Yes, motor commands are patterns just like sensory patterns. They ascend and descend neural pathways in the same way sensory input does. Encoding sensory input patterns from image files is fairly well understood by the HTM community, so there's no mystery how it's probably done. Encoding function call motor commands has not been done before AFAIK. This is the trivial technique. The more interesting and sophisticated version is described [here](https://github.com/HackerSuid/ACE/wiki/Advanced-(new)-machine-code-encoder-technique).

When ElfCodec discovers a new motor function during the function API discovery phase, not only does it add the function address to the list of motor functions (ElfCodec calls them CPG functions, after the notion of a semi-autonomous central pattern generator), but it also creates a pattern encoding to represent it.

From the ElfCodec::Init() function of src/codec/src/codec.cpp:

    if (sym.st_shndx == cpg_ndx) {
        cpgFunctions.push_back(sym.st_value);
        AddNewMotorEncoding(sym.st_value);
    }

cpg_ndx is the index of the motor (cpg) ELF section. Functions defined in this section are automatically treated as motor functions. Functions not defined in ".cpg" (and there are normally a lot) are not considered by ElfCodec to be motor commands. AddNewMotorEncoding() encodes the motor functions and adds them to the list of patterns. This is not done for sensory functions because the sensory input patterns come in as data from fds, but for motor commands, the function itself also becomes the input pattern.

ElfCodec maintains an associative map of motor commands called `motorCommandEncodings`:

    std::map<unsigned int, SensoryRegion *> motorCommandEncodings;

It maps a motor function address as an unsigned int to the motor pattern that represents it. Essentially, AddNewMotorEncoding() creates a new binary representation from the same class that sensory patterns are created from - a SensoryRegion (because, to the cortex, it's all just patterns). The pattern of a SensoryRegion is stored in the member variable `input`, which is a two-dimensional array of SensoryInput objects that can be in an active or inactive state.

    SensoryInput ***motorInputs=(SensoryInput ***)malloc(
        sizeof(SensoryInput **) * codecHeight
    );

The way `motorInputs` currently represents a motor pattern is very simplistic and the reason this technique is considered very trivial. The motor patterns for each function are discrete and completely unrelated in nature due to the way ACE knows about them. A function called add_numbers() is semantically unrelated to another function called AddNumbers() just because they are different functions. Therefore, the encoded patterns that represent them are pre-assigned, not learned. The individual bits have no meaning like an SDR does. This is obviously not an interesting way to encode functions.

The binary representation for a motor command is built in the same dimensions as an HtmSublayer. The number of bits in a motor input pattern is the same as the number of mini-columns in a sublayer (layerH x layerW). The proportion of active bits in a motor pattern is also the same as the proportion of mini-columns with active cells in an SDR (layerLocalActive). The bits chosen to be active in a motor pattern are randomly selected. It is desired that these randomly selected bits are unique for each pattern so that they are completely distinct patterns, but as long as the number of bits greatly exceeds the number of patterns then it should be mathematically very likely even without verifying each bit's uniqueness among all of the existing patterns.

In summary, each function is represented as a motor command input pattern by a pre-assigned, unique, sparse, binary representation. This representation can be used to provide motor context to sensory patterns.