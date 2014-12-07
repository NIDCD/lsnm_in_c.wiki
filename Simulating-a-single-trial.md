Type the following at the bash command line:

    >sim au*

where au* is a file with extension *.s, and contains all the specifications needed to execute one simulation of the network. 

To plot raster files of the simulations:
  
    run plotoutput.m in MatLab

To execute the decision module of a simulation:

    run decision.m in matlab

Note that this module can be executed independently of the others. The code counts the number of neurons in R that responded. If this number exceeds a given threshold, say 5, then it signals a match. A mismatch is signaled otherwise. 