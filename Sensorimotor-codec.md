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

There are primarily two algorithms underlying ElfCodec's capabilities. First, it must perform some pre-processing of the ELF executable's object file to obtain necessary information for discovering and encoding the function API. Second, ElfCodec must analyze and intercept certain machine code instructions during run-time to learn sequences of sensorimotor input patterns. Specifically, the codec intercepts sensorimotor function calls as they are executed by the cpu in order to learn the sequences.

##### Function API discovery

The technique employed by ACE's ElfCodec to discover the target executable's API requires a fairly advanced understanding of how function code is represented and interpreted in an ELF object file. I won't go over the details of what ELF is or what it looks like, so it is assumed the reader has already learned at least the basic layout of it before wanting to comprehend all of the ElfCodec code. ElfCodec is built with libelf to perform operations on the ELF file. It begins parsing ELF headers of the target when libhtm initializes the codec object. Information about function symbols is located in a couple different sections, one for locally defined functions and another for dynamic functions.

The symbol table section .symtab contains all symbols referenced from within in the executable, data and code (functions). Each .symtab entry contains several fields of information about an individual symbol such as the string table index (to resolve the symbol's name), the section index where its code is defined, and a value which represents the virtual memory address where it gets called from. For local function code, the symbol value is defined. However, symbol values for dynamic functions are left undefined (until load-time).

Dynamic functions must also be discovered by ACE, and these are described in the dynamic section .dynamic. Dynamic functions are actually called from addresses in the procedure linkage table (.plt). The PLT contains stub entries for each function, where a stub of code provides a layer of indirection so the code calling the function does not need to know where the function is actually loaded into memory, which is useful for dynamically linked, position-independent functions. Each PLT stub contains 3 instructions to call a function indirectly. The real address of the function is stored in the global offset table (GOT, .got.plt), so the first instruction of a PLT entry dereferences that GOT pointer and jumps there. However, by default, the link editor constructs the PLT and .got.plt with a method called lazy binding. When a dynamically linked program is first loaded into memory with a shared library, every GOT pointer of each PLT entry redirects the flow of execution to the second instruction in the PLT entry, not to the address where the library's function is actually loaded. This is a performance enhancement feature because it can take a significant amount of time for the dynamic linker to resolve every function at load-time, especially when there are thousands, whereas simply pointing the GOT back to the PLT entry plus a fixed offset takes virtually no time. This redirection technique is called a code trampoline, because the flow of execution leaves the PLT and "bounces back." The instruction that the trampoline lands on (the second of three) is a push instruction that pushes a value called relocation offset onto the stack that identifies which function this PLT stub represents through the relocation table. The third instruction redirects control to the dynamic linker itself which uses the relocation offset to actually overwrite the GOT pointer with the real address of the function. It then transfers control to this address and finishes. Next time the function's PLT entry is called, this indirection does not occur because the GOT pointer now points to the real function.


that are actually code trampolines into the global offset table (.got.plt). The function symbols defined in .plt and .got.plt are dynamically linked functions from DSOs like glibc. These symbols are dynamic, thus they are referenced in the dynamic symbol table .dyn.sym instead of .symtab. Through some additional computations, the function address is resolved by using the function's .dyn.sym index to find its entry in the relocation table (.rel.plt) which is used to find the function's true code definition in .got.plt. The plt is then searched through to find this .got.plt address, which yields the effective address that is called during run-time by the program.

Those are the general techniques that ACE's ElfCodec employs to enumerate an ELF executable's API, though some of the deeper, more obscure steps were omitted. Theoretically, though, ACE does not actually care about every single function symbol a program contains within its ELF sections. The cortical learning algorithms that ACE implements are designed to learn sensorimotor patterns. This means that the only function calls that should be sought out of the executable are the ones that cause a change in the digital organism's state or environment. For ACE, this has been defined as functions that result in new data patterns in the fd sensory subcodecs. Although, technically, every function does cause internal changes within the program's running memory image in various ways: modifying the program stack, manipulating the data segment, changing an external object, etc. There was a theoretical limitation in the beginning of the ElfCodec that prevented me from developing a practical algorithm for automatically encoding all functions used by a program. So, the first implementation of ElfCodec uses a rather trivial strategy to encode user-specified functions, but later on I will explain how I eventually solved the problem of automatically encoding generic functions.

[Trivial (current) function encoder technique](https://github.com/HackerSuid/ACE/wiki/Trivial-(current)-function-encoder-technique)

[Advanced (new) machine code encoder technique](https://github.com/HackerSuid/ACE/wiki/Advanced-(new)-machine-code-encoder-technique) 

##### Interception of machine code & sensorimotor patterns

A very big set of related questions still remains: how does ACE actually **know** what the subcortical ELF is doing? How does it intercept function calls, file descriptor data, and anything else going in or out of it? And how does it intend on controlling code execution? This is where the magic really happens, and this one part is what actually gave me the idea to develop ACE.

Recall that at the beginning of the _algorithms_ subsection of the _Input codec_ section I said ACE's ElfCodec has two underlying algorithms. The first one has already been described involving pre-processing the ELF object file to discover the function API, particularly the sensorimotor API. The end result of this necessary first step is an associative map that links each function call address to the binary representation of the encoded motor command pattern. ACE then uses this information in the second ElfCodec algorithm.

ptrace(2)