## ACE Overview

ACE brings together my two greatest intellectual passions: the worlds of machine intelligence and computer hacking. Without yet explaining the meaning of its name, ACE stands for Auto-Cognitive ELF. It is my own C/C++ application of the computational model of the neocortex called Hierarchical Temporal Memory (HTM). HTM is itself based on Jeff Hawkins' theory of intelligence and the neocortex, first described in his book _On Intelligence_. Active research and development of HTM and Hawkins' cortical theory is being conducted by the company called Numenta, where Hawkins is a co-founder with Donna Dubinsky who worked with him previously in the mobile telecom tech industry. Numenta has released an open-source project called Numenta's Platform for Intelligent Computing (NuPIC). NuPIC is a Python implementation of the current state of the HTM learning algorithms. ACE is very similar to NuPIC as an implementation of HTM - they both apply the same theory.

I have been studying HTM and Hawkins' theory since 2012, and the two purposes of ACE are to test my own understanding of the theory and to apply it in a way that I find interesting. ACE is composed of three main components: an implementation of HTM generically called _libhtm_ (I don't want my HTM implementation to be bound to any specific application), a Qt4-based user interface called _libqthtm_, and a sensorimotor input codec (called an encoder in HTM theory nomenclature, but I prefer codec). The codec is the novel part of ACE that differentiates it from other HTM applications. I will cover the codec in much more detail later, but briefly I will say that the goal of an Auto-Cognitive ELF agent is to take a Linux ELF executable and automatically build a cortical model of its function API and sensory patterns through data from file descriptors. Essentially, the Auto-Cognitive ELF discovers the function API available to the program and encodes them into a list of motor command patterns. ACE will then be able to learn sequences of calls to these functions and the effects they cause in the system by watching sensory input patterns stream in through open file descriptors. The ELF executable essentially represents a reptilian organism (i.e. a reptilian executable), meaning that it already demonstrates the intelligence and behavior level analogous to a reptile but lacks the cortical power of mammalian brains. The executable should have predefined, "pre-wired" behavior to achieve some arbitrary goals, but this primitive agent is limited in success, efficiency, and complexity in achieving or modifying its goals. After ACE has been been given adequate time to observe and experiment with the program, it will then take near-full control of the program and continue learning as it explores the virtual domain it is exposed to. The ACE intelligence algorithms become embodied within the primal program in a sort of ascension event.

ACE's design is deeply integrated into the machine architecture on which it exists. The first generation protoagent, or Proto-ACE, is designed for the ELF object file format specified by the System V ABI as it is loaded into virtual memory by ld-linux.so on the Linux platform. The highly specific description of the system architecture on which ACE runs is very important because it’s within this architecture that the agent seeks to actually figure out the nature of its environment. Through its learning, the agent can create a model of the cause and effect relationship between code execution and changes in the system. The initial capacity planned for the protoagent will be to build a sensorimotor model of an arbitrary ELF executable at runtime in order to understand the association between sensory patterns and motor commands operating from the same principles as the neocortex. In this way, the agent will obtain the ability to react and take action according to the circumstances of its environment in the most intelligent way possible.

In the future, after the ELF ACE has matured, and if there is sufficient motivation, ACE could be designed to learn the API of programs in other object formats (PE/COFF, Mach-O). If this occurs, then ACE will be redefined as the Auto-Cognitive Executable. It's also possible to extend ACE to things other than object formats. Concepts such as DWARF, REST, and SOAP could enrich ACE's interaction with cyberspace.

### libhtm

libhtm is a shared library for Linux (or any platform that supports ELF object files) that exposes an API for building HTM applications. With this library, HTMs can theoretically be constructed and configured for any application. It takes a variety of parameters from an XML configuration file using the rapidxml XML parser. libhtm is not dependent on the specifics of ACE applications, and the shared library does not provide sensory codecs or behavioral actuators to any application linking with it, just as the cerebral cortex does not provide an organism with sensory organs or motor systems. libhtm is an independent and distinct library that can be linked into any executable, but it provides the mediation of knowledge and learning to ACE.

