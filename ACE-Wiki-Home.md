## ACE Overview

ACE currently stands for Auto-Conscious ELF. It is my own application written in C/C++ of the computational model of the neocortex called Hierarchical Temporal Memory (HTM). HTM is itself based on Jeff Hawkins' theory of intelligence and the neocortex, first described in his book _On Intelligence_. Active research and development of HTM and Hawkins' cortical theory is being conducted by the company called Numenta, where Hawkins is a co-founder with Donna Dubinsky who worked with him previously in the mobile telecom industry. Numenta has released an open-source project called Numenta's Platform for Intelligent Computing (NuPIC). ACE is very similar to NuPIC as an implementation of HTM - they both apply the same theory.

I have been studying HTM and Hawkins' theory since 2012, and the two purposes of ACE are to test my own understanding of the theory and to apply it in a way that I find interesting. ACE is composed of three main components: an implementation of HTM generically called _libhtm_ (I don't want my HTM implementation to be bound to any specific application), a Qt4-based user interface called _libqthtm_, and an input codec. The codec is the novel part of ACE that differentiates it from other HTM applications. I will cover the codec in much more detail later, but briefly I will say that the goal of an Auto-Conscious ELF agent is to take a Linux ELF executable and automatically build a cortical model of its function API and sensory patterns through system calls on file descriptors.

### libhtm

libhtm is a shared library for Linux (or any platform that supports ELF object files) that exposes an API for building HTM applications. With this library, HTMs can theoretically be constructed and configured for any application. It takes a variety of parameters from an XML configuration file using the rapidxml XML parser.

#### Data Structures and HTM Design

The data structures used by libhtm correspond with the components of HTM theory: a hierarchy of cortical regions composed of individual layers. Currently, libhtm does not include cortical regions, and instead of layers, the largest functional container is called a sublayer, recognizing that cortical laminae are not uniform in architecture or function. A sublayer is composed of mini-columns containing cells that are interconnected by synapses on dendrite segments. This organization is reflected in libhtm code:

    cell.cpp
    column.cpp
    dendritesegment.cpp
    htm.cpp
    htmsublayer.cpp
    synapse.cpp

htm.cpp represents the HTM as a whole, and it is built out of sublayer objects. Sublayers operate on columns, which operate on cells, and so on.

#### Algorithms and Theory of Operation

### libqthtm

#### Data Structures and Qt Design

#### Algorithms and Theory of Operation

### input codec

#### Data Structures and Codec Design

#### Algorithms and Theory of Operation

ptrace system call

libelf library