* [How do I change the connecting weights among simulated brain regions?](#weights)
* [Where is the output of my simulations?](#output)
* [How do I add/remove brain regions from my neural network?](#regions)
* [Can I run the simulations on my Mac?](#mac)
* [Why is the batch script unable to find input files it needs to run a simulation?](#unabletofind)
* [Can I run the simulations on my PC?](#pc)
* [I have successfully performed a delayed match-to-sample simulation using LSNM and I am able to see the raw output files; however, I don't see a file anywhere that indicates the number of matches or mismatches found. Why is this?](#matches)
* [How can I convert the raw output files into simulated PET or fMRI BOLD signal?](#petbold)
* [Do I need to have Matlab to run the simulations?](#matlab)
* [Can I build my own neural network models using LSNM?](#new)

<a name="weights"></a>
### How do I change the connecting weights among simulated brain regions?
You will need to go to the directory **$LSNM/weights/right** and find the file ending in **.ws** that corresponds to the weights matrix you intend to change. For example, to make changes in the connecting weights  from the excitatory "down-selective" module of primary auditory cortex (**EA1D**) to the excitatory "down-selective" module of secondary auditory cortex (**EA2D**) you will need to locate the file **ea1dea2d.ws** and edit it directly. You can find a description of the format used to describe connecting weights in [[Setting up a network]].

<a name="output"></a>
### Where is the output of my simulations?
The directory where the output files are written to is specified on the first line of the batch generating files located in the **$LSNM/code** directory. For example, if you use **mkbatchb_au** to generate your batch script, the output files will be written to the directory **$LSNM/batchb_output**. Please note that you can easily change this parameter by editing the file **$LSNM/code/mkbachb_au.in**. Please also note that there will be subdirectories created under **$LSNM/batchb_output** (or a directory name of your choice) that organize the output files by subject and trial number.

<a name="regions"></a>
### How do I add/remove brain regions from my neural network?
The brain regions that are part of a neural network are defined in the input files with extension **.s** located in the **$LSNM** directory. For example, in the visual model you will see file names such as **pethi1.s**, **pethi2.s**, and **pethi3.s**. In the auditory model you can see that file names such as **auseq1.s**, **auseq2.s**, and **auseq3.s**. It is in those files that the modules of the neural network are defined. You can go ahead and directly edit those files to make modifications. Please refer to section [[Setting up a network]] for a detailed explanation of the parameters of a neural network module. Please note that if you add or remove brain regions from your model you will need to make adjustment to the **.in** files used to make batch scripts. For example, if you are using **mkbatchb** in the visual model to make you batch scripts, you will need to edit the fourth line in **mkbatchb.in** located in **$LSNM/code** to reflect the new number of brain modules.

<a name="mac"></a>
### Can I run the simulations on my Mac?
The code has been modified to be compatible with the Unix used by Mac OS. So, yes, you can go ahead and rebuild the object files and executables by using the makefiles provided.

<a name="unabletofind"></a>
### Why is the batch script unable to find input files it needs to run a simulation?
You might have forgotten to initialize the environment variable **$LSNM**, which tells LSNM where in your home directory the software is located. Please find a detailed explanation of how to set up the environment variable **$LSNM** in [[Setting up]].

<a name="pc"></a>
### Can I run the simulations on my PC?
You can certainly try it, if you are able to find an adequate Unix/Linux emulator and the corresponding GNU CC compiler for the PC. So far, we have not tried to rebuild the LSNM source code on a PC.

<a name="matches"></a>
### I have successfully performed a delayed match-to-sample simulation using LSNM and I am able to see the raw output files; however, I don't see a file anywhere that indicates the number of matches or mismatches found. Why is this?
We have not written code to determine the number of matches or mismatches found at the end of a batch of trials. However, there is a matlab script, **decision.m**, located in the directory **$LSNM/auditory/code/postprocessing**, that counts the number of neurons in a given area that fire above a predetermined threshold during the response phase of a single trial. 

<a name="petbold"></a>
### How can I convert the raw output files into simulated PET or fMRI BOLD signal?
Look in the directory **$LSNM/visual/code/postprocessing** (for the visual model) or **$LSNM/auditory/code/postprocessing** (for the auditory model), where you will find a number of matlab scripts that convert the simulated neural responses found in the output files into PET or fMRI BOLD signal.

<a name="matlab"></a>
### Do I need to have Matlab to run the simulations?
No, you only need to have access to the **GNU CC** compiler, that comes with any standard distribution of Unix/Linux. However, you do need to have Matlab in order to convert output files into simulated neuroimaging output and to plot output files.

<a name="new"></a>
### Can I build my own neural network models using LSNM?
Yes. Even though two models are provided in the repository, auditory and visual models, you can create a new model from scratch or modify the existing ones by using the source code and makefiles provided in **$LSNM/auditory/code** and **$LSNM/visual/code**.