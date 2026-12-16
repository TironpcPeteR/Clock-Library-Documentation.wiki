# ----------------------------------------

## Getting the Module.

### Require ClockLibrary by inserting it anywhere you want, but preferably in `ReplicatedStorage` or `ServerScriptService`

Get ClockLibrary here: [Clock Library Asset](https://create.roblox.com/store/asset/18958240045/Clock-Library)

## ------------------------------------------------------------------

> # Starting Out.

> In this part you'll make your first ClockInstance and get a countdown label working.

```lua
local ClockLibrary = require(game.ReplicatedStorage.ClockLibrary)

local Label = script.Parent.CountdownLabel

local Clock = ClockLibrary.CreateClock("MyClock", {
	UIText = Label, -- pass a label and the library updates it for you
})

Clock:SetDuration(5) -- a duration always needs to be set before starting
Clock:Start()

Clock.OnFinish:Wait() -- waits until the timer finishes
print("Finished!")
```

That's it - the label counts down on its own because `UIText` was set.

If you don't want the library to touch the label, skip `UIText` and use `OnElapse`:

```lua
Clock.OnElapse:Connect(function(TimeLeft, RunningTime)
	Label.Text = math.floor(TimeLeft * 10) / 10 -- one decimal
end)
```

> # More into it.

> Here's how to control the timer and its events.

```lua
local Clock = ClockLibrary.CreateClock("Door_Timer", {})
Clock:SetDuration(8)

Clock.OnPause:Connect(function()
	print("paused!")
end)

Clock.OnResume:Connect(function()
	print("resumed!")
end)

Clock.OnFinish:Connect(function()
	print("finished!!!")
end)

-- start a countdown, pause it after 2 seconds, resume 1 second later
Clock:Start()
Clock:PauseOn(2, 1)
```

Every connection also has these operations:

```lua
-- run once:
Clock.OnFinish:Once(function()
	print("only once")
end)

-- remove everything connected to a connection:
Clock.OnElapse:DisconnectAll()

-- wait with a timeout (returns true if it fired, false if the timeout ran out):
local Fired = Clock.OnFinish:Wait(5)
print(Fired)
```

A real one - an ability cooldown:

```lua
local Cooldown = ClockLibrary.CreateClock("Dash_Cooldown", {})
Cooldown:SetDuration(3)

local function TryDash()
	if Cooldown:IsRunning() then
		return
	end

	Cooldown:Start()
	-- do the dash
end
```

> # More advanced stuff.

> Speed, reverse, snapshots, state and modes.

## Speed Modifier

`SetSpeed` multiplies how fast the timer runs. Default is 1.

```lua
Clock:SetDuration(15)
Clock:SetSpeed(5) -- finishes in 3 seconds instead of 15
```

A speed of 0 freezes the timer, and a negative speed runs it backwards. Nice for slow motion:

```lua
Clock:SetSpeed(0.5) -- half speed
Clock:SetSpeed(-1) -- backwards
```

## Reversing

`ReverseClock()` makes the timer count up from 0 instead of down from the duration.

```lua
Clock:SetDuration(3)
Clock:ReverseClock()
Clock:Start()

Clock.OnElapse:Connect(function()
	print("charged: " .. Clock:GetRunningTime())
end)
```

You can't reverse a running clock - pause it first.

## Snapshotting

A snapshot saves the timer where it is, and `SetSnapshot()` puts it back:

```lua
local Clock = ClockLibrary.CreateClock("Rewind", {})
Clock:SetDuration(10)
Clock:Start()

task.wait(4)

Clock:TakeSnapshot() -- saved at 6 seconds left

task.wait(3)

Clock = Clock:SetSnapshot() -- back to 6 seconds left
print(Clock:GetTimeLeft())
```

Note that `SetSnapshot()` returns the clock - keep the returned value.

You can also do it over and over with `PerpetuallySnapshot()`, and stop it with `StopPerpetualSnapshot()`.

## Saving state

`GetState()` gives you a plain table you can store anywhere (a DataStore, for example), and `SetState()` puts it back:

```lua
local Saved = Clock:GetState()

-- later
Clock:SetState(Saved)
Clock:Start()
```

## Modes

`ClockParams.Mode` runs something when the timer ends.

```lua
-- run a function:
ClockLibrary.CreateClock("After_Boss", {
	Mode = {
		ClockMode = "Functionable",
		Function = function()
			print("boss timer done")
		end,
		DelayTime = 2,
	},
})

-- destroy an instance:
local Effect = Effects.Fire:Clone()
Effect.Parent = workspace

local Cleanup = ClockLibrary.CreateClock("Fire_Cleanup", {
	Mode = {
		ClockMode = "Garbage",
		GarbageInstance = Effect,
	},
})
Cleanup:SetDuration(5)
Cleanup:Start()
```

## Stint

`Stint` makes `OnStint` fire on a fixed interval while the timer runs - good for damage over time:

```lua
local Poison = ClockLibrary.CreateClock("Poison", {Stint = 1})

Poison.OnStint:Connect(function()
	Humanoid:TakeDamage(5)
end)

Poison:SetDuration(10)
Poison:Start()
```

## More ClockParams

You can change settings while the clock runs - they're read every frame:

```lua
Clock.ClockParams.ShowUITextAsPercentage = true -- label shows 0% -> 100%
Clock.ClockParams.UITextDecimalCount = 2 -- 2 decimals on the label
Clock.ClockParams.FormatTime = true -- "1m 6s" style time
```

## Percentage helpers

`GetTimeLeftAsPercentage()` gives 0 at the start and 100 at the end, or a `"42%"` string if you pass true. Handy for progress bars:

```lua
ProgressBar.Size = UDim2.new(Clock:GetTimeLeftAsPercentage() / 100, 0, 1, 0)
```
