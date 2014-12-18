Generally speaking, there are two executables used in LSNM: **netgen** (and its variants netgen1, netgenk, netgenA, netgenC, netgenC_au, netgenC_L, and netgenC_L_au), which is used to generate connecting weights among nodes in the neural network, and **sim** (sim1 and au_sim1), which is used to create nodes in the neural network (i.e., brain regions) and to simulate an experimental script.

* netgen
 
SYNOPSIS: **netgen** *.ws

DESCRIPTION: For the given *.ws file, it generates a weights file $*.w$. The script shells can be used here to execute netgen1 on several files. The script shell is called ''mkweights''.

* sim
 
SYNOPSIS: **sim** *.s

DESCRIPTION: Given an experimental trial script, it generates network nodes (i.e., brain regions), executes a simulation, and generates output files.