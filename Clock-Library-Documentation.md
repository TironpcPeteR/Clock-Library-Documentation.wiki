# CLOCK LIBRARY DOCUMENTATION

THIS PAGE COVERS EVERY CLOCK LIBRARY FUNCTION, VARIABLE AND EVERYTHING IN BETWEEN.

## --------------------------------------
# Clock Library Functions

> # CreateClock(ID: any, ClockParams: ClockParams?)
Creates a new `ClockInstance` Object / Class.
Given ID Parameter is the unique identifier of the created `ClockInstance`, and the `ClockParams` Parameter is optional.

Returns: (ClockInstance)

> # WorldInfoOnDate(Seconds: number?, DateTimeInstance: DateTime?) 

Returns a WorldInfo Table based on a Unix TimeStamp with the given Seconds or DateTime Instance, that uses the DateTime Library / Instance from _ROBLOX_.

Returns: (WorldInfo)

> # WorldInfoNow()
Parameters: none

Returns a WorldInfo Table with a Unix TimeStamp based on when this Function was executed in real-time, that uses the DateTime Library / Instance from _ROBLOX_.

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

## --------------------------------------
# Clock Instance Functions

> # SetSpeed(Speed: number) 
Sets Speed of a ClockInstance.

> # SetDuration(Duration: number)
Sets Duration of a ClockInstance's Timer.

> # SetStint(Stint: number)
Set Stint value will define how fast the `OnStint` connection will fire.

> # IncrementTime(Time: number)
Increases Time on a ClockInstance's Timer.

> # DecreaseTime(Time: number)
Decreases Time on a ClockInstance's Timer.

> # ResetClockTime()
Resets a ClockInstance's Timer and does NOT stop it.

> # ReverseClock()
Reverses Clock by making it's Timer go from the default, StartTime (Duration set by `SetDuration()` -> 0 to:

0 -> StartTime, if Clock is already reversed when executing this function it will revert back to the default: StartTime -> 0.

> # Start()
Starts a ClockInstance's Timer.

> # PauseOn(Seconds: number, ResumeAfter: number?)
Pauses after given amount of Seconds, can also resume after X amount of Seconds after pausing if given `ResumeAfter` Parameter.

> # ResumeOn(Seconds: number, PauseAfter: number?)
Resumes after given amount of Seconds, can also pause after X amount of Seconds after pausing if given `PauseAfter` Parameter.

> # Reset()
Resets a ClockInstance's Timer and stops it.

> # Pause()
Pauses a ClockInstance's Timer.

> # Resume()
Resumes a ClockInstance's Timer, if it is paused.

> # Restart(NewDuration: number?)
Restarts a ClockInstance's Timer, can also set a new Duration value if given `NewDuration` Parameter.

> # TakeSnapshot()
Takes Snapshot of current ClockInstance.

> # SetSnapshot()
Sets current ClockInstance to a previously snapshotted ClockInstance, also returns newly set ClockInstance so you can re-set your ClockInstance variable inside your code.

> # PerpetuallySnapshot(SnapshotDelayTime: number?, PlaySnapshotSound: boolean?)
Takes Snapshots perpetually until you stop it using `StopPerpetualSnapshot()` 
you can change how slow Snapshots are taken with the `SnapshotDelayTime` Parameter, by default the DelayTime is 0 meaning it Snapshots are taken very fast, and multiple times per second.

You can also make it so the `Snapshot Sound` does not play using the `PlaySnapshotSound` Parameter, both these Parameters are optional but if you wish to use their default value just input nil, or nothing at all.

> # StopPerpetualSnapshot()
Stops Perpetual Snapshotting.

> # IsRunning()
Returns a boolean that if true, means that a ClockInstance's Timer is running, if false means its not running.

Returns: (boolean)

> # IsReversed()
Returns boolean that if true means the ClockInstance's Timer is reversed, if false means it's not reversed.

Returns: (boolean)

> # GetTimeLeft()
Gets and returns Time Left (in seconds) for a ClockInstance's Timer to finish.
If `FormatTime` variable inside the ClockInstance's `ClockParams` is true then,
it will return a formatted string in Hours, Minutes and Seconds.

Returns: (number | string)

> # GetRunningTime()
Gets ands returns the ClockInstance's Running Time variable `ClockInstance.RunningTime` which is the current Time within a ClockInstance's Timer.

Returns: (number)

> # GetTimeLeftAsPercentage(String: boolean?)
Returns Time Left as a percentage, with 0 meaning the ClockInstance hasn't even started its Timer and 100 meaning that
the ClockInstance has finished it's Timer.

Can return a string like this: `Num%`, percentage number and then _%_, if String Parameter is given and is true.

Returns: (number | string)

> # GetClockStatus()
Returns the ClockInstance's ClockStatus.

Returns: (ClockStatus: string)

> # GetClockInfo()
Returns ClockInfo about the ClockInstance, ClockInfo stores:

`TimeLeft, CurrentTime, ClockStatus`.

Returns: (ClockInfo: {})

> # DestroyClock()
Destroys ClockInstance.

## --------------------------------------
# Clock Instance Variables

These Variables can be accessed via a Function or doing: `ClockInstance.Variable`, Variable would be the name of the Variable you wanna access.

> # ClockParams
## Type: {}

