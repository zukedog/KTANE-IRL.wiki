## Status Packet
The KTANE_I2C_Communication_Protocol is based on i2c. In i2c the master module initiates all communications therefore in the KTANE_I2C_Communication_Protocol the timer continuously polls the other modules to determine the game state. This is done by asking for a status packet which contains information on the state of the module and if there is more information that needs to be polled for. If the module has debugInfo/ErrorMessages/NewConfigurationSettings/UnkownStrikes the master will poll for more information.
|Bit|Name|Description|
|---|---|---|
|`10000000`|GameMode|If `True` bomb is in gameMode. If `False` bomb is in configMode|
|`01000000`|ValidConfig/Armed|If game mode is true this bit is used for determining if the module is armed or disarmed, if game mode is false this bit is used to determine if the configuration on the module is valid for the game to begin.|
|`00100000`|NewFullConfig|If this bit is `True` the config of the module has changed. The master can poll for exact details|
|`00010000`|NewErrorMessage|If this bit is `True` there is an error message on the module that needs to be received|
|`00001000`|NewDebugMessage|IF this bit is `True` there is a debug message on the module that needs to be received|
|`00000100`|HasStrike|If this bit is `True` there is one or more strikes that haven't been received on the bomb|
|`00000010`|WantGameState|If this bit is `True` the module wants to know about timings or other edge-work information
|`00000001`|?????|Not used
# Communicating with the modules
Every communication with the modules begins with a single byte that is used to determine what the communication is about. The communications are are split into 3 categories:
* Requests for module info (The module responds with information about itself)
* Commands (The module does an action on receiveing these signals. No additional data is requested from the module)
* More data on way (The master module is about to send more data that should not be interpreted differently)
## Requests for module info
Requests for module info will be followed by a i2c request data so the module can respond with the correct amount of data. There are 2 types of module data:
* Fixed Length
* Dynamic Length

For fixed length data the master module is able to request the correct amount of data immediately. For dynamic length data the master module first requests a single byte to determine the length of the data and then requests the number of bytes in the message received to get the actual data.
|Description|Sent Value|Module Data Size|Module|
|---|---|---|---|
|Want Status|`0`|Single Byte|Status Packet (See Above)|
|Want Full Configuration|`1`|Dynamic|JSON formatted string containing info about the current configuration of the module|
|Want Error|`2`|Dynamic|Error message as String|
|Want Debug|`3`|Dynamic|Debug message as String|
|Want Strikes|`4`|Single Byte|Number of strikes as Byte|
|Want Name|`5`|Dynamic|Name as String|
|Want Version|`6`|3 Bytes|SemVer Version Number as 3 Bytes|

## Commands
Commands are single transmissions sent to the module. The module does not need to respond but is expected to react to these commands.
|Description|Sent Value|Module Reaction|
|---|---|---|
|Arm|`20`|Module will arm. If the module fails to arm it should log an error|
|Reset|`21`|Module should reset. This means it should be the same as a module only just powered on|
|Explode|`22`|If module has functionality that should be enabled on exploding of the game it should occur after receiving this message|
|Win|`23`|If module has functionality that should be enabled on the game is won it should occur after receiving this message|

## More Data Coming (NOT IMPLEMENTED)
|Description|Sent Value|
|---|---|
|Game State Incoming|`30`|
|Data Preferences in Next Byte|`32`|
