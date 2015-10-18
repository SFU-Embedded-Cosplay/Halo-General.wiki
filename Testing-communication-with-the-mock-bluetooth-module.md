Since there isn't always a bluetooth device to use to communicate there is a submodule that instead uses tcp sockets. This module can substitute the regular beagleblue module by defining the MOCK_BLUETOOTH variable at compile time. 

The module can be test using a test program that can be compiled with the command:
```
$make testMockBluetooth
```
After compiling you can run ```test__mock_bluetooth``` to test the module. The server can be tested using netcat and the port number specified in ```mockbluetooth.c```. For example:
```
$nc 127.0.0.1 49153
hello
```
will print hello to the terminal running the ```test__mockBluetooth``` program.       