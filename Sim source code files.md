The source code used by **sim** was written in C++, and is located in the directory **$LSNM/code/sim**:

* unixmain.cc: Main **sim** interface
* win.cc: Functions specific to unix
* init.cc: Initializes simulation parameters
* parse.cc: Interprets the commands for simulation
* actfuncs.cc: Neuron activation functions
* messages.cc: Defines error messages
* outfuncs.cc: Functions for computing output of a neuron
* parsecxn.cc: Parses connection commands
* parseset.cc: Defines set structure
* siminit.cc: Initializes data structures
* simlearn.cc: Learns weights with hebbian rule
* simulate.cc: Executes network simulation
* writeout.cc: Writes out output data in MATLAB format, including PET calculations.

Additionally, the following header files, also located in **$LSNM/code/sim**, are needed to run the cc programs:
* win.h: Definitions specific to unix
* simdefs.h
* classdef.h
* externs.h
* macros.h
* simproto.h
* simdecls.h

Finally, a makefile has been made available in the directory **$LSNM/code/sim** to rebuild the executable **sim**.