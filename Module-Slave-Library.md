# Library Summary
This library is used to allow each module (except the timer) to communicate as an i2c slave to the master (the timer/control module). It handles this communication as well as being a basic state machine and data storage to store the information that the control module needs read or write privileges for.
# Installing and instantiating the library
You need to have the library in your library folder and include it in your sketch.
```c++
#include <KTANE_Module.h>
```
You also need to instantiate the library (Subject to change in future)
```c++
KTANE_Module KTANE = KTANE_Module(); // this will instantiate the library as KTANE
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
void debug(String message);
```
This sends a debug message to the master module with the message `message`.
### debugln()
```c++
void debugln(String message);
```
This sends a debug message to the master module with the message `message` followed by a newline (`\n`) character.

## Get Functions
### gameMode()
```c++
bool gameMode();
```
Returns `true` if the bomb is in 'game mode' and `false` if the bomb is in 'config mode'.
### configMode()
```c++
bool configMode();
```
Returns `!gameMode()`.
Returns `false` if the bomb is in 'game mode' and `true` if the bomb is in 'config mode'.
### armed()
Returns `true` if the module is armed or `false` if the module has been disarmed. Should only be used in 'game mode'. If used in config mode may cause undefined behavior.
### configValid()
### batteries()
### port()
### serialOdd()
### serialEven()
### indicator()
`bool indicator(int);`
### timeTillDetonation()
`unsigned long timeTillDetonation();`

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