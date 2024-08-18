# ----------------------------------------
## Getting the Module.
### Require the Clock Library Module by inserting it anywhere you want but preferrably in  `ReplicatedStorage` or  `ServerScriptService`

Get the Clock Library Module here: https://create.roblox.com/store/asset/18958240045/Clock-Library

## ------------------------------------------------------------------

> # Starting Out.
```
local ClockLibrary = require(...)

-- In this part you will know how to start, make and some other things about a ClockInstance.

local ClockParams = {
	-- Set Any Setting you want here, but we won't go over ClockParams in this part.
	-- You can find all the Settings in the Clock Library Documentation.
}

local ClockInstance = ClockLibrary.CreateClock("MyClock", ClockParams) --> Creates ClockInstance.

ClockInstance:SetDuration(5) --> A Duration always needs to be set before Starting a ClockInstance.

ClockInstance:Start() --> Starts ClockInstance's Timer.


-- This connection fires every time the ClockInstance's Timer updates, at a max of 2 times per frame.
ClockInstance.OnElapse:Connect(function(TimeLeft, deltaTime) --> Connects to the OnElapse Connection.
	print(ClockInstance:GetTimeLeft())  --> Prints Time Left on the Timer.
end)

ClockInstance.OnFinish:Wait() --> Waits until the ClockInstance's Timer finishes!
print("Finished!")

```

> # More into it.
```
-- Here we will go over how to manipulate the ClockInstance's Timer, and it's connections.

ClockInstance.OnPause:Connect(function()
	print("paused!") --> Will print paused when we resume our ClockInstance's Timer.
end)

ClockInstance:Pause() --> Pauses ClockInstance's Timer.

task.wait(1)

ClockInstance.OnResume:Connect(function()
	print("resumed!") --> Will print resumed when we resume our ClockInstance's Timer.
end)

ClockInstance:Resume() --> Resumes ClockInstance's Timer.

ClockInstance.OnFinish:Connect(function() 
	print("finished!!!") --> Will print finished!!! when the ClockInstance's Timer finishes.
end)

--> Keep in mind that these Connections also a Wait() Function which waits for a Signal yielding your code:

ClockInstance.OnSleep:Wait() --> Waits until ClockInstance Sleeps, before doing the for loop!

for i = 1, 10 do
	print(i)
end

```

> # More advanced stuff.
```
-- We will go over Snapshotting, Speed Modifier and the ClockParams!

--  > Clock Params.
local ClockParams = {
	FormatTime = false, --> Formats Time into: (Hours minutes and seconds) when using the GetTimeLeft() Function.
	Mode = {ClockMode = "Default"} :: ClockInstanceModule.DefaultMode, --> ClockInstance Mode, has 3 modes.
	DestroyOnFinish = false, --> Destroys ClockInstance when its Timer finishes.
	Sound = nil, --> Sound that plays when 1 second passes in the ClockInstance's Timer
	UIText = nil, --> UI Textlabel that shows current Time
	ShowUITextAsPercentage = false, --> Shows UI Text as a percentage.
	Stint = 0, --> How long it takes for the OnStint Connection to fire, can be set via the SetStint() Function aswell.
	SnapshotSound = nil, --> Sound that plays when you take a Snapshot.
	RestartOnFinish = false, --> Immediatelly Restart Timer when it finishes.
}


--  > Speed Modifier

-- Default Speed Value of a Clock Instance is 1, meaning it has no changes on it's Timer.

ClockInstance:SetDuration(15) --> Would take 15 seconds if Speed was at 1.

ClockInstance:SetSpeed(5) --> Will now take 3 seconds because Speed is now 5.


--  > Snapshotting

ClockInstance:SetDuration(5)
ClockInstance:Start()

task.wait(1)

ClockInstance:TakeSnapshot() --> Would take Snapshot of ClockInstance when it's Timer is at 4 seconds.

task.wait(3)

-- Timer is at 1 second.
ClockInstance = ClockInstance:SetSnapshot() --> Sets ClockInstance to it's Snapshotted Version.

-- After Snapshotting, if we print the Time Left it will be 4 seconds, because the Snapshot was at 4 seconds.
print(ClockInstance:GetTimeLeft())



--> Learn more about ClockInstances in the Github Documentation: https://github.com/TironpcPeteR/Clock-Library-Documentation/wiki/Clock-Library-Documentation## 

```

