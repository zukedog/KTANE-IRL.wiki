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
You can use these functions after instantiating by prefacing them with the variable you instantiating eg. ```c++
KTANE.begin();```
```c++
begin(String moduleName, byte versionBreaking, byte versionFeature, byte versionBugfix);
begin(String moduleName, byte versionBreaking);
begin(String moduleName);
begin();
```