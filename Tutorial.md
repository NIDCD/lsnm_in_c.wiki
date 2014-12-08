You can download the repository by clicking on the button ***Download ZIP** on the right sidebar or you can "clone" the repository by using you local version of git or github. If you download the ZIP file, you will have an isolated copy of the software and any changes you make to it will not be incorporating into the repository. If you clone the repository you will be able to "push" changes or updates to the repository.

### How to grab a copy of the LSNM repository using linux git

The following command downloads a ccopy of the LSNM repository to your local system (a.k.a "cloning a repository"):

    $ git clone https://github.com/NIDCD/lsnm.git

Please note that there will be a directory called "lsnm" downloaded locally so any other directory named "lsnm" might be overwritten!

### How to retrieve new work done by other people from the repository:

    $ cd lsnm
    $ git fetch origin

### How to combine or "merge" changes made by other people to the repo wih your own changes

    $ git merge origin

### How to do "fetch" and "merge" at the same time

    $ git pull origin master

### How to inporate changes you made locally to the LSNM github repository

You have to use "pull-then-push" approach, which means you have to pull changes from the repository in order to merge them with you local changes and then push the changes back to the repository (don't forget to commit your local changes first!):

    $ git pull origin master
    $ git push origin master


