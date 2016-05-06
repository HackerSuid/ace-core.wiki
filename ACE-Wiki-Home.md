## ACE Overview

ACE currently stands for Auto-Conscious ELF. It is my own application written in C/C++ of the computational model of the neocortex called Hierarchical Temporal Memory (HTM). HTM is itself based on Jeff Hawkins' theory of intelligence and the neocortex, first described in his book _On Intelligence_. Active research and development of HTM and Hawkins' cortical theory is being conducted by the company called Numenta, where Hawkins is a co-founder with Donna Dubinsky who worked with him previously in the mobile telecom industry. Numenta has released an open-source project called Numenta's Platform for Intelligent Computing (NuPIC). ACE is very similar to NuPIC as an implementation of HTM - they both apply the same theory.

I have been studying HTM and Hawkins' theory since 2012, and the two purposes of ACE are to test my own understanding of the theory and to apply it in a way that I find interesting. ACE is composed of three main components: an implementation of HTM generically called _libhtm_ (I don't want my HTM implementation to be bound to any specific application), a Qt4-based user interface called _libqthtm_, and an input codec. The codec is the novel part of ACE that differentiates it from other HTM applications. I will cover the codec in much more detail later, but briefly I will say that the goal of an Auto-Conscious ELF agent is to take a Linux ELF executable and automatically build a cortical model of its function API and sensory patterns through system calls on file descriptors.

### libhtm

#### Data Structures and HTM Design

#### Algorithms and Theory of Operation

### libqthtm

#### Data Structures and Qt Design

#### Algorithms and Theory of Operation

### input codec

#### Data Structures and Codec Design

#### Algorithms and Theory of Operation

ptrace system call

libelf library