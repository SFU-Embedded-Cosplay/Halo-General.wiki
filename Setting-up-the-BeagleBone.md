# Setting up the BeagleBone

## Windows installation

For anyone interested in working on the beaglebone in a windows environment I found https://www.youtube.com/watch?t=165&v=fzRVVtGNfj8 was very informative and easy to follow.

This page will describe the procedure for running the application on the BeagleBone black. The BeagleBone must be running Debian (version?). You must have either have a serial connection to or an SSH connection with the BeagleBone Black to install this application.

## Downloading the app

First ssh into the beaglebone as the root user using the beaglebones static ip, for example:

    $ ssh root@192.168.7.2 

Connect the beaglebone to the internet via ethernet or wifi. To download the application you must install git onto the beaglebone, if it isn't already installed run

    # apt-get install git

to install git. Now download the repository with

    # git clone --recursive https://github.com/SFU-Embedded-Cosplay/Halo-Suit-BeagleBone.git

in the home directory. Next go into the halo-project/beaglebone directory and run make install to install all dependencies.
 
    # cd Halo-Suit-BeagleBone
    # sudo make install

Next run make enable to start the suitcontroller executable when the beaglebone starts up.

    # make enable

Finally you can reboot the board and suitcontroller will launch on start up. 

    # reboot

If you want to turn off the service you can run make disable to turn off the service.

    # make disable

