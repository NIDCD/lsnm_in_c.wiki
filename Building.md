In order to use the LSNM libraries you need to rebuild object files from source and recompile executables. Follow the next set of steps to accomplish that (tested on RedHat Linux and OS X Yosemite 10.10.1):

1. Open a Terminal or X11 session.
2. Initialize the environment variable **$LSNM** (see [[Setting up]]).
3. Download the gcc compiler, if not already installed.
4. Rebuild object files and executables in subdirectories **code**, **code/netgen**, and **code/sim** using makefiles provided. 