ClockParams is a Settings table used to customize, manipulate and make a ClockInstance more versatile.
Any Parameter inside a ClockParams can be nil, if they are nil they will be set to their Default value.
Parameters:

`FormatTime: boolean?`: Formats Time if true, using `GetTimeLeft()`, 

Default Value: `false`

`DestroyOnFinish: boolean?`: Destroys ClockInstance when it's Timer finishes 

Default Value: `false`

`Stint: number?`: How fast the `OnStint` Connection fires, if 0 it never fires, 

Default Value: `0`

`Sound: Sound?`: Sound that plays every 1 second that passes on a ClockInstance's Timer, 

Default Value: `nil`

`SnapshotSound: Sound?`: Sound that plays when the `TakeSnapshot()` is executed, 

Default Value: `nil`

`UIText: TextLabel?`: UIText that will show TimeLeft on the ClockInstance's Timer using the `GetTimeLeft()`, 

Default Value: `nil`

`RestartOnFinish: boolean?`: Restarts ClockInstance's Timer when it finishes if true, 

Default Value: `false`

`ShowUITextAsPercentage: boolean?`: Shows UIText as Percentange using `GetTimeLeftAsPercentage()`, 

Default Value: `false`

`ShowUITextAsPercentage: boolean?`: Shows UIText as Percentange using `GetTimeLeftAsPercentage()`, 

Default Value: `false`

`UITextDecimalcount: number?`: Shows Decimals depending on Value given if `FormatTime` is not provided.

Default Value: `nil`

`Mode: DefaultMode? | FunctionableMode? | GarbageMode?`: ClockInstance Mode, 

Default Value: `DefaultMode`


> # ClockStatus
## Type: string

ClockStatus is used to determine what a ClockInstance is doing behind the scenes, ClockStatus can be:

`"Paused"`: Means ClockInstance has paused it's Timer.

`"Running"`: Means ClockInstance is running it's Timer.

`"Finished"`: Means ClockInstance has finished it's Timer.

`"Sleeping"`: Means ClockInstance is sleeping, meaning it is currently doing nothing.


> # Speed
## Type: number

Speed is a modifier that makes a ClockInstance's Timer go faster or slower depending on it's value, if this value is negative it will
add Time when a ClockInstance's Timer elapses.

> # ID
## Type: any

ID is the unique identifier for each ClockInstance.

> # Snapshot

Snapshot is the Snapshotted ClockInstance taken by `TakeSnapshot()`, a Snapshot is a copy of a ClockInstance in a specific `Time Point`.

> # StartTime
Time in seconds that is the Duration (Set by `SetDuration()`) of a ClockInstance's Timer or the "StartTime" of a ClockInstance's Timer if not reversed, if ClockInstance is reversed it's Timer will keep running until it reaches this variable.

> # TimeElapsed
Time that has passed since the start of a ClockInstance's Timer.

> # RunningTime
Time within a ClockInstance's Timer, not to be mistaken with `TimeElapsed`.

> # ElapsedStint
Time that has passed since the start of a ClockInstance's Timer, is used to check if it's higher than the ClockInstance's `Stint` value
To fire the `OnStint` Connection, if greater than or equal to the `Stint` value it will fire the `OnStint` connection and be set back to `0` to try and fire the Connection again.


------------------------------
# ClockInstance Connections

ClockInstance Connections are kind of like `RBXScriptConnections`, they are used listen for actions inside of a ClockInstance,
Connections have 2 Functions:

`Wait()` --> Waits for a Signal (A signal means Connection has been fired)

`Connect()` --> Connects given Function (Parameter) to the Connection.

Connections:

> # OnElapse
Fires every time a ClockInstance's Timer updates, at a max of 2 times per frame.
Gives 2 Parameters to Connected Functions: TimeLeft: number, RunningTime: number.

> # OnFinish
Fires when a ClockInstance's Timer finishes.

> # OnStint
Fires when the `Stint` value of a ClockInstance is passed inside a ClockInstance's Timer, EX:

If a ClockInstance's Timer Duration is 5 seconds and Stint is 1 second, OnStint will fire 5 times within that ClockInstance's Timer, because OnStint will fire every second.
Gives 2 Parameters to Connected Functions: TimeLeft: number, RunningTime: number.

> # OnResume
Fires when a ClockInstance's Timer resumes.

> # OnPause
Fires when a ClockInstance's Timer pauses.

> # OnRestart
Fires when a ClockInstance's Timer restarts, using `Restart()`.

> # OnSleep
Fires when a ClockInstance sleeps.

> # OnStart
Fires when a ClockInstance starts it's Timer, using `Start()`.

------------------------------
# ClockInstance Modes

ClockInstance Modes are settings inside a `ClockParams`, designed to give you more versatility within your ClockInstances.
Modes are Tables ({}), with custom Parameters.

> # Default
Default mode, has no effect within a ClockInstance.

````
Parameters: {
  ClockMode = "Default",
}
```

> # Functionable
Executes a given Function when the ClockInstance's Timer finishes.

````
Parameters: {
  ClockMode = "Functionable",
  Function: (any?) -> (any?),
  DelayTime: number?,
}
```

> # Garbage
Destroys a given Instance when the ClockInstance's Timer finishes.

````
Parameters: {
  ClockMode = "Garbage",
  GarbageInstance: Instance,
  DelayTime: number?,
}
```

