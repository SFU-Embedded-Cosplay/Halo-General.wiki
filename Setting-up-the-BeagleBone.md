# Setting up the BeagleBone

This page will describe the procedure for running the application on the beaglebone black. The BeagleBone must be running Debian (version?). You need to be able to ssh into the BeagleBone Black to run this app. (TODO: add a description how)

## Downloading the app

First ssh into the beaglebone as the root user using the beaglebones static ip, for example:

    $ ssh root@192.168.7.2 

Connect the beaglebone to the internet via ethernet or wifi. To download the application you must install git onto the beaglebone, if it isn't already installed run

    # apt-get install git

to install git. Now download the repository with

    # git clone --recursive https://github.com/HamiltonChris/halo-project.wiki.git

in the home directory.