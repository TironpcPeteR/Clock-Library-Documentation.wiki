> # Patch Notes :brain: :scroll:


> # V -> 1.0


# -- Library Release

Clock Library gets released to the public!


## --------------------------------------------------------------
> # V -> 1.0.1

Addition of `Reset()` Function, resets ClockInstance's Timer back to the start without needing to do:

```
   ClockInstance:Restart()
   ClockInstance:Pause() --> Immediatelly Pause after restarting effectively resetting Timer back to 
   its start Time.
```

Use cases:

```
   ClockInstance:SetDuration(5)
   ClockInstance:Start()

   task.wait(1.5)

   ClockInstance:Reset()
   print(ClockInstance:GetTimeLeft()) --> Would print approximately 5 seconds, same result as the 
   code above BUT without the need of unnecessary steps.
```

## --------------------------------------------------------------
> # V ->: 1.1


##  Snapshotting :camera_flash::


### Hello, hello Snapshotting is hereeeee!

Snapshotting is a feature designed to `Travel back in time`. It allows you to take "Snapshots" any time you want, saving your ClockInstance at that particular moment where you `Snapshotted` your ClockInstance.

Example:

```
   local ClockInstance = ClockLibrary.CreateClock(ID, ClockParams)
   ClockInstance:SetDuration(10)
   ClockInstance:Start()

   task.wait(3.3)
   
   ClockInstance:TakeSnapshot() --> Takes Snapshot 3.3 seconds after starting, so Timer should be 
   -- at approximately 6.7 seconds.
  
   task.wait(3.3)

   print(ClockInstance:GetTimeLeft()) --> Would print approximately 3.4 seconds.
   ClockInstance = ClockInstance:SetSnapshot() --> Sets Snapshot!

   print(ClockInstance:GetTimeLeft()) --> Would print approximately 6.7 seconds.

   --> Why 6.7 seconds? Because we snapshotted our ClockInstance when it's Timer was at 6.7 
   -- seconds!
```

This feature is really powerful to also use as a data feature, because you do not need to use `SetSnapshot()` to use a Snapshotted Instance, you could actually do:

```
    local ClockInstance = ClockLibrary.CreateClock(ID, ClockParams)
   ClockInstance:SetDuration(10)
   ClockInstance:Start()

   task.wait(3.3)
   
   ClockInstance:TakeSnapshot() --> Takes Snapshot 3.3 seconds after starting, so Timer should be 
   -- at approximately 6.7 seconds.

   ClockInstance.Snapshot --> Snapshotted Instance.
```

Of course this isn't recommended but let's say for example you want to store previous data of a Timer, you could do it like shown above.

In the future such Functions would be added to Snapshotting.
Overall its very useful and fun to use, and will be improved on / will have more Functionalities in the future!


## Clock Params Settings :gear::

## 3 New settings: 

SnapshotSound: Sound that plays when a `Snapshot` is taken.

ShowUITextAsPercentage: Shows Text on UI Text as a percentage instead of Time in seconds, kind of like a progress percentage until the ClockInstance's Timer finishes.

RestartOnFinish: Restarts ClockInstance's Timer when it finishes.


## Queue System :walking_man::

**Previously all ClockInstance's Timers where ran individually decreasing some performance on the Library, now the Library is even faster! Since it now works on a Queue System. :white_check_mark:**

This Queue System works on 1 factor:

1. It only runs if ClockInstances exist, if none exists then it will wait until any exists before re-running the Queue.


## New Functions :scroll::



## GetTimeLeftAsPercentage()
Parameters: (String: boolean?)
Returns: (number | string)

If String Parameter is true returns as a string: `"PercentageNumber%"` else returns: `PercentageNumber` that is not a string.

## --------------------------------------------
## SetSnapshot()
Parameters: none
Returns: (ClockInstance)

Sets Snapshotted ClockInstance as the new ClockInstance, returns the Snapshotted ClockInstance
so you can Re-set your variable inside you code like so:

```
  local ClockInstance = ClockLibrary.CreateClock(ID, ClockParams)
  ClockInstance:TakeSnapshot()

  ClockInstance = ClockInstance:SetSnapshot()

  --> And i can still do normal ClockInstance Functions and i have every setting that was previously
  -- set like: Time, Speed and any setting existing in a ClockInstance.
```

## --------------------------------------------
## TakeSnapshot()
Parameters: none
Returns: none

Takes Snapshot of current ClockInstance to then be set using `SetSnapshot()`

## --------------------------------------------
## ResumeOn()
Parameters: (Seconds: number, PauseAfter: number?)
Returns: none

Resumes after X amount of Seconds, and Pauses After X amount of Seconds after resuming if given PauseAfter variable.


## --------------------------------------------
## PauseOn()
Parameters: (Seconds: number, ResumeAfter: number?)
Returns: none

Pauses after X amount of Seconds, and Resumes After X amount of Seconds after pausing if given ResumeAfter variable.

## --------------------------------------------
## DecreaseTime()
Parameters: (Time: number)
Returns: none

Decreases ClockInstance's Timer by the given Time parameter.

## --------------------------------------------
## SetSpeed()
Parameters: (Speed: number)
Returns: none

Sets Speed of ClockInstance's Timer.



## Speed Modifier :dash::

## Speed Modifier is a setting inside a ClockInstance that determines how fast it's Timer runs.
This Speed Modifier is defaulted to 1, meaning it does not affect your ClockInstance's Timer.

EX:

```
   --> Scenario 1
   local ClockInstance = ClockLibrary.CreateClock(ID, ClockParams)

   ClockInstance:SetDuration(5)
   ClockInstance:Start()  -- After 5 seconds would end Timer!
   
   --> Scenario 2

    local ClockInstance = ClockLibrary.CreateClock(ID, ClockParams)

   ClockInstance:SetDuration(5)
   ClockInstance:SetSpeed(2)
   ClockInstance:Start() -- After 2.5 seconds would end Timer!
```

This Speed Modifier is used to manipulate how Time behaves and runs in your ClockInstance Timers, trust me it's very useful!


## Deprecated Functionalities :frowning_face::


# OnInterval Connection

## *First of all you might be asking why deprecate such a, for the most part useful feature?*


### Well it's very unreliable, thats why in the next update it will be replaced with a better Connection Type that is almost identical to it.

### Now why is it unreliable? Because of how it handled Intervals which wasn't the best and sometimes hampered with other ClockInstances!

### If you are using this Connection this is just a reminder that in the next update this Connection will be replaced!


## Existing Function Changes :screwdriver::


## Pause():  New Parameter → ResumeAfter: number?
If given, resumes ClockInstance's Timer after X amount of seconds.

## Resume(): New Parameter → PauseAfter: number?
If given, pauses ClockInstance's Timer after X amount of seconds.



# Get Version -> 1.1 here:

[Clock Library Asset](https://create.roblox.com/store/asset/18958240045/Clock-Library)

Or the `RBX Script File`:

[Clock Library.rbxm|attachment](upload://lSDvUDWlPqBVWJ62na13HsJFWaM.rbxm) (12.0 KB)




## --------------------------------------------------------------

> # V -> 1.1.5



# The Connections Update

Hello fellow Devs, update V -> 1.1.5 is here and it massively overhauls one feature of the ClockLibrary:

## Connections


Previously all Connections ran together sort of like a Queue System, which worked very well but had 2 issues:

1. They sometimes clogged themselves up leading to sometimes not firing anything, which rarely happened but still should be avoided.

2. They fired simultaneously, with could (only in rare occasions) cause lag spikes in the future or for big projects.

## Now they fire sequentially (Not Parallel Luau)

They also fire on a small delay that is almost impossible to notice while still making sure each connection fires!

This also improves performance of the Library by a lot, even though it is very lag-free!
Now this isn't the only change:

Connections can send arguments to Connected Functions!
Like `OnElapse` and the new `OnStint` Connection!

They both send 2 arguments to Connected Functions:

deltaTime: number, Time in between each frame.

TimeLeft: number | string, Time Left until the ClockInstance's Timer finishes.


# New Connections:


## OnStint
Fires every X amount of seconds within a ClockInstance's Timer based on the `Stint` variable inside a ClockInstance.

This OnStint Connection is also the `1` (First) Connection that will fire.
(This is the replacement of the `OnInterval` Connection)

## OnStart
Fires when a ClockInstance starts it's Timer (Not restarting)

## OnSleep
Fires when a ClockInstance sleeps, a ClockInstance sleeps when:

1. 2 Seconds after it finishes it's Timer.

2. When reset by the `Reset()` Function



## ------------

* # Small Tweaks:

1. Queue System slightly changed (to fit with new Connection System)

2. Updated some Types

3. Small optimization Changes.

# Get Version -> 1.1.5 here:

[Clock Library Asset](https://create.roblox.com/store/asset/18958240045/Clock-Library)

Or the `RBX Script File`:

[Clock Library.rbxm|attachment](upload://plLDeJVfFAXsh1huPU8hPFftCnn.rbxm) (12.2 KB)


## -------------------------------------------------------------- 
> # V -> 1.1.6

# Snapshot Changes :camera_flash:

### New Functions:

> # PerpetuallySnapshot(SnapshotDelayTime: number?, PlaySnapshotSound: boolean?)
Takes Snapshots perpetually until you stop it using `StopPerpetualSnapshot()`, you can change how

slow Snapshots are taken with the `SnapshotDelayTime` Parameter, by default the DelayTime is 0 meaning it Snapshots are taken very fast, and multiple times per second.

You can also make it so the `Snapshot Sound` does not play using the `PlaySnapshotSound` Parameter, both these Parameters are optional but if you wish to use their default value just input nil, or nothing at all.

> # StopPerpetualSnapshot()
Stops Perpetual Snapshotting.


### Snapshot Changes:


Made Snapshots safer to use, previously Snapshots were very unsafe sometimes not taking Snapshots properly, and making bad conversion between properties.

Now it's much better.

### Bug fixes:

1. Fixed bug where some `ClockParams` values if inputted nil, were not being set to their default value

1. Fixed bug where `OnElapse` Connection was not firing properly

# Get Version → 1.1.6 here:

[Clock Library Asset](https://create.roblox.com/store/asset/18958240045/Clock-Library)

Or the `RBX Script File`: 

[Clock Library.rbxm|attachment](upload://wnRfvJE4jUCwx9I6kqx2YIsCVMm.rbxm) (12.7 KB)

## -------------------------------------------------------------- 
> # V -> 1.1.75


# Added Documentation, New Functions, Settings and ability to reverse a ClockInstance's Timer!

### Added Documentation :green_book:

Added important `Documentation` to Github to variables inside a ClockInstance that were previously not mentioned by me.

> # StartTime
Time in seconds that is the Duration (Set by `SetDuration()`) of a ClockInstance's Timer or the "StartTime" of a ClockInstance's Timer if not reversed, if ClockInstance is reversed it's Timer will keep running until it reaches this variable.

> # TimeElapsed
Time that has passed since the start of a ClockInstance's Timer.

> # RunningTime
Time within a ClockInstance's Timer, not to be mistaken with `TimeElapsed`.

> # ElapsedStint
Time that has passed since the start of a ClockInstance's Timer, is used to check if it's higher than the ClockInstance's `Stint` value
To fire the `OnStint` Connection, if greater than or equal to the `Stint` value it will fire the `OnStint` connection and be set back to `0` to try and fire the Connection again.

These variables are very important when it comes to a ClockInstance's Timer.

### New Functions :gear:

> # ReverseClock()
Reverses Clock by making it's Timer go from the default, StartTime (Duration set by `SetDuration()` -> 0 to:

0 -> StartTime. If Clock is already reversed when executing this function it will revert back to the default: StartTime -> 0.

> # IsReversed()
Returns boolean that if true means the ClockInstance's Timer is reversed, if false means it's not reversed.

Returns: (boolean)

> # GetRunningTime()
Gets ands returns the ClockInstance's Running Time variable `ClockInstance.RunningTime` which is the current Time within a ClockInstance's Timer.

Returns: (number)

### New ClockParams Settings :screwdriver:

[details="New ClockParams Settings"]
> # ShowUITextAsRunningTime
Shows UIText as the `RunningTime` variable inside a ClockInstance.
Note that the Text shown in the `UIText` will have used math.round() first, to round the `RunningTime` variable.


### Ability reverse A ClockInstance's Timer! :clock330:

You can now reverse a ClockInstance's Timer, now what do i mean by this?

Normally and by `default` a ClockInstance's Timer runs like this:

`StartTime` -> 0 seconds. 

But with this new feature you can make it's Timer run like this:

0 seconds -> ``StartTime`

Basically reversing it.
Feature being shown via video (Streamable website):

[Reversal Feature Showcase](https://streamable.com/rsucqz)

### New Connection Parameters

`OnElapse` and `OnStint` connections have a new `Parameter`, that is replacing previous `deltaTime` Parameter.

`RunningTime`: `RunningTime` Variable of the ClockInstance.

# Get Version → 1.1.75 here:

[Clock Library Asset ](https://create.roblox.com/store/asset/18958240045/Clock-Library)

Or the `RBX Script File`:

[Clock Library.rbxm|attachment](upload://c0JIrbQqT0NjX7ZVXt9bi4PsTlB.rbxm) (13.3 KB)
## --------------------------------------------------------------
> # V -> 1.1.8

# Bug Fixes, new UI Text Parameter and Once() Connection!

- Added :Once() Connection to every Connection!

- Fixed Bug where every :Wait() Connection wouldn't fire.

- Added `UITextDecimalCount`, which will display the number of Decimals given, if `FormatTime` is not provided! (Allows you to determine how many decimals you want, different from `ShowUITextAsRunningTime` which shows all Decimals. (Inputting 0, will leave a "." at the end!)

# Get Version -> 1.1.8 here:

[Clock Library Asset](https://create.roblox.com/store/asset/18958240045/Clock-Library)

## --------------------------------------------------------------
> # V -> 1.2

# The Big Cleanup Update

Every bug i knew about is fixed, the whole library is typed now, and the Queue got a lot lighter. All the Function names stayed the same, so your old code keeps working.

## Bug Fixes

- `WorldInfoNow()` and `WorldInfoOnDate()` used to error every time. They work now.

- `:Disconnect()` could remove the wrong Function. It removes exactly the one you connected now.

- Errors inside connected Functions were silently swallowed. They warn now.

- `Start()` accepted a nil Duration and broke later.

- `OnStart` fired on `Restart()`. It doesn't anymore, use `OnRestart`.

- Resetting a reversed ClockInstance put it at the wrong end of the Timer.

- The Queue started a thread as soon as you required the module, and the Heartbeat never disconnected. It starts when needed and stops itself now.

- A Mode's `DelayTime` froze every ClockInstance while it waited. Nothing blocks now.

- UI Text didn't update in one configuration (`FormatTime` + `ShowUITextAsRunningTime` together).

- `UITextDecimalCount` doesn't leave a "." behind when set to 0.

- `IncrementTime()` and `DecreaseTime()` are clamped to the Timer.

- ID collisions get a unique Queue Key instead of one random retry.

- `DestroyClock()` releases threads waiting on Connections.

- Removed dead stuff: `PreviousSnapshot`, `RunCoroutine`, old `Interval` types...

## New Stuff

### Wait with a Timeout

`OnFinish:Wait(5)` returns `true` if the Connection fired within 5 seconds, `false` if not.

### DisconnectAll()

`Clock.OnElapse:DisconnectAll()` clears every connected Function at once.

### GetState() and SetState()

Save a clock as a plain table and restore it later, or somewhere else:

```lua
local Saved = Clock:GetState()
Clock:SetState(Saved)
```

### AudioPlayer support

`Sound` or `AudioPlayer` both work as `Sound` and `SnapshotSound`.

### UIText can be anything with .Text

TextLabel, TextButton, anything with a `Text` property.

## Types

There's a new `Types` module inside the library. Every shared type lives there now, so nothing drifts between modules. Checked with the Luau analyzer: no type errors.

## Behavior Changes

- Connections are per ClockInstance now. Two clocks with the same ID don't share callbacks anymore.

- `Restart()` fires `OnRestart` only.

- `Start()` on a finished clock starts from the beginning.

- `Pause()` only does something on a running clock.

- Your `ClockParams` table is copied, not changed.

- `SetSnapshot()` returns the instance you should keep using, so re-assign your variable.

# Get Version -> 1.2 here:

[Clock Library Asset](https://create.roblox.com/store/asset/18958240045/Clock-Library)

Found a bug or have a suggestion? Reply in the DevForum thread!
