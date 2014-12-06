To set up the path of the directory of LSNM, you need to add the following lines to your .bash_profile:

    LSNM=$HOME/location/of/LSNM/files

    export LSNM


The first time you set that up you will need to force linux to read the .bash_profile and upload it to memory by doing the following:

    $ source .bash_profile


You do not need to do that again because linux will read the .bash_profile everytime you log in and upload the variables contained there into memory.

The code uses the environmental variable LSNM to locate the working directory for input/output of simulations, as well as for finding the executables.