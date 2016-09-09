##### Trivial (current) motor command encoding

When ElfCodec discovers a new motor function during the procedure described above, not only does it add the function address to the list of motor functions (ElfCodec calls them CPG functions, after the notion of a semi-autonomous central pattern generator), but it also creates a pattern encoding to represent it.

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

The way `motorInputs` currently represents a motor pattern is very simplistic, but I am working on a much more advanced encoding technique that I will describe later. In the current implementation, the motor patterns for each function are discrete and completely unrelated in nature due to the way ACE knows about them. Therefore, the encoded patterns that represent them are pre-assigned, not learned. The individual bits have no meaning like an SDR does.

The binary representation for a motor command is built in the same dimensions as an HtmSublayer. The number of bits in a motor input pattern is the same as the number of mini-columns in a sublayer (layerH x layerW). The proportion of active bits in a motor pattern is also the same as the proportion of mini-columns with active cells in an SDR (layerLocalActive). The bits chosen to be active in a motor pattern are randomly selected. It is desired that these randomly selected bits are unique for each pattern so that they are completely distinct patterns, but as long as the number of bits greatly exceeds the number of patterns then it should be mathematically very likely even without verifying each bit's uniqueness among all of the existing patterns.

In summary, each function is represented as a motor command input pattern by a pre-assigned, unique, sparse, binary representation.