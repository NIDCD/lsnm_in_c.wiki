Programs used by **sim** are in C++, and they are:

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

The following headers are necessary to run the cc programs:
* win.h: Definitions specific to unix
* simdefs.h
* classdef.h
* externs.h
* macros.h
* simproto.h
* simdecls.h

A makefile is used to generate the executable **sim**:
* makefile
