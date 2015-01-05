Generally speaking, there are two executables used in LSNM: **netgen** (and its variants netgen1, netgenk, netgenA, netgenC, netgenC_au, netgenC_L, and netgenC_L_au), which is used to generate connecting weights among nodes in the neural network, and **sim** (sim1 and au_sim1), which is used to create nodes in the neural network (i.e., brain regions) and to simulate an experimental script.

### Netgen
 
SYNOPSIS: **netgen** *.ws

DESCRIPTION: For the given **\*.ws** file, specifying the connecting weights from brain region A to brain region B, it generates a weights file **\*.w**, specifying each individual connecting weight among elements of two brain regions. Batch processing can be used to execute **netgen** on several files at once (i.e., batch processing). 

### Sim
 
SYNOPSIS: **sim** *.s

DESCRIPTION: Given a description of neural network nodes (i.e., brain regions), connecting weights among nodes, and an experimental trial script, it executes a simulation and generates output files for a single trial. Batch processing can be used to execute **sim** under different experimental conditions in order to simulate multi-trial, multi-subject experiments (see [[Simulating a multi-trial, multi-subject visual experiment]] and [[Simulating a multi-trial, multi-subject auditory experiment]]).

The process of network generation and single-trial simulation for a neural network model is schematized below:

![Anatomy of a simulated trial](https://github.com/NIDCD/lsnm/blob/master/documents/lsnm.jpg)

Starting at the bottom of the figure, the first step in the process is running a batch file called **mkweights**, which executes **netgen** on each of the connecting weight files **<*.ws>**. When **mkweights** finishes its execution, we end up with a number of **\*.w** files, one for each pair of network nodes that are connected together. The file **ausimweightlist.txt**, which is put together manually, contains a list of all **\*.w** files. The file **au*.rs** (with extension **\*.rsb** for batch simulations) contains a script of the experimental timeline for a single experimental trial, and makes calls to **\*.inp** files, which contain a description of experimental stimuli, and **\*.s** files, which contain short simulation events, such as resetting the network or regulating attention levels. Near the top of the figure, the command **sim** takes as input a file of format **\<au\*.s>**, which includes: (1) a definition of each node in the neural network, (2) references to the files **au\*.rs** (or **\*.rsb**), containing the experimental timeline, and (3) **ausimweightlist.txt**, containing a list of all connecting weights in the network. The **sim** command produces output files **au\*.out**, one for each brain region simulated.