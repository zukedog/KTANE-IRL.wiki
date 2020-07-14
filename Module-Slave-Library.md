# Library Summary
This library is used to allow each module (except the timer) to communicate as an i2c slave to the master (the timer module). It handles this communication as well as being a basic state machine and data storage to store the information that the master module needs read or write privileges for.
# Installing and instantiating the library
You need to either have the library in your library folder or in the same folder as your Arduino sketch and include it in your sketch.
```c++
#include "KTANE_Slave.h"
```
You also need to instantiate the library (Subject to change in future)
```c++
KTANE_Slave KTANE = KTANE_Slave(); // this will instantiate the library as KTANE
```

# Public Functions
You can use these functions after instantiating by prefacing them with the variable you instantiating eg. for instatiated library `KTANE` and function `begin()`.
```c++
KTANE.begin();
```

## begin()
This function is required to use this library properly. This function starts the communication over i2c and can give the module a name and version number.

```c++
void begin(String moduleName, byte versionMajor, byte versionMinor, byte versionPatch);
void begin(String moduleName, byte versionMajor);
void begin(String moduleName);
void begin();
```
`String moduleName` is a String with the name of the module
The version number of the module is represented as `versionMajor.versionMinor.versionPatch`. This follows the guidelines set by [semver](https://semver.org/).

## Debug Functions()
### debug()
```c++
void debug()
```
### debugln()

## Get Functions
### gameMode()
### configMode()
### armed()
### configValid()
### batteries()
### port()
### serialOdd()

## Set Functions
### disarm()
### strike()
### SetValidConfig()
### setFullConfig()

## Callback Functions
### onArm()
### onReset()
### onExplode()
### onWin()