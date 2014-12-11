How to tar and zip a directory prior to copying or transferring:

    $ tar -cvzf file_name.tar.gz directory_name

How to unpack and unzip a tar.gz file:

    $ tar -xzvf file_name.tar.gz

How to download a file from Helix:

    $ scp username@helix.nih.gov:/home/username/myfile .

How to upload a local file to Helix:

    $ scp mylocalfile username@helix.nih.gov:/home/username

How to run Matlab remotely: You need to tunnel the X-windows connection through the SSH connection as follows:
    $ ssh -X username@helix.nih.gov

After pressing <Enter>, you will have to provide your Helix password, after which the Matlab window will be displayed on your local terminal.