In order to install LSNM you need to rebuild object files from source and recompile executables. Follow the next set of steps to accomplish that (tested on RedHat Linux and OS X Yosemite 10.10.1):

1. Download LSNM (see [[Downloading LSNM]]).
2. Open a Terminal or X11 session.
3. Initialize the environment variable **$LSNM** (see [[Setting the path for LSNM]]).
4. Download the gcc compiler, if not already installed.
5. Rebuild object files and executables in subdirectories **code**, **code/netgen**, and **code/sim** using makefiles provided.