## Signals

### `workspaces`
Sends a `hyprland_workspaces` signal whenever a workspace gets changed in `Hyprland`\
with the following `signal_data`:
```lua
signal_data: HyprlandWorkspaces

---@alias HyprlandWorkspaces HyprlandWorkspace[]

---@class (exact) HyprlandWorkspace
---@field id number
---@field active boolean

```