In order to run LSNM simulations on your Unix workstation, you will need to let the system know the location of LSNM. To do that, you need to declare the value of the environment variable **$LSNM** by adding the following two lines at the end of your .bash_profile:

    LSNM=$HOME/location/of/LSNM/files
    export LSNM

The first time you set that up you will need to force linux to read the .bash_profile and upload it to memory by doing the following:

    $ source .bash_profile


You do not need to do that again because linux will read the .bash_profile everytime you log in and upload the variables contained there into memory.

The code uses the environmental variable LSNM to locate the working directory for input/output of simulations, as well as for finding the executables.