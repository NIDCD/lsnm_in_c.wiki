It is possible to run LSNM on a Mac by rebuilding all object files from source and recompiling executables. Follow the next set of steps to accomplish that (tested on OS X Yosemite 10.10.1):

1. Download LSNM to your Mac (see [[Downloading LSNM]]).
2. Open a Mac terminal or X11 session.
3. Initialize the environment variable **$LSNM** (see [[Setting the path for LSNM]]).
4. Download the gcc compiler for OS X, if not already installed.
5. Erase object files (**\*.o**) from subdirectories **code**, **code/netgen**, and **code/sim**.
6. Edit **unixmain.cc** in subdirectories **code**, **code/netgen**, and **code/sim** to change **"main"** declarations to **"int main"**.
7. Rebuild object files and executables in subdirectories **code**, **code/netgen**, and **code/sim** using makefiles provided.