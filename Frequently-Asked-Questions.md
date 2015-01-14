* [How do I change the connecting weights among simulated brain regions?](#weights)

<a name="weights"></a>
## How do I change the connecting weights among simulated brain regions?
You will need to go to the directory **$LSNM/weights** and find the file ending in **.ws** that corresponds to the weights matrix you intend to change. For example, to make changes in the connecting weights  from the excitatory "down-selective" module of primary auditory cortex (**EA1D**) to the excitatory "down-selective" module of secondary auditory cortex (**EA2D**) you will need to locate the file **ea1dea2d.ws** and edit it directly. You can find a description of the format used to describe connecting weights in (https://github.com/NIDCD/lsnm/wiki/Setting-up-a-network#how-to-define-a-network)