#### Data Structures and HTM Design

The data structures used by libhtm correspond with the components of HTM theory: a hierarchy of cortical regions composed of individual layers. Currently, libhtm does not include cortical regions, and instead of layers, the largest functional container is called a sublayer, recognizing that cortical laminae are not uniform in architecture or function. A sublayer is composed of mini-columns containing cells that are interconnected by synapses on dendrite segments. This organization is reflected in libhtm code:

    cell.cpp
    column.cpp
    dendritesegment.cpp
    htm.cpp
    htmsublayer.cpp
    synapse.cpp

htm.cpp represents the HTM as a whole, and it is built out of sublayer objects. Sublayers operate on columns, which operate on cells, and so on.

To create an HTM using libhtm requires linking it to an executable. Then, an HTM object can be instantiated from the definition in htm.h. The constructor takes no arguments, but the HTM object must be initialized with InitHtm(), which loads an XML configuration file. During initialization, the codec is also loaded using load-time registration of a static subclass object

At this point, the HTM is ready to start learning sequences of patterns. PushNextClaInput() will iterate through each sublayer and call CLA() on each one to serially execute the CLA within each layer (the first sublayer operates on the output generated by the codec, which represents a binary encoding of the input).

#### Algorithms and Theory of Operation

##### Initialization of HTM components

###### HTM

The main HTM object.

###### Sublayers
###### Columns
###### Cells
###### Dendrite segments
###### Synapses

##### Spatial pooler

##### Sequence memory

### libqthtm

#### Data Structures and Qt Design

#### Algorithms and Theory of Operation

### Sensorimotor codec

#### Overview

The role of the sensorimotor codec is to encode raw patterns of world signals into a geometric binary representation. In other words, codecs transduce one mode or medium of information to another. For example, the rgba color and light values of an image file must be changed into a generic binary representation to interface with HTM. The codec handles encoding both sensory and motor patterns as the signals propagate from sensory space and central pattern generators (cpgs).

The patterns of motor commands for ACE are the encoded representations of function calls that change the agent's world or the perception of it. An important attribute of function calls is that they are intrinsically developed hierarchically. Function call stacks are arbitrarily long, limited by the memory capacity of the machine, and higher level functions often abstract out mechanical details that lower level functions take care of. This practice makes them reusable, a benefit of hierarchies in general. Functions are also never simple, atomic mechanisms; function symbols always point to a memory address storing at least several processor instructions, even if they're as trivial as setting up the stack frame, moving a word, and returning. This means that motor command patterns represent machine code that actually executes some behavior in the system. Generated motor behavior in an ACE agent is in the form of learning to control the functions defined in an ELF executable's API.

The cortical learning algorithms that ACE is based upon work by forming associations between sensory and motor patterns. As sensory patterns stream into ACE's HTM, motor patterns that influenced those sensory patterns become associated causes of them. Hence, the sensory patterns for ACE come from sensory sources that give it the means to perceive the effects of its motor commands. Therefore, this is highly dependent upon the domain in which the agent operates. For example, right now, ACE reads in sensory patterns from file descriptors that are generated from motor commands.

#### Data Structures and Codec Design

When designing ACE's framework for building codecs, I intended for it to be a straightforward process to create new ones. In order to do this, there is a Codec abstract base class in libhtm that provides a generic interface with the HTM for new user-defined codecs to derive from. This is done by simply subclassing the base class, defining the required pure virtual functions, and registering with the base class's static registry functions at ACE load-time. This modular design of codecs makes both creating new codecs and understanding existing ones much easier (for other programmers as well as the creator).

In src/libhtm/src/codec_base.h, you can see the static registry functions:

    template <typename D>
    static bool const Register()
    {
        Instance = new D();
        return true;
    }
    static Codec* Instantiate()
    {
        return Instance;
    }

When a new codec is registered, __Instance__ will become a pointer to an object of the subclass to Codec. Thus, at run-time libhtm can simply call Codec::Instantiate() and receive a pointer to the correct Codec derived class. So, how does a user actually point the base Codec to their derivative? In ACE's highest-level GNU Makefile, you can see three variables that are required to be defined at build-time: HTMDIR, UIDIR, and CODECDIR. These variables exist due to how I initially planned to organize ACE's code. I originally intended to make libhtm, libqthtm, and the codec all be modular pieces of code in separate git repos. Then, you would inform the make system of their locations via these variables. This is still the case even though it's all packaged into one repo, but it is still theoretically possible to build the entire program from custom directory paths. I plan to make these variables all optional in the future when I move the project to use a true Autotools-based build system instead of my hand-crafted, high-maintenance Makefiles.

The packaged ACE codec that derives the base Codec interface is located at src/codec/src/codec.h. It is called the ElfCodec. Build it by setting CODECDIR={ACE top-level}/src/codec/src. In src/codec/src/codec.cpp the codec is registered with libhtm at load-time:

    bool const ElfCodec::registered = Codec::Register<ElfCodec>();

When codec.o is loaded into memory as part of ACE's image by the dynamic linker, this static variable is set to true when the static Register function is executed. __Instance__ will then point to an ElfCodec. Now, at run-time during libhtm initialization, the codec is instantiated with libhtm having no knowledge of the underlying subclass other than the base interface it inherited by virtue of C++ polymorphism. From Htm::InitHtm() in src/libhtm/src/htm.cpp (Note: codec is declared in htm.h):

    Codec *codec;
    ...
    // instantiation of the codec.
    if (!(codec = Codec::Instantiate()))
        abort();

There is one more very important design feature of the ACE ElfCodec. The sensory domain of ACE is mediated through reading data in from a generic file descriptor (fd) and encoding that data into a binary representation. The encoding technique is quite different for different types of files. The potential is huge. A few examples include any number of image files, csv files, plain ASCII text, even network sockets streaming in any number of different kinds of data. ACE is designed to take environmental sensory input from any and every source possible that informs itself of the effects from its motor behavior. This suggested a modular approach around ElfCodec's sensory input that allows one to easily add new ways for ACE to encode patterns from new types of files. These parts of ElfCodec are called subcodecs.

To make the process of introducing new input subcodecs easier, I created a sensory codec registry with a factory into ElfCodec, a kind of dynamic subcodec registry similar to the libhtm codec registry.

From src/codec/src/codec.h:

    class SensoryCodecFactory
    {
    public:
        ~SensoryCodecFactory()
        {
            typename std::map<const char *, SensoryCodec *, strcmpr>::iterator it =
                CodecCtorMap.begin();
            while (it != CodecCtorMap.end())
            {
                delete (*it).second;
                ++it;
            }
        }

        void Register(const char *id, SensoryCodec *Ctor)
        {
            CodecCtorMap[id] = Ctor;
        }

        SensoryCodec* Get(const char *id)
        {
            return CodecCtorMap[id];
        }

    private:
        std::map<const char *, SensoryCodec *, strcmpr> CodecCtorMap;
    };

Subcodecs are registered into the C++ associative map CodecCtorMap using the file extension for which the subcodec provides an encoding as the key and a pointer to an object of the subcodec as the mapped value of the key. This creates a lookup table (registry) of file types to the appropriate subcodec. The registration takes place inside ElfCodec's constructor. For example, the bitmap subcodec is registered with the following,

From the ElfCodec constructor in src/codec/src/codec.cpp:

    sensoryCodecFactory.Register((char *)".bmp", new BitmapCodec());

After subcodecs are registered with ElfCodec, the `Get()` factory method is used to obtain the appropriate subcodec given the type of file that was opened based on the extension. The following code is an example of how the factory would be used for a bitmap file,

    SensoryCodec *subcodec = sensoryCodecFactory.Get((const char *)".bmp");

The SensoryCodec class defines an interface for all sensory subcodecs that ElfCodec can call from. This example implies a `BitmapCodec` class that subclasses `SensoryCodec` and implements the virtual functions.

#### Algorithms and Theory of Operation

There are primarily two algorithms underlying ElfCodec's capabilities. First, it must perform some pre-processing of the ELF executable's object file to obtain necessary information about the function API. Second, ElfCodec must analyze and intercept certain machine code instructions during run-time to learn sequences of sensorimotor input patterns. Specifically, the codec intercepts sensorimotor function calls as they are executed by the cpu in order to learn the sequences.

##### Function API discovery

The technique employed by ACE's ElfCodec to discover the target executable's API requires a fairly advanced understanding of how function code is represented and interpreted in an ELF object file. I won't go over the details of what ELF is or what it looks like, so it is assumed the reader has already learned at least the basic layout of it before wanting to comprehend all of the ElfCodec code.

ElfCodec is built with libelf to perform operations on the ELF file. It begins parsing ELF headers of the target when libhtm initializes the codec object. Information about function symbols is located in a couple different sections. The symbol table (section .symtab) contains all symbols defined in the executable, data and code (functions). Each entry in the symtab contains several bits of information about an individual symbol, but what's important to ElfCodec is the string table index (to resolve the symbol's name), the section index where its code is defined, and the virtual memory address where it gets called from. It will become apparent later why ElfCodec needs to know the specific section header index for some functions instead of pulling them from the standard one.

There are some other functions required by ACE contained in the procedure linkage table (.plt). The plt contains stub entries for each function that are actually code trampolines into the global offset table (.got.plt). The function symbols defined in .plt and .got.plt are dynamically linked functions from DSOs like glibc. These symbols are dynamic, thus they are referenced in the dynamic symbol table .dyn.sym instead of .symtab. Through some additional computations, the function address is resolved by using the function's .dyn.sym index to find its entry in the relocation table (.rel.plt) which is used to find the function's true code definition in .got.plt. The plt is then searched through to find this .got.plt address, which yields the effective address that is called during run-time by the program.

Those are the general techniques that ACE's ElfCodec employs to enumerate an ELF executable's API, though some of the deeper, more obscure steps were omitted. However, ACE does not actually care about every single function symbol a program contains within its ELF sections. The cortical learning algorithms that ACE implements are designed to learn sensorimotor patterns. This means that the only function calls that should be sought out of the executable are the ones that cause a change in the digital organism's state or environment. For ACE, this has been defined as functions that result in new data patterns in the fd sensory subcodecs. The question is: how can ACE differentiate between sensory or motor functions and other incidental ones?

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

Yes, motor commands are patterns just like sensory patterns. They ascend and descend neural pathways in the same way sensory input does. Encoding sensory input patterns from image files is fairly well understood by the HTM community, so there's no mystery how it's probably done. Encoding function call motor commands has not been done before AFAIK.

##### Motor command encoding

When ElfCodec discovers a new motor function during the procedure described above, not only does it add the function address to the list of motor functions (ElfCodec calls them CPG functions, after the notion of a semi-autonomous central pattern generator), but it also creates a pattern encoding to represent it.

From the ElfCodec::Init() function of src/codec/src/codec.cpp:

    if (sym.st_shndx == cpg_ndx) {
        cpgFunctions.push_back(sym.st_value);
        AddNewMotorEncoding(sym.st_value);
    }

cpg_ndx is the index of the motor (cpg) ELF section. Functions defined in this section are automatically treated as motor functions. AddNewMotorEncoding() encodes the motor function and adds it to the list of patterns. This is not done for sensory functions because the sensory input patterns come in as data from fds, but for motor commands, the function call address itself also becomes the input pattern.

ElfCodec maintains an associative map of motor commands called `motorCommandEncodings`:

    std::map<unsigned int, SensoryRegion *> motorCommandEncodings;

It maps a motor function address as an unsigned int to the motor pattern that represents it. Essentially, AddNewMotorEncoding() creates a new binary representation from the same class that sensory patterns are created from - a SensoryRegion. The pattern of a SensoryRegion is stored in the member variable `input`, which is a two-dimensional array of SensoryInput objects that can be in an active or inactive state.

    SensoryInput ***motorInputs=(SensoryInput ***)malloc(
        sizeof(SensoryInput **) * codecHeight
    );

The way `motorInputs` represents a motor pattern is very simplistic. It is somewhat inspired by NuPIC's discrete category encoder. The motor patterns for different functions are discrete and completely unrelated in nature in the way ACE knows about them. Therefore, the encoded patterns that represent them are fixed from the start and not learned. The individual bits have no meaning like an SDR does. There are certainly some potential encoding parameters for functions that could cause them to be semantically similar in some ways, but it didn't appear to be a useful exercise for ACE at this stage. The sensorimotor functions ACE learns don't change over time like the sensory patterns do, only the sequences they form and the sensory contexts they cause.

Before covering the current motor encoding technique, let me briefly discuss that last point further. There are two conditions that would obligate ElfCodec to encode motor patterns into true semantic SDRSs: 1) if each and every function of the target executable altered or influenced ACE's sensory perception, then the custom ELF sections would be unnecessary since every function is sensorimotor, and 2) if an undefined number of functions were possible, allowing ACE to modify its own API by creating new functions while running live. These two conditions would make ACE become quite equivalent to biological intelligence. Each bit in a motor representation would provide meaning to the pattern, allowing the HTM to learn the meaning of functions and their composition. With a distributed model of function calls in cortical L5, and especially within a hierarchy of connected regions, the HTM will be able to generate novel motor behavior, executing new code on the machine. If I could find a practical way to encode the actual machine code of entire functions, then updating ElfCodec with this capability would be incredible.

It is true that compiled machine code already exists in binary form, but even so, there are a few problems that need solved before that is possible.

1. The machine code of different functions are not the same dimensionality, so there needs to be a way to start with varying numbers of bits in the original, raw pattern but always end up with a bit pattern having a fixed size dimensionality.

2. This is possibly not so much a problem as it is something to consider along with the problem. The number of bits that compose a function is unlimited, and the sheer number of them in most functions is huge. For example, the simple sensory function in one of ACE's example programs is 384 bytes, or 3072 bits, in size. Its unclear how feasible it would be to scale a codec for this.

While I am figuring out how to accomplish the above encoding method for functions, ElfCodec::AddNewMotorEncoding() uses a much simpler approach. The binary representation for a motor command is built with the same dimensions as an HtmSublayer. The number of bits in a motor pattern is the same as the number of columns in a sublayer (layerH & layerW). The number of active bits in a motor pattern is also the same as the number of columns with active cells in an SDR (layerLocalActive percent of layerW x layerH). The bits chosen to be active in a motor pattern are randomly selected. It is desired that these randomly selected bits are unique for each pattern so that they are completely distinct patterns, but as long as the number of bits greatly exceeds the number of patterns then it should be mathematically very likely even without verifying each bit's uniqueness among all of the existing patterns.

##### Interception of machine code & sensorimotor patterns

A very big set of related questions still remains: how does ACE actually **know** what the subcortical ELF is doing? How does it intercept function calls, file descriptor data, and anything else going in or out of it? And how does it intend on controlling code execution? This is where the magic really happens, and this one part is what actually gave me the idea to develop ACE.

Recall that at the beginning of the _algorithms_ subsection of the _Input codec_ section I said ACE's ElfCodec has two underlying algorithms. The first one has already been described involving pre-processing the ELF object file to discover the function API, particularly the sensorimotor API. The end result of this necessary first step is an associative map that links each function call address to the binary representation of the encoded motor command pattern. ACE then uses this information in the second ElfCodec algorithm.

ptrace(2)