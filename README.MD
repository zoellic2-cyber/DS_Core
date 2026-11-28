<div align="center">

# DS_Core v3

**Modern Glass-Sidebar UI Library for Roblox & Mobile Executors (Delta Ready)**

![Version](https://img.shields.io/badge/Version-v3.0-3868be?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Mobile%20%26%20PC-0f172a?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-22c55e?style=for-the-badge)
![Language](https://img.shields.io/badge/Library-Pure%20Lua-f59e0b?style=for-the-badge)

<br />

<img src="https://github.com/user-attachments/assets/e91ae4e0-d553-47b1-a985-3a79a3b76837" alt="DS_Core v3 Vault Intro Animation" width="640" />

</div>

---

## ✨ Features

- **Glass Sidebar & Floating Action Button (FAB):** Smooth collapsible sidebar with animated sliding pill indicator and draggable glowing FAB.
- **Vault Intro Animation:** Built-in resolution-independent vault loading screen with customizable glow color and async loading `Hold` / `Release` hooks.
- **6 Built-in Themes:** `Aurora`, `Ocean`, `Amethyst`, `Ember`, `Slate`, and `Dark` — with live theme switching and saved preferences.
- **Built-in Essential Tabs:** Automatic **Home**, **Search** (live element search with jump-to-highlight), and **Settings** tabs.
- **Configuration Saving:** Automatic JSON saving and loading for Flags, Theme, Glow Color, FAB Position, and Toggle Keybind.
- **Secret Dev Mode:** Tap the script logo **5 times** to permanently unlock the built-in **Dev** tab (Dex, SimpleSpy V3, Cobalt, Hydroxide, Infinite Yield, Console Copier, and Quick URL Runner).
- **Mobile & PC Friendly:** Engineered for touch screens (Delta Android) and desktop keyboards alike.

---

## 📸 Interface & Animations Preview

<div align="center">

### Main Glass UI (Aurora Theme)
<img src="https://github.com/user-attachments/assets/01b9b3ce-544d-43dd-b68f-ca28320a3c3a" alt="DS_Core v3 Main UI" width="760" />

<br />

### Collapsible Sidebar & Smooth Transitions
<img src="https://github.com/user-attachments/assets/fa99bec9-70a8-45a4-baa2-afde16de4226" alt="DS_Core v3 Collapsible Sidebar" width="680" />

<br />

### 6 Built-in Themes
<img src="https://github.com/user-attachments/assets/8d96981b-9633-4926-8df3-354172c3247f" alt="DS_Core v3 Built-in Themes" width="800" />

</div>

---

## 🚀 Quick Start

### Option 1: Load via GitHub Pages / Raw URL (Recommended)
```lua
local DS_Core = loadstring(game:HttpGet("https://zoellic2-cyber.github.io/DS_Core/DS_Core_v3.lua"))()
```

### Option 2: Load Directly via GitHub Raw
```lua
local DS_Core = loadstring(game:HttpGet("https://raw.githubusercontent.com/zoellic2-cyber/DS_Core/main/DS_Core_v3.lua"))()
```

### Option 3: Load Locally from Delta Workspace
Place `DS_Core_v3.lua` inside your executor's `Workspace` folder:
```lua
local DS_Core = loadfile("DS_Core_v3.lua")()
```

---

## 🪟 Creating a Window

```lua
local Window = DS_Core:CreateWindow({
    Name = "My Script Hub",
    Subtitle = "Clean & Fast Glass UI",
    Version = "v1.0",
    ScriptImage = nil, -- Optional: "rbxassetid://1234567890"
    GlowColor = Color3.fromRGB(255, 40, 40),
    Theme = "Aurora", -- Aurora, Ocean, Amethyst, Ember, Slate, Dark
    Intro = true,
    IntroMinTime = 2.2,
    LoadTimeout = 30,
    ToggleUIKeybind = "K",
    EnableLucide = false, -- Set true to use Lucide icon names
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "DS_Core",
        FileName = "MyScriptHub"
    }
})
```

### Window Options

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Name` | `string` | `"DS Script"` | Main title shown in the sidebar and Home tab. |
| `Subtitle` | `string` | `""` | Subtitle displayed on the Home tab. |
| `Version` | `string` | `""` | Version tag shown under the title. |
| `ScriptImage` | `string \| number \| nil` | `nil` | Custom logo asset ID (`"rbxassetid://..."` or number). Uses initials if `nil`. |
| `GlowColor` | `Color3` | `rgb(255, 40, 40)` | Glow color for the Vault Intro, Home Hero, and FAB. |
| `Theme` | `string` | `"Aurora"` | Initial theme: `Aurora`, `Ocean`, `Amethyst`, `Ember`, `Slate`, or `Dark`. |
| `Intro` | `boolean` | `true` | Enables or skips the Vault loading animation. |
| `IntroMinTime` | `number` | `2.2` | Minimum duration (seconds) the intro stays visible. |
| `LoadTimeout` | `number` | `30` | Failsafe timeout (seconds) if a loading hold is never released. |
| `ToggleUIKeybind` | `string` | `"K"` | Keyboard key to toggle the window open/closed. |
| `EnableLucide` | `boolean` | `false` | Allows using Lucide icon names (e.g., `"home"`, `"flame"`) for tabs. |
| `ConfigurationSaving` | `table` | `{Enabled = false}` | Saves/loads Flags and UI preferences to JSON in `Workspace`. |

---

## 📑 Creating Tabs

```lua
local MainTab = Window:CreateTab("Main", "⚡")
local VisualTab = Window:CreateTab("Visuals", "👁️")
```

- **Icons supported:** Emoji (`"⚡"`), Roblox Asset ID (`"rbxassetid://123456"` or `123456`), or Lucide icon names (`"shield"`) when `EnableLucide = true`.

---

## 🧩 UI Elements

### Section & Divider
```lua
MainTab:CreateSection("Player Controls")
MainTab:CreateDivider()
```

### Button
```lua
local MyButton = MainTab:CreateButton({
    Name = "Reset Character",
    Danger = false, -- Set true for red danger text
    Callback = function()
        print("Button clicked!")
    end,
})

MyButton:Set("Character Reset!")
```

### Toggle
```lua
local MyToggle = MainTab:CreateToggle({
    Name = "Auto Farm",
    CurrentValue = false,
    Flag = "AutoFarmToggle",
    Callback = function(Value)
        print("Auto Farm:", Value)
    end,
})

MyToggle:Set(true)
```

### Slider
```lua
local SpeedSlider = MainTab:CreateSlider({
    Name = "WalkSpeed",
    Range = {16, 120},
    Increment = 1,
    Suffix = "studs/s",
    CurrentValue = 16,
    Flag = "WalkSpeedSlider",
    Callback = function(Value)
        print("WalkSpeed:", Value)
    end,
})

SpeedSlider:Set(50)
```

### Dropdown (Single & Multi-Select)
```lua
local EspDropdown = VisualTab:CreateDropdown({
    Name = "ESP Mode",
    Options = {"Box", "Name", "Tracer", "Health"},
    CurrentOption = {"Box"},
    MultipleOptions = true,
    Flag = "EspMode",
    Callback = function(Selected)
        print("Selected:", table.concat(Selected, ", "))
    end,
})

EspDropdown:Refresh({"Box", "Chams", "Distance"})
EspDropdown:Set({"Box", "Chams"})
```

### Input
```lua
local TargetInput = MainTab:CreateInput({
    Name = "Target Player",
    CurrentValue = "",
    PlaceholderText = "Enter username...",
    RemoveTextAfterFocusLost = false,
    Flag = "TargetPlayer",
    Callback = function(Text)
        print("Input:", Text)
    end,
})

TargetInput:Set("Roblox")
```

### Keybind
```lua
local FlyBind = MainTab:CreateKeybind({
    Name = "Toggle Fly",
    CurrentKeybind = "F",
    HoldToInteract = false,
    Flag = "FlyKeybind",
    Callback = function(State)
        print("Fly key triggered:", State)
    end,
    OnChanged = function(NewKey)
        print("Keybind changed to:", NewKey)
    end,
})

FlyBind:Set("G")
```

### Color Picker
```lua
local EspColor = VisualTab:CreateColorPicker({
    Name = "ESP Color",
    Color = Color3.fromRGB(80, 160, 255),
    Flag = "EspColor",
    Callback = function(Color)
        print("New Color:", Color)
    end,
})

EspColor:Set(Color3.fromRGB(255, 100, 100))
```

### Label & Paragraph
```lua
local StatusLabel = MainTab:CreateLabel("Status: Idle")
StatusLabel:Set("Status: Running")

local InfoParagraph = MainTab:CreateParagraph({
    Title = "Welcome",
    Content = "Configure your features below. Settings save automatically."
})
InfoParagraph:Set({
    Title = "Updated",
    Content = "New information loaded."
})
```

---

## 🔔 Notifications & Window Controls

```lua
Window:Notify({
    Title = "Success",
    Content = "Script loaded and ready!",
    Duration = 4
})

Window:OnLoaded(function()
    print("Intro finished and config loaded!")
end)

Window:OnDestroy(function()
    print("Cleaning up script...")
end)

Window:Open()
Window:Close()
Window:Toggle()
Window:SetTheme("Dark")
Window:SetGlowColor(Color3.fromRGB(0, 200, 255))
Window:SaveConfiguration()
Window:LoadConfiguration()
Window:Destroy()
```

### Holding the Vault Intro (Async Loading)
```lua
Window:Hold("fetching_data")
Window:SetLoadingText("Loading Data")

-- ... your async setup ...

Window:Release("fetching_data")
```

---

## 🛠️ Secret Dev Mode

DS_Core v3 includes a hidden **Dev** tab built for script developers:

<div align="center">
<img src="https://github.com/user-attachments/assets/49e36601-35d5-4a6e-a117-be73f5e8971c" alt="DS_Core v3 Secret Dev Tab" width="760" />
</div>

1. Open the **Home** tab and tap the **Script Logo 5 times** in a row.
2. The **Dev** tab unlocks and is **permanently saved** to `DS_Core/_dev_unlocked.json`.
3. Includes one-tap launchers for **Dex Explorer**, **SimpleSpy V3**, **Cobalt**, **Hydroxide**, **Infinite Yield**, **Console Log Copier**, **Rejoin Server**, and a **Quick URL Runner**.
