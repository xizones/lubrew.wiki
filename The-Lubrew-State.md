The simplest object in Lubrew is the `State` object. This is where you can create your Ui instances. their properies

```lua
local Lubrew = require(game.ReplicatedStorage.Lubrew)

local state = Lubrew:newState()
```

 Within the state, you can handle all instances and their properies.

```lua
local Part = state:new "Part" {
	Parent = workspace;
	Color = Color3.fromRGB(96, 255, 149);
	Anchored = true;
	Position = Vector3.new(0, 10, 0)
}
```


