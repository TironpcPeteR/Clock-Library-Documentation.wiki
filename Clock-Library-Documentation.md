# CLOCK LIBRARY DOCUMENTATION

THIS PAGE COVERS EVERY CLOCK LIBRARY FUNCTION, VARIABLE AND EVERYTHING IN BETWEEN.

Documented version: **1.2**

## --------------------------------------

# Clock Library Functions

> # CreateClock(ID: any, ClockParams: ClockParams?)

Creates a new `ClockInstance` object / class. The ID is a unique identifier for that ClockInstance, and `ClockParams` is optional.

Returns: (ClockInstance)

A ClockInstance does nothing until you set a duration and start it:

```lua
local ClockLibrary = require(game.ReplicatedStorage.ClockLibrary)

local Clock = ClockLibrary.CreateClock("Spawn_Countdown", {
	UIText = PlayerGui.MainGui.CountdownLabel, -- the label updates by itself
	FormatTime = true,
})

Clock:SetDuration(15)
Clock:Start()
```

If you create two clocks with the same ID, the second one gets a unique Queue Key (like `ID_1`) and a warning - they still work, but give them different IDs if you want to find them later.

> # WorldInfoOnDate(WorldTimezone: "Universal" | "Local"?, Seconds: number?, DateTimeInstance: DateTime?)

Returns a `WorldInfo` table for a date. You can pass a Unix timestamp in `Seconds` or a `DateTime` instance. `WorldTimezone` decides if the fields are in universal or local time. With no arguments at all you get a random date across the whole supported range.

Returns: (WorldInfo)

> # WorldInfoNow()

Same thing, for right now, in local time.

Returns: (WorldInfo)

A small real use - a "daily reward" check that doesn't depend on the server clock string:

```lua
local Now = ClockLibrary.WorldInfoNow()

if Now.Hour >= 0 and Now.Hour < 12 then
	print("morning reward")
else
	print("evening reward")
end
```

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

	FormatToLocalTime: (Format: string, Locale: string) -> (string),
	FormatToUniversalTime: (Format: string, Locale: string) -> (string),
}
```

The format functions use ICU tokens, the same ones Roblox's DateTime uses:

```lua
local Now = ClockLibrary.WorldInfoNow()

print(Now.FormatToLocalTime("YYYY-MM-DD HH:mm", "en-us")) --> 2026-12-16 14:44
print(Now.FormatToUniversalTime("dddd", "en-us")) --> the weekday name
```

# \> ------------------------------------------------------------------------------------------------------------------------ \<

# CLOCK INSTANCE DOCUMENTATION

THIS PAGE COVERS EVERY CLOCK INSTANCE FUNCTION, VARIABLE AND EVERYTHING IN BETWEEN.

## --------------------------------------

# Clock Instance Functions

> # SetDuration(Time: number?)

Sets how long the timer runs. Defaults to 5 if you pass nil.

```lua
Clock:SetDuration(30) -- a 30 second timer
```

> # Start()

Starts the timer. If the clock already finished (or is sleeping), it starts from the beginning. If it's paused, it continues. Starting a clock that's already running does nothing.

```lua
Clock:SetDuration(10)
Clock:Start()
```

> # Pause(ResumeAfter: number?)

Pauses a running clock. If you pass `ResumeAfter`, it resumes on its own after that many seconds.

```lua
-- a pause menu:
PauseButton.Activated:Connect(function()
	Clock:Pause()
end)

ResumeButton.Activated:Connect(function()
	Clock:Resume()
end)
```

> # Resume(PauseAfter: number?)

Resumes a paused clock. If you pass `PauseAfter`, it pauses again after that many seconds.

> # PauseOn(Seconds: number, ResumeAfter: number?)

Schedules a pause. Handy for cutscenes: "pause the timer in 2 seconds, resume 1 second later".

> # ResumeOn(Seconds: number, PauseAfter: number?)

Schedules a resume. Same idea in the other direction.

> # Restart(NewDuration: number?)

Resets the timer to full and starts it again. Optionally sets a new duration first. Only the `OnRestart` connection fires for this.

```lua
RoundClock:Restart() -- back to full, running
RoundClock:Restart(60) -- back to full with a new 60 second duration
```

> # Reset()

Stops the timer and puts it back at the start. Fires `OnSleep`.

> # ResetClockTime()

Puts the timer back at the start but keeps it running.

> # ReverseClock()

Makes the timer count up from 0 to StartTime instead of down. You can't reverse a running clock - pause it first. Running it again switches back.

This is nice for "charge" bars or "elapsed" displays:

```lua
ChargeClock:SetDuration(3)
ChargeClock:ReverseClock()
ChargeClock:Start()

ChargeClock.OnElapse:Connect(function(TimeLeft, RunningTime)
	Bar.Size = UDim2.new(ChargeClock:GetRunningTime() / 3, 0, 1, 0)
end)
```

> # SetSpeed(Speed: number)

Multiplies elapsed time. 1 is normal, 2 is double speed, 0.5 is half. 0 freezes it, and a negative number runs it backwards.

```lua
-- slow motion on low health:
if Humanoid.Health < 20 then
	Clock:SetSpeed(0.5)
end
```

> # SetStint(Stint: number?)

How often `OnStint` fires, in seconds. 0 disables it.

```lua
local DamageClock = ClockLibrary.CreateClock("Poison", {Stint = 1})

DamageClock.OnStint:Connect(function()
	Humanoid:TakeDamage(5)
end)

DamageClock:SetDuration(10)
DamageClock:Start()
```

> # IncrementTime(Time: number)

Adds time to the timer (makes it longer).

> # DecreaseTime(Time: number)

Removes time from the timer (makes it shorter).

Both are clamped, so the timer can't go negative or over its duration.

```lua
-- collect a coin, get 5 bonus seconds:
CoinTouched:Connect(function()
	RoundClock:IncrementTime(5)
end)
```

> # IsRunning()

Returns true when the timer is running.

```lua
if AbilityCooldown:IsRunning() then
	return
end
AbilityCooldown:Start()
```

> # IsReversed()

Returns true if the timer is counting up.

> # GetTimeLeft()

Time left in seconds. If `FormatTime` is true in ClockParams, you get a string like `1m 6s` instead.

> # GetRunningTime()

The `RunningTime` variable - the time currently shown inside the timer.

> # GetTimeLeftAsPercentage(String: boolean?)

Progress from 0 to 100. 0 right after starting, 100 when finished. Pass true to get `"42%"` instead of `42`.

```lua
ProgressBar.Size = UDim2.new(Clock:GetTimeLeftAsPercentage() / 100, 0, 1, 0)
```

> # GetClockStatus()

Returns `"Sleeping"`, `"Running"`, `"Paused"` or `"Finished"`.

> # GetClockInfo()

Returns one table with `TimeLeft`, `CurrentTime` and `ClockStatus` - handy for a HUD update.

> # GetState()

Returns the timer as a plain table:

```lua
{
	ID = ...,
	StartTime = ...,
	TimeElapsed = ...,
	Reverse = ...,
	Speed = ...,
	ClockStatus = ...,
}
```

You can save it to a DataStore, send it over the network or just keep it around:

```lua
local SavedState = RoundClock:GetState()
-- later, maybe after the player rejoins:
RoundClock:SetState(SavedState)
```

> # SetState(State)

Puts a saved state back. It doesn't start the timer - call `Start()` after if you want it running.

> # TakeSnapshot(PlaySnapshotSound: boolean?)

Saves the current timer state into `ClockInstance.Snapshot`. Pass `false` to skip the SnapshotSound.

> # SetSnapshot()

Makes the snapshot the clock again and returns it. Re-assign your variable:

```lua
Clock:SetDuration(10)
Clock:Start()
task.wait(4)
Clock:TakeSnapshot() -- saved at 6 seconds left
task.wait(3)
Clock = Clock:SetSnapshot() -- back to 6 seconds left
print(Clock:GetTimeLeft())
```

> # PerpetuallySnapshot(SnapshotDelayTime: number?, PlaySnapshotSound: boolean?)

Keeps a fresh snapshot at all times until `StopPerpetualSnapshot()`. The delay has a 0.05 second minimum so it doesn't clone every frame.

> # StopPerpetualSnapshot()

Stops it.

> # DestroyClock()

Removes the ClockInstance from the queue and frees it. Anything waiting on its connections is released.

```lua
Clock.OnFinish:Once(function()
	Clock:DestroyClock()
end)
```

# Clock Instance Variables

These are fields you can read (or change) directly: `ClockInstance.Variable`.

> # ClockParams

Type: {}

The settings table you gave `CreateClock`, with every missing value filled in with its default. You can change values while it runs - UI text settings, for example, apply on the next frame:

```lua
Clock.ClockParams.ShowUITextAsPercentage = true
```

Settings:

`FormatTime: boolean?` - formats `GetTimeLeft()` as hours/minutes/seconds. Default `false`.

`DestroyOnFinish: boolean?` - destroys the clock 1 second after the timer ends. Default `false`.

`Stint: number?` - seconds between `OnStint` fires. 0 disables it. Default `0`.

`Sound: Sound | AudioPlayer?` - plays every second of timer time. Default `nil`.

`SnapshotSound: Sound | AudioPlayer?` - plays on `TakeSnapshot()`. Default `nil`.

`UIText: {Text: string}?` - anything with a `Text` property (TextLabel, TextButton...). It's updated for you. Default `nil`.

`RestartOnFinish: boolean?` - restarts instead of finishing. Default `false`.

`ShowUITextAsPercentage: boolean?` - UIText shows the percentage. Default `false`.

`ShowUITextAsRunningTime: boolean?` - UIText shows the (rounded) RunningTime. Default `false`.

`UITextDecimalCount: number?` - how many decimals the UIText number has. Default `nil` (no formatting).

`Mode: DefaultMode | FunctionableMode | GarbageMode?` - what happens when the timer ends. Default `{ClockMode = "Default"}`.

> # ClockStatus

Type: string

`"Paused"`, `"Running"`, `"Finished"` or `"Sleeping"`. A finished clock sleeps 2 seconds after finishing, unless it restarts or destroys itself.

> # Speed

Type: number

The time multiplier. Default 1.

> # ID

Type: any

The ID you gave `CreateClock`.

> # Snapshot

The last snapshot taken by `TakeSnapshot()`, if any.

> # StartTime

Type: number

The duration of the timer.

> # TimeElapsed

Type: number

How much time has passed since the start.

> # RunningTime

Type: number

The time shown inside the timer. Counts down normally, up when reversed. Don't confuse it with `TimeElapsed`.

> # ElapsedStint

Type: number

Time since the last `OnStint` fire. When it reaches the Stint value, the connection fires and the remainder is kept.

# ClockInstance Connections

Every ClockInstance has 8 connections, and each one has 4 operations:

`Connect(Function)` - runs the function every time it fires, returns a handle with `Disconnect()`.

`Once(Function)` - runs it the next time it fires, then disconnects.

`Wait(Timeout: number?)` - yields until it fires (`true`) or the timeout ends (`false`).

`DisconnectAll()` - removes every function connected to it.

```lua
local Handle = Clock.OnFinish:Connect(function()
	print("finished")
end)

Handle:Disconnect()
```

Connections:

> # OnStart
Fires when `Start()` begins the timer.

> # OnPause
Fires on `Pause()`.

> # OnResume
Fires on `Resume()`.

> # OnRestart
Fires on `Restart()`.

> # OnStint
Fires every Stint seconds. Gives `(TimeLeft, RunningTime)` to connected functions.

> # OnElapse
Fires while the timer updates - roughly 15 times per second. Gives `(TimeLeft, RunningTime)`.

> # OnFinish
Fires when the timer reaches its end.

> # OnSleep
Fires when the clock sleeps: 2 seconds after finishing, or on `Reset()`.

A round timer with all the pieces together:

```lua
local RoundClock = ClockLibrary.CreateClock("Round", {UIText = RoundLabel, FormatTime = true})

RoundClock.OnStart:Connect(function()
	print("round started")
end)

RoundClock.OnFinish:Connect(function()
	print("round over")
end)

RoundClock.OnSleep:Connect(function()
	print("round clock asleep")
end)

RoundClock:SetDuration(120)
RoundClock:Start()
```

# ClockInstance Modes

Modes are set in `ClockParams.Mode` and run when the timer finishes.

> # Default
Nothing happens.

```lua
{ClockMode = "Default"}
```

> # Functionable
Calls a function when the timer finishes (after `DelayTime`, if given).

```lua
local Clock = ClockLibrary.CreateClock("Cleanup", {
	Mode = {
		ClockMode = "Functionable",
		Function = function()
			print("timer done")
		end,
		DelayTime = 1,
	},
})
```

> # Garbage
Destroys an instance when the timer finishes. Good for temporary effects:

```lua
local Smoke = Effects.Smoke:Clone()
Smoke.Parent = workspace

local CleanupClock = ClockLibrary.CreateClock("Smoke_Cleanup", {
	Mode = {
		ClockMode = "Garbage",
		GarbageInstance = Smoke,
	},
})

CleanupClock:SetDuration(3)
CleanupClock:Start()
```
