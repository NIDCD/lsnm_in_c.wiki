* [How do I change the connecting weights among simulated brain regions?](#weights)
* [Where is the output of my simulations?](#output)

<a name="weights"></a>
### How do I change the connecting weights among simulated brain regions?
You will need to go to the directory **$LSNM/weights/right** and find the file ending in **.ws** that corresponds to the weights matrix you intend to change. For example, to make changes in the connecting weights  from the excitatory "down-selective" module of primary auditory cortex (**EA1D**) to the excitatory "down-selective" module of secondary auditory cortex (**EA2D**) you will need to locate the file **ea1dea2d.ws** and edit it directly. You can find a description of the format used to describe connecting weights in [[Setting up a network]].

<a name="output"></a>
### Where is the output of my simulations?
The directory where the output files are written to is specified on the first line of the batch generating files located in the **$LSNM/code** directory. For example, if you use **mkbatchb_au** to generate your batch script, the output files will be written to the directory **$LSNM/batchb_output**. Please note that you can easily change this parameter by editing the file **$LSNM/code/mkbachb_au.in**. Please also note that there will be subdirectories created under **$LSNM/batchb_output** (or a directory name of your choice) that organize the output files by subject and trial number.