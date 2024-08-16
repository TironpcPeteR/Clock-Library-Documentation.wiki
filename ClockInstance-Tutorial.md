# BEGINNER TAB
# _In this Tab we will go over how to make, run, pause and resume a ClockInstance._

# ----------------------------------------
## Making a Clock Instance.
### Require the Clock Library Module by inserting it anywhere you want but preferrably in  `ReplicatedStorage` or  `ServerScriptService`

Get the Clock Library Module here: https://create.roblox.com/store/asset/18958240045/Clock-Library

## ------------------------------------------------------------------

### Use the .CreateClock() Function and Create a new Clock.


# CreateClock Function()
### Parameters: (ClockInstanceID: any, ClockParams: ClockParams?)
### Optional Parameters: ClockParams (Table | {})

ClockInstanceID is the unique identifier to each and every single ClockInstance!
This Function returns a new Clock Instance, that has multiple Functions but the main ones that we will use in this Tutorial is:

## Start Function()
## SetDuration Function()
## Pause Function()
## Resume Function()

# -----------------------------------------

# Start Function()

Starts Clock Instance's Timer, needs to have a Duration set by the SetDuration() Function.

# SetDuration Function()

Sets Clock Instance's Timer Duration.

# Pause Function()

Pauses Clock Instance's Timer.

# Resume Function()

Resumes a Paused Clock Instance's Timer.

# EXAMPLE CODE:

```
local ClockLibrary = require(...)

local ClockInstance = ClockLibrary.CreateClock("ID") -->> Creates a ClockInstance without any ClockParams.

ClockInstance:SetDuration(5) -->> Sets Timer Duration
ClockInstance:Start() -->> Starts Timer.

task.wait(2.5)

ClockInstance:Pause() -->> Pauses Timer at approximately 2.5 seconds.

task.wait(1)

ClockInstance:Resume() -->> Resumes Timer.
```

## Example Code above is how a simple Timer would work, without any added `Functionalities`.

# ----------------------------------------------------------------------------------------------------
# ADVANCED TAB
# _In this Tab we will go over all the ClockInstance's Connections to add Functionalities to your ClockInstances, explain every Parameter of a ClockParams and discover more Functions of a ClockInstance._


## Clock Params:

### A ClockParams is a Table {} full of Settings to customize a ClockInstance, if any Settings have a Value of `nil` then they will be set as their
### `Default` Value.

## ----------------------------------

## ClockParams Settings:



### FormatTime: boolean?
Formats the ClockInstance's Timer in Hours, Minutes and Seconds using the `GetTimeLeft()` Function.

`Default Value: false`


### DestroyOnFinish: boolean?
If true destroys the ClockInstance when its Timer reaches 0 seconds.

`Default Value: false`


### Interval: number?
Determines how fast in seconds the `OnInterval` Connection fires.
To change this Value use the Function: `SetInterval(Interval: number)`

`Default Value: 0`


### Sound: Sound?
Sound that plays for all Players every 1 second(s) of a ClockInstance's Timer.

`Default Value: nil`


### UIText: TextLabel?
TextLabel that will show the Time Left on a ClockInstance's Timer, Text shown on it will be determined by the returned Value of the `GetTimeLeft()` Function.

`Default Value: nil`


### Mode: DefaultMode? | FunctionableMode? | GarbageMode?
Determines what Mode a ClockInstance runs on.

`Default Value: DefaultMode`


### CLockParams Modes


`Default Mode: Does nothing`

Parameters: Mode = "Default"


`Functionable Mode: Executes a Function when a ClockInstance's Timer reaches 0 seconds / Finishes`

Parameters: Mode = "Functionable", Function = thread / (any?) -> (any?), DelayTime: number? -->> Time to wait until Function is executed.


`Garbage Mode: Destroys the given GarbageInstance when a ClockInstance's Timer reaches 0 seconds / Finishes`

Parameters: Mode = "Functionable", GarbageInstance: Instance, DelayTime: number? -->> Time to wait until GarbageInstance is Destroyed.

## -----------------------

`A ClockParams variable is very helpful to customize your ClockInstance and make it unique to other ClockInstances while also adding extra Functionalities! `



## ClockInstance Connections:

`A ClockInstance Connection is a helpful Tool to know when something has happened within a ClockInstance each Connection has these 2 Functions: `

# Connect() Function

Parameters: (Function: thread | () -> ())

Connects the given Function to the Connection, when the Connection is fired the given Function executes, also returns a DisconnectSignal!
A Disconnect Signal is a Table with a Function called: `Disconnect`, that disconnects the now connected Function from the Connection.

(Acts like a RBXScriptConnection)

Returns: (DisconnectSignal: {Disconnect: thread | () -> ()})

# Wait() Function
Parameters: none


# Connections:

### On Elapse
Fires 2 times per `Frame` that a ClockInstance's Timer is running.

### On Finish
Fires when a Clock Instance's Timer reaches 0 seconds / Finishes.

### On Interval
Fires every X amount of Seconds determined by a ClockInstance's Interval value set by the `SetInterval()` Function

### On Resume
Fires when a ClockInstance is resumed using the `Resume()` Function.

### On Restart
Fires when a ClockInstance is restarted using the `Restart()` Function.

### On Pause
Fires when a ClockInstance is paused using the `Pause()` Function.


# EXAMPLE CODE:

```
local ClockLibrary = require(...)

local ClockInstance = ClockLibrary.CreateClock("ID") -->> Creates a ClockInstance without any ClockParams.

ClockInstance:SetDuration(5) -->> Sets Timer Duration
ClockInstance:SetInterval(0.1) -->> Sets Interval.

ClockInstance:Start() -->> Starts Timer.


ClockInstance.OnElapse:Connect(function()
    -- Would execute this code 2 times per frame that the ClockInstance's Timer is running.
end)


ClockInstance.OnInterval:Connect(function()
     -- Would execute this code every 0.1 seconds since we set it above using the `SetInterval()` Function
end)


ClockInstance.OnResume:Connect(function()
    -- Would execute this code when resumed.
end)


ClockInstance.OnPause:Connect(function()
    -- Would execute this code when Paused.
end)


ClockInstance.OnRestart:Connect(function()
    -- Would execute this code when Restarted ClockInstance.
end)


ClockInstance:Pause() -->> Pauses ClockInstance.

ClockInstance:Resume() -->> Resumes ClockInstance.

ClockInstance:Restart() -->> Restarts ClockInstance, starting it again with the same StartTime (5 in this case because of SetDuration(5))


ClockInstance.OnFinish:Wait() -->> When the ClockInstance's Timer reaches 0, stops yielding script and prints "Timer ended!"
print("Timer ended!")
```

## Restart() Function
Restarts ClockInstance's Timer back to it's StartTime set by the `SetDuration()` Function, and starts it.

## Reset() Function
Resets ClockInstance's Timer back to it's StartTime set by the `SetDuration()` Function and stops the ClockInstance's Timer.

# Info Functions:
These Functions are used to gather Info about the ClockInstance.

## GetClockStatus() Function
Gets and returns a Clock Status

Returns: (ClockStatus: string)


## A ClockStatus is one of 4 strings:

### Paused: When the ClockInstance is Paused

### Running: When the ClockInstance is running its Timer.

### Finished: When the ClockInstance has Finished its Timer / it's Timer has reached 0 seconds.

### Sleeping: When the ClockInstance has yet to be started for the first Time. (DEFAULT CLOCK STATUS)

## GetClockInfo() Function
Gets and returns a Clock Info Table.

Returns: (ClockInfo: {TimeLeft: number, CurrentTime: number, ClockStatus: ClockStatus})

A Clock Info is a table of 3 Variables:

### TimeLeft: Time Left on the ClockInstance's Timer

### CurrentTime: The Time the ClockInstance's Timer is currently at.

### ClockStatus: ClockInstance's Clock Status

## GetTimeLeft() Function
Gets and returns the Time needed for the Clock to finish.
Return values are different if a ClockInstance's ClockParams setting: `FormatTime` is true.
If true will return a string.

Returns: (number | string)

## IsRunning() Function
Returns a boolean (true or false), that indicates if a ClockInstance's Clock Status is "Running" or if the ClockInstance's Time is above 0, indicating that it is still running.

Returns: (boolean)


# Other Functions:
Functions that are used for other things that aren't very useful in most scenarios.

## DestroyClock() Function
Destroys ClockInstance.

## ResetClockTime() Function
Resets the ClockInstance's Time back to the StartTime set by `SetDuration()` and does not stop the ClockInstance's Timer.

## IncrementTime() Function
Adds or decreases the ClockInstace's Time via the given Time Parameter in seconds.
If the given Time is a negative number then Time will be decreased, if positive it will be increased.

Parameters: (Time: number)

Thats the Tutorial for the ClockInstance done.

Thanks for the read!