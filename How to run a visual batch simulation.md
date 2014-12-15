Written by Brent Warner, Summer 2003
(Updated by Antonio Ulloa, October 2014)

### Making the necessary programs

Each batch job runs a number of the same programs which must be made so that
they exist in your _bin_ directory. 

In the directory _code_, type the following:

    //$ make altgenw
    $ make altgenw_L
    $ make crossws
    $ make crosswt_i
    $ make genw
    $ make mkattn
    $ make mkinput

In the directory _code/netgen_, type the following:

    $ make netgenC
    $ make netgenC_L

In the directory _code/sim_, type the following:

    $ make sim1

Note that there are other programs (_*.cc_ files) that exist in these
directories.  These are others will be made when they are necessary.

### Running a simulation

The simulations are all run in a batch format, meaning that several simulations
are run using varying parameters to represent multiple subjects, inputs,
attention levels, region connections, etc.  The batches that I have used are:

* mkbatchr.cc -- Right hemisphere only.  Can alter attention level and one
        region-region connection (usually STG->FS, but can be changed in
        genw.in)
        Uses pethir.rs for sequence file

* mkbatchw.cc -- Both R and L hemispheres.  R receives form input, L receives
        noise.  Can alter attention levels and one region-region connection as
        in above.
        Uses pethi.rsn for sequence file (currently)

* mkbatchb.cc -- Same as mkbatchw, except now allows user to change
        connection strengths for multiple region-region connections in RIGHT
        HEMISPHERE ONLY.  Additionally, cross-hemisphere connections are
        regenerated for each trial.
        Uses pethi1.rsb, pethi2.rsb,... for sequence files (number corresponds
        to total number of trials)

* mkbatchrlcomb.cc -- Essentially like mkbatchb, except the left and right
        hemispheres have been combined into one large hemisphere with half
        specific neurons (old right) that are task-dedicated and half 
        non-specific neurons (old left) that are "distracted".  The only real
        difference from mkbatchb is that now any alterations of connection
        strength in the specific (right) are mirrored in the non-specific
        (left).  Before, the left hemisphere connections remained constant.
        Uses same sequence files as mkbatchb.

Each of these has a _*.in_ file to go along with it.  Before running one, check
_*.in_ file and set the desired values.  This file will specify many parameters,
which are explained in the actual file.  Also, you should change the sequence
file(s) that particular batch uses to reflect the organization of inputs you
want.

### How to actually run a simulation (using mkbatchb_au as an example)

Go the the _/code_ directory and use the following command sequence.

    $ make mkbatchb        # makes the executable in the /bin
    $ cd ..
    $ ./bin/mkbatchb       # runs the executable to produce the batchfile,
    $ ./batchb             # runs the batch

All of the output files from the batch will be placed in the directory
specified in line 1 of the corresponding _*.in_ file.

### Some other useful programs

**C++ Programs**:
The ''mkbatchb'' and ''mkbatchrlc'' versions have a sequence file for each trial
that is done. Thus, the output files are split up trial-by-trial.  Since it
is useful to see all of the trials at once when analyzing the data, there is a
program that combines them called ''mkcatout.cc''. mkcatout is run similarly to the batch jobs.  Go to its _*.in_ file, change the necessary parameters outlined there (make sure the output directory is set)
and use the following sequence of commands while in _/code_:

    $ make mkcatout
    $ ../bin/mkcatout
    $ catout

Depending on the number of subjects/attention level/trials, this program can
take quite awhile.  It traverses all of the output directories, unzips the
files, concatenates them for a subject/attn level, places the new files in the
attention level directory (/b30 for example), and then rezips everything.

**Matlab programs**:
There are several useful matlab programs for visualizing output. Make sure this is
added to you matlab path (or copy them over to your directory and add that
path).  Note that each of these programs only work on the files in the
current directory.

  * loadmovieB -- creates a movie of the output.  Left hemisphere
        regions are on the top row, right on the bottom.  The order in both
        from left to right is:  LGN, V1, V4, IT, FS, D1, D2, FR
        
  * plotvisual -- plots the electrical activity for the right hemisphere.
        pre-IT units are on figure 1, IT-PFC are on figure 2.

  * plotvis_rl -- plots the homologous left and right hemisphere regions on
        top of each other on the same plot to represent a combined hemisphere.
        Used with mkbatchrlc.cc