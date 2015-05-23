# Setting up the Google Glass

There are actually 2(3) apps for the Glass in the repository:
* The main application(SuitController)
* A helper app which exist solely to pair the Glass to an un-known BeagleBone, because there's no interface to do it.(BeagleBoneConnectionApplication)
* (Optionally) A simple Android test app that currently only sends the alarm messages on demand, but could be expanded to include other data types.(AndroidTestApp)

## Setting the system up - assume a factory reset Glass

* Copy the suitConfig file into the pictures directory on the Glass. This contains all of the user configurable data organised as a simple 1 level JSON file. Currently only the "beagleBoneIdentifier" key is read. This is the Bluetooth name of the device to connect to.
* Run the "Pair" application. This will attempt to connect to the BeagleBone specified above. This will cause a prompt to pop up that can be accepted by tapping on the side of the Glass. This only ever needs to be done once.
* Start up the main app by saying:"Ok Glass" -> "Control Suit".
* The menu options are selected by moving the head left and right to highlight the necessary one and winking. The blink has to be a very peculiar and deliberate one that can't be done by accident. It might need to be calibrated for the user by going to the Glass settings - > wink detection.
* Warning sounds play when a warning message is received, but they are only for the top category of warning(i.e. battery low, not 2AH battery low) due to the difficulty of finding distinct "Halo-y" sounds for all of them. So once a warning is received, the exact type should be ascertained on the phone.