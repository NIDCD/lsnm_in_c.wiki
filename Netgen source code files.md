Programs used by **netgen** are in C++, and they are:
* unixmain.cc: Main netgen interface
* generate.cc :Generates the network

The following headers are necessary to run the cc programs:
* win.h: Definitions specific to unix
* defs.h: Definitions of command options
* structs.h: Defines the network structure 
* decls.h
* prototyp.h

A makefile is used to generate the executable netgen:
* makefile