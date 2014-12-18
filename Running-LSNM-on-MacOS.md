Whereas the LSNM was written for Unix systems, it is possible to run LSNM on a Mac. You will need to rebuild all object files from source and recompile executables. Follow the next set of steps to accomplish that (tested on OS X Yosemite 10.10.1):

1. Download LSNM to your Mac
2. Open a Mac terminal or X11 session
3. Set the environment variable **$LSNM**
4. Download gcc compiler for Mac, if not already installed
5. Erase all the object files (*.o) from subdirectories **code*, **code/netgen**, **code/sim**
6. Go to unixmain.cc in subdirectories **code**, **code/netgen**, and **code/sim** and change **main** declarations to **int main**
7. Recompile all executable in subdirectories **code**, **code/netgen**, **code/sim** using makefiles provided