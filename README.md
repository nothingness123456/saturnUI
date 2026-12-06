# Saturn UI

Black and silver UI library for the Saturn hub: a sidebar with folding sections, cards with icon badges,
an Info tab and a Theme card.

## Load

```lua
local Saturn = loadstring(game:HttpGet("https://raw.githubusercontent.com/nothingness123456/saturnUI/main/loader.lua"))()
```

The loader always grabs the newest `Saturn.lua` and keeps a copy in `Saturn/library_cache.lua`, which it
uses if GitHub can't be reached.

## Window, sections and tabs

```lua
local Window = Saturn:CreateWindow({
	Title = "Saturn",
	Subtitle = "Game name",
	FooterRight = "v1.0", -- shown next to the title
	ToggleKey = "RightControl",
	-- Welcome = false, Info = false, MaskName = false to turn those off
})
Window:AddSection("Main")
local Home = Window:AddTab("Home", "house") -- the Info tab is added right after the first tab
Window:AddSection("Farm")
local Farm = Window:AddTab("Farm", "swords")
Saturn:BuildSettingsTab(Window) -- Menu, Theme and Configs, under "Other"
```

## Cards

```lua
local Box = Farm:AddLeftGroupbox("Combat") -- icon picked from the title
local Other = Farm:AddRightGroupbox("Loot", "gift") -- or given
Box:AddToggle("AutoFarm", { Text = "Auto farm", Default = false })
Box:AddSlider("Range", { Text = "Range", Min = 0, Max = 100, Default = 50 })
Box:AddDropdown("Mode", { Text = "Mode", Values = { "A", "B" }, Default = 1 })
Box:AddInput("Name", { Text = "Name", Placeholder = "..." })
Box:AddButton("Start", function() end) -- two buttons in a row share it
Box:AddButton("Stop", function() end)
Box:AddStats({ { "kills", 0 }, { "time", "0m" }, { "gold", 0 } })
```

Icons come from `assets/icons.png` and `assets/icons_extra.png` (Lucide, see `assets/LUCIDE_LICENSE.txt`).
