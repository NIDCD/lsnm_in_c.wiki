The source code files used by **netgen**, the connecting weights generator, are written in C++, and they are located in the directory **$LSNM/code/netgen**:
* unixmain.cc: Main netgen interface
* generate.cc :Generates the network

In addition, the following header files, also located in **$LSNM/code/netgen**, are needed to run the cc programs:
* win.h: Definitions specific to unix
* defs.h: Definitions of command options
* structs.h: Defines the network structure 
* decls.h
* prototyp.h

Also, please note that a makefile is available in **$LSNM/code/netgen** to rebuild the executable **netgen**.