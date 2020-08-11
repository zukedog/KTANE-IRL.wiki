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
This sends a debug message to the control module with the message `message`.
### debugln()
```c++
void debugln(String message);
```
This sends a debug message to the control module with the message `message` followed by a newline (`\n`) character.

## Get Functions
### gameMode()
Used to determine if the module is in 'game mode' or 'config mode'.
```c++
bool gameMode();
```
Returns `true` if the bomb is in 'game mode' and `false` if the bomb is in 'config mode'.


### configMode()
Also used to determine if the module is in 'game mode' or 'config mode'.
```c++
bool configMode();
```
Returns `!gameMode()`.
Returns `false` if the bomb is in 'game mode' and `true` if the bomb is in 'config mode'.


### armed()
Used to determine if the module has been disarmed. This is to ONLY be used in 'game mode'.
```c++
bool armed();
```
Returns `true` if the module is armed or `false` if the module has been disarmed. Should only be used in 'game mode'. If used in config mode may cause undefined behavior.



### configValid()
Used to determine if the library has the config set to valid. Your own code should be processing this and setting the value of this value by using the `setValidConfig()` option.

```c++
bool configValid();
```
Returns `true` if the module has a valid config set or `false` if it has an invalid config set.


### batteries()
Used to determine the number of batteries on the bomb.
```c++
int batteries();
```
Returns the number of batteries the control module has said the bomb has.


### port()
Used to determine if the bomb has any ports.
The vanilla game only cares about one type of port. This function therefore only returns if the bomb has a 'Parallel Port'.

```c++
bool port();
```
Returns `true` if there is a 'Parallel Port' or `false` if there is not.

#### Unused function
This function is for future proofing the communication protocol. It currently returns the same as `port()` even when other numbers are input. If you do wish to use this to future-proof your code use `port(1)` for 'Parallel Port'. (It would use the index of the port from the manual).
```c++
bool port(int index);
```
Runs `bool port()`



### serialOdd()
Used to determine if the last digit of the serial number is odd.
```c++
bool serialOdd();
```
Returns `true` if the last digit of the serial number is odd and `false` if the last digit of the serial number is even.


### serialEven()
Used to determine if the last digit of the serial number is even.
```c++
bool serialEven();
```
Returns `!serialOdd`. Returns `true` if the last digit of the serial number is even and `false` if the last digit of the serial number is odd.

### indicator()
Used to determine if a specific indicator is lit on the bomb.
> From version 0.2.0 there are `#define`s for the indicators to enable easier to read and write code.

|Index|Indicator|Definition|
|-----|---------|----------|
|`0`|SND|`KTANE_INDICATOR_SND`|
|`1`|CLR|`KTANE_INDICATOR_CLR`|
|`2`|CAR|`KTANE_INDICATOR_CAR`|
|`3`|IND|`KTANE_INDICATOR_IND`|
|`4`|FRQ|`KTANE_INDICATOR_FRQ`|
|`5`|SIG|`KTANE_INDICATOR_SIG`|
|`6`|NSA|`KTANE_INDICATOR_NSA`|
|`7`|MSA|`KTANE_INDICATOR_MSA`|
|`8`|TRN|`KTANE_INDICATOR_TRN`|
|`9`|BOB|`KTANE_INDICATOR_BOB`|
|`10`|FRK|`KTANE_INDICATOR_FRK`|

```c++
bool indicator(int);
```
Returns `true` if the indicator is lit and on the bomb and `false` otherwise.

### timeTillDetonation()
Used to determine the amount of time left on the timer.
```c++
unsigned long timeTillDetonation();
```
Returns the number of milliseconds before the bomb explodes as an `unsigned long`.

## Set Functions
### disarm()
```c++
void disarm();
```
### strike()
```c++
void strike();
```
```c++
void strike(int count);
```
### setValidConfig()
```c++
void setValidConfig(bool validity);
```
### setFullConfig()
```c++
void setFullConfig(String config);
```
Where `config` is a `String` preferably a JSON object describing the state of the module.

## Callback Functions
### onArm()
```c++
void strike();
```
### onReset()
### onExplode()
### onWin()