The source code files used by **netgen**, the connecting weights generator, are written in C++, and they are:
* unixmain.cc: Main netgen interface
* generate.cc :Generates the network

In addition, the following header files are necessary to run the cc programs:
* win.h: Definitions specific to unix
* defs.h: Definitions of command options
* structs.h: Defines the network structure 
* decls.h
* prototyp.h

Also, please note that you can use a makefile to rebuild the executable **netgen**.