# Setting up the BeagleBone

This page will describe the procedure for running the application on the beaglebone black. The BeagleBone must be running Debian (version?). You need to be able to ssh into the BeagleBone Black to run this app. (TODO: add a description how). EDIT - Actually, the serial connection works perfectly well for this purpose.

## Downloading the app

First ssh into the beaglebone as the root user using the beaglebones static ip, for example:

    $ ssh root@192.168.7.2 

Connect the beaglebone to the internet via ethernet or wifi. To download the application you must install git onto the beaglebone, if it isn't already installed run

    # apt-get install git

to install git. Now download the repository with

    # git clone --recursive https://github.com/HamiltonChris/halo-project.git

in the home directory. Next go into the halo-project/beaglebone directory and run make install to install all dependencies.
 
    # cd halo-project/beaglbone
    # make install

Next run make enable to start the suitcontroller executable when the beaglebone starts up.

    # make enable

Finally you can reboot the board and suitcontroller will launch on start up. 

    # reboot

If you want to turn off the service you can run make disable to turn off the service.

    # make disable

