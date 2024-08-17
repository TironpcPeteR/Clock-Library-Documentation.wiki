# CLOCK LIBRARY DOCUMENTATION

THIS PAGE COVERS EVERY CLOCK LIBRARY FUNCTION, VARIABLE AND EVERYTHING IN BETWEEN.

--------------------------------------
## Clock Library Functions


> # WorldInfoOnDate() Function
Parameters: (Seconds: number?, DateTimeInstance: DateTime?)

Returns a WorldInfo Table based on a TimeStamp with the given Seconds or DateTime Instance, that uses the DateTime Library / Instance from _ROBLOX_.

Returns: (WorldInfo)

> # WorldInfoNow() Function
Parameters: none

Returns a WorldInfo Table with a TimeStamp based on when this Function was executed in real-time, that uses the DateTime Library / Instance from _ROBLOX_.

Returns: (WorldInfo)


# Clock Library Variables

> # WorldInfo
Type: {}

Stores: 
```
 {
 Year: number,
 Month: number,
 Day: number,
 Hour: number,
 Minute: number,
 Second: number,
 Millisecond: number,
	
 FormatDateTime: (Format: string, Locale: string) -> (string) -->> Formats DateTime and returns a string, 
}
```

This Variable is a Stamp that stores Real-World Info, it's Info is based on the amount of Seconds given to it.
EXAMPLE CODE:

```
local ClockLibrary = require(...)

local WorldInfoNow = ClockLibrary.WorldInfoNow()

print(WorldInfoNow) -->> Would print the EXACT Time and Date that this Function was executed at in real-time.
```

# > -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- <


# CLOCK INSTANCE DOCUMENTATION

THIS PAGE COVERS EVERY CLOCK INSTANCE FUNCTION, VARIABLE AND EVERYTHING IN BETWEEN.

