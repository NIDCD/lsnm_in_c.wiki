!!SIMULATING AN EXPERIMENTAL TRIAL


!!!STEPS TO RUN THE SIMULATION
 
{{{
>sim au*
}}}

where au* is a file with extension *.s, and contains all the specifications needed to execute one simulation of the network. 

!!!TO PLOT RASTER FILES OF THE SIMULATIONS
  
run plotoutput.m in MatLab

!!!TO EXECUTE THE DECISION MODULE OF A SIMULATION

run decision.m in matlab

Note that this module can be executed independently of the others. The code counts the number of neurons in R that responded. If this number exceeds a given threshold, say 5, then it signals a match. A mismatch is signaled otherwise. 