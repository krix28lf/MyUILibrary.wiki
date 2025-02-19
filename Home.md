

# Elements

[Jump to bottom](#wiki-pages-box)

Depso edited this page Dec 25, 2024 · [15 revisions](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements/_history)

✨ Read the getting started [here](Home#getting-started-)  
Roblox properties are merged with the configuration of an element.

# Sliders

[](#sliders)

### Properties

[](#properties)

*   `Label = string`
*   `Format = "%.d"` - [:format Documentation](https://web.archive.org/web/20250209112416/https://create.roblox.com/docs/reference/engine/libraries/string#format) (Value, MaxValue)
*   `Value = 0`
*   `MinValue = int`
*   `MaxValue = int`
*   `ReadOnly = false`

### Methods

[](#methods)

*   `:SetValue(Value: int)`
*   `:FireCallback(...)`
*   `:SetCallback(Callback: function)`

### Example

[](#example)

```lua
Tab:Slider({
	Label = "Slider",
	Format = "%.d/%s", 
	Value = 5,
	MinValue = 1,
	MaxValue = 32,

	Callback = function(self, Value)
		print(self.Name, Value)
	end,
})
```

# Progress sliders

[](#progress-sliders)

### Methods

[](#methods-1)

Same methods and properties as a [Slider](#Sliders)

### Example

[](#example-1)

```lua
Tab:ProgressSlider({
	Label = "Progress Slider",
	Value = 8,
	MinValue = 1,
	MaxValue = 32,
})
```

# Progress bar

[](#progress-bar)

### Methods

[](#methods-2)

Inherited methods and properties from a [Slider](#Sliders)

*   `:SetPercentage(Percentage: float/int)`

```lua
local ProgressBar = Tab:ProgressBar({
	Label = "Loading...",
	Percentage = 80
})


spawn(function()
	local Percentage = 0
	while wait(.02) do
		Percentage += 1
		ProgressBar:SetPercentage(Percentage % 100)
	end
end)
```

# Checkboxes

[](#checkboxes)

### Properties

[](#properties-1)

*   `Value = false`
*   `Callback = function`
*   `Label = string`

### Methods

[](#methods-3)

*   `:SetTicked(Value: boolean)`
*   `:Toggle()`
*   `:FireCallback(...)`
*   `:SetCallback(Callback: function)`

### Example

[](#example-2)

```lua
Tab:Checkbox({
	Label = "Check box",
	Value = true,
	Callback = function(self, Value)
		print(self.Name, Value)
	end,
})
```

# Radio Buttons

[](#radio-buttons)

Inherited methods and properties from a [Checkbox](#Checkboxes)

### Example

[](#example-3)

```lua
Tab:RadioButton({
	Label = "Radio button",
	Value = true,
	Callback = function(self, Value)
		print(self.Name, Value)
	end,
})
```

# Viewports

[](#viewports)

### Properties

[](#properties-2)

*   `Clone = false` (Otherwise will parent)
*   `Model = Model`

### Methods

[](#methods-4)

*   `:SetModel(Model: Model, PivotTo?: CFrame): Model`
*   `:SetCamera(Camera: Camera)`

### Example

[](#example-4)

```lua
local RunService = game:GetService("RunService")
local Viewport = Tab:Viewport({
	Size = UDim2.new(1, 0, 0, 200),
	Clone = true, --// Otherwise will parent
	Model = Rig,
	Border = false
})

local NewRig = Viewport:SetModel(Rig, CFrame.new(0, -2.5, -5))

--// Spin rig
RunService.RenderStepped:Connect(function(deltaTime)
	local YRotation = 30 * deltaTime
	local cFrame = NewRig:GetPivot() * CFrame.Angles(0,math.rad(YRotation),0)
	NewRig:PivotTo(cFrame)
end)
```

# Keybinds

[](#keybinds)

### Properties

[](#properties-3)

*   `Label = string`
*   `IgnoreGameProcessed = false?`
*   `Callback = function`
*   `Value = Enum.KeyCode?`
*   `NullKey = Enum.KeyCode.Backspace`

### Methods

[](#methods-5)

*   `:SetValue(Key: Enum.Keycode)`
*   `:FireCallback(...)`
*   `:SetCallback(Callback: function)`

### Example:

[](#example-5)

```lua
local Checkbox = Tab:Checkbox({
	Label = "Check box",
	Value = true
})

Tab:Keybind({
	Label = "Toggle checkbox",
	Value = Enum.KeyCode.Q,
	Callback = function(self, KeyCode)
		print("Activated:", KeyCode)
		Checkbox :Toggle()
	end,
})
```

# Console

[](#console)

### Properties

[](#properties-4)

*   `ReadOnly = false`
*   `LineNumbers = false`
*   `Border = true`
*   `Fill = false`
*   `RichText = false`
*   `TextWrapped = false`
*   `AutoScroll = false`
*   `Enabled = false`
*   `MaxLines = 100`

### Methods

[](#methods-6)

*   `:Clear()`
*   `:AppendText(...)`
*   `:UpdateLineNumbers()`
*   `:UpdateScroll()`
*   `:SetText(Value: string)`

### Example

[](#example-6)

```lua
local Console = Tab:Console({
	Text = "Console example",
	ReadOnly = true,
	Border = false,
	Fill = true,
	RichText = true,
	Enabled = true, 
	AutoScroll = true,
	MaxLines = 50
})

Tab:Button({ --// Toggle to enable the console
	Text = "Pause",
	Callback = function(self)
		local Paused = shared.Pause
		Paused = not (Paused or false)
		shared.Pause = Paused
		
		self.Text = Paused and "Paused" or "Pause"
		Console.Enabled = not Paused
	end,
})

spawn(function()
	while wait() do
		Console:AppendText( --// Passed parameters will be concatenated 
			`<font color="rgb(240, 40, 10)">[Random Math]</font>`, 
			math.random()
		)
	end
end)
```

# Buttons

[](#buttons)

### Properties

[](#properties-5)

*   `Text = string` (Roblox property)
*   `Callback = function`

### Methods

[](#methods-7)

*   `:FireCallback(...)`
*   `:SetCallback(Callback: function)`

### Example

[](#example-7)

```lua
Tab:Button({
	Text = "Enter",
	Callback = function(self)
		print("Hello world from", self.Name)
	end,
})
```

# Rows

[](#rows)

### Properties

[](#properties-6)

*   `Spacing = int`

### Methods

[](#methods-8)

*   `:Fill()`

### Example

[](#example-8)

```lua
local ButtonsRow = Tab:Row()
for i = 1,5 do
	ButtonsRow:Button({
		Text = "Hello"
	})
end
ButtonsRow:Fill()
```

# Labels

[](#labels)

### Properties

[](#properties-7)

*   `Text = string` (Roblox property)
*   `RichText = false` (Roblox property)
*   `TextWrapped = false` (Roblox property)

### Example

[](#example-9)

```lua
Tab:Label({
	Text = "Hello from Depso's ImGui!"
})
```

# Separators

[](#separators)

### Properties

[](#properties-8)

*   `Text = string` (Roblox property)

### Example

[](#example-10)

```lua
Tab:Separator({
	Text = "Console Example:"
})
Tab:Separator()
```

# Collapsing headers

[](#collapsing-headers)

### Properties

[](#properties-9)

*   `Title = string`
*   `NoAnimation = false`
*   `Open = false`
*   `Image = string` (Example: rbxassetid://6403436054)

### Example

[](#example-11)

```lua
local Header = Tab:CollapsingHeader({
	Title = "Click me"
})
Header:Label({
	Text = "Boo! 👻"
})
```

# TreeNodes

[](#treenodes)

Inherited methods and properties from a [CollapsingHeader](#collapsing-headers)

### Example

[](#example-12)

```lua
local TreeNode = Tab:TreeNode({
	Title = "Tree node",
})

TreeNode:Label({
	Text = "Hello from Depso's ImGui!"
})
```

# Images

[](#images)

### Properties

[](#properties-10)

*   `Image = int/string`
*   `Callback = function`

### Methods

[](#methods-9)

*   `:FireCallback(...)`
*   `:SetCallback(Callback: function)`

### Example

[](#example-13)

```lua
Tab:Image({
	Image = 8825666803,
	Ratio = 16 / 9,
	AspectType = Enum.AspectType.FitWithinMaxSize,
	Size = UDim2.fromScale(1, 1)
})
```

# Tables

[](#tables)

### Properties

[](#properties-11)

*   `Border = true`
*   `Fill = false`
*   `RowBackground = false`
*   `RowsFill = false`
*   `Align = "Center"` (Enum.VerticalAlignment)

### Methods

[](#methods-10)

*   `:ClearRows()`
*   `:UpdateRows()`

:CreateRow()

### Methods

[](#methods-11)

*   `:CreateColumn()`
*   `:UpdateColumns()`

### Example

[](#example-14)

```lua
local Table = Tab:Table({
	RowBackground = true,
	Border = true,
	RowsFill = false,
	Size = UDim2.fromScale(1, 0)
})

coroutine.wrap(function()
	local Rows = 10
	local random = Random.new()
	while wait(1) do
		Table:ClearRows()
		
		for i = 1,Rows do
			local Row = Table:CreateRow()

			local Columns = random:NextInteger(1, 8)
			for x = 1, Columns do
				local Column = Row:CreateColumn()
				Column:Label({
					Text = `#{x}`
				})
			end
		end
	end
end)()
```

# Combos/Dropdowns

[](#combosdropdowns)

### Properties

[](#properties-12)

*   `Placeholder = string`
*   `Callback = function`
*   `Items = Dict/Array`
*   `NoAnimation = false`
*   `Value = string` (Previously .Selected)

### Methods

[](#methods-12)

*   `:SetOpen(Open: boolean)`
*   `:SetValue(Item: string)`
*   `:GetValue()`
*   `:FireCallback(...)`
*   `:SetCallback(Callback: function)`

### Example

[](#example-15)

```lua
Tab:Combo({
	Selected = "Car", --// Cancels Placeholder 
	Label = "Vehicle",
	Items = {
		"Car",
		"Bus",
		"Train",
		"Plane",
		"Boat"
	},
	Callback = function(self, Value)
		print("Selected:", Value)
	end,
})

Tab:Combo({
	Placeholder = "Select object",
	Label = "Food",
	Items = {
		["Apple"] = "Good",
		["Banana"] = "Bad",
		["Mango"] = "Okay"
	},
	Callback = function(self, Value)
		print("Selected:", Value, "Value:", self.Items[Value])
	end,
})
```

# Modals

[](#modals)

### Properties & Methods

[](#properties--methods)

Inherited properties from a [Window](#Windows)  
Inherited methods from a [Tab](#Tabs)

### Example

[](#example-16)

```lua
local ModalWindow = ImGui:CreateModal({ --// Returns a Tab class
	Title = "Modal Example",
	AutoSize = "Y"
})

ModalWindow:Label({
	Text = "Hello, this is a modal."
})
ModalWindow:Separator()

ModalWindow:Button({
	Text = "Okay",
	Callback = function()
		ModalWindow:Close()
	end,
})
```

### Toggle table of contents Pages 3

*   Loading
    
    [Home](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki)
    
*   Loading
    
    [Elements](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements)
    
    *   [Sliders](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#sliders)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example)
    *   [Progress sliders](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#progress-sliders)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-1)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-1)
    *   [Progress bar](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#progress-bar)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-2)
    *   [Checkboxes](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#checkboxes)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-1)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-3)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-2)
    *   [Radio Buttons](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#radio-buttons)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-3)
    *   [Viewports](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#viewports)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-2)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-4)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-4)
    *   [Keybinds](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#keybinds)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-3)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-5)
    *   [Example:](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-5)
    *   [Console](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#console)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-4)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-6)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-6)
    *   [Buttons](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#buttons)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-5)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-7)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-7)
    *   [Rows](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#rows)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-6)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-8)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-8)
    *   [Labels](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#labels)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-7)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-9)
    *   [Separators](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#separators)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-8)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-10)
    *   [Collapsing headers](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#collapsing-headers)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-9)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-11)
    *   [TreeNodes](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#treenodes)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-12)
    *   [Images](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#images)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-10)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-9)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-13)
    *   [Tables](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#tables)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-11)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-10)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-11)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-14)
    *   [Combos/Dropdowns](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#combosdropdowns)
    *   [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties-12)
    *   [Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#methods-12)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-15)
    *   [Modals](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#modals)
    *   [Properties & Methods](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#properties--methods)
    *   [Example](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Elements#example-16)
    
*   Loading
    
    [Properties](/web/20250209112416/https://github.com/depthso/Roblox-ImGUI/wiki/Properties)
    

##### Clone this wiki locally

## Footer

[](https://web.archive.org/web/20250209112416/https://github.com/ "GitHub")© 2025 GitHub, Inc.

### Footer navigation

*   [Terms](https://web.archive.org/web/20250209112416/https://docs.github.com/site-policy/github-terms/github-terms-of-service)
*   [Privacy](https://web.archive.org/web/20250209112416/https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
*   [Security](https://web.archive.org/web/20250209112416/https://github.com/security)
*   [Status](https://web.archive.org/web/20250209112416/https://www.githubstatus.com/)
*   [Docs](https://web.archive.org/web/20250209112416/https://docs.github.com/)
*   [Contact](https://web.archive.org/web/20250209112416/https://support.github.com/?tags=dotcom-footer)
*   Manage cookies
*   Do not share my personal information

You can’t perform that action at this time.