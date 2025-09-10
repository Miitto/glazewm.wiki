<!-- Markdown Linter config to fix MD013 and MD012 disagreeing with the formatter -->
<!-- markdownlint-configure-file { "MD013": false, "MD012": false } -->

# GlazeWM Commands

<!-- TODO: This might get duplicated in the CLI docs, consider linking in future -->

<hr />
<details>
<summary>How to read CLI templates</summary>
A command template is used to show possible arguments, their formats, and which arguments are required vs optional.

Anything in `<angle_brackets>` is a placeholder for a value you need to provide. Do not include the angle brackets when using the command. The text inside the angle brackets describes what kind of value is expected.

Anything in `[square_brackets]` is optional. You can choose to include it or not. Otherwise, it is the same as a value in angle brackets.

If the text in either type of brackets ends with `...`, it means you can provide multiple values of that type. For example, the `adjust-borders` template:

```bash
adjust-borders --<direction> <length_value> [--<direction> <length_value>...]
```

means that you must start with the exact text `adjust-borders`, at least one `--<direction> <length_value>` pair, and then you can optionally provide more `--<direction> <length_value>` pairs.

Each `--<direction> <length_value>` pair consists of a mandatory direction flag (e.g. `--top`, `--left`, etc.) followed by a mandatory length value (e.g. `10px`, `5%`, etc.). What each of those values can be will be described in the command's documentation.

</details>
<hr />

Commands in GlazeWM are executed by various items in the config, such as keybindings and startup/shutdown commands. They can also be run manually by passing the `command` (can be shortened to `c`) argument to the GlazeWM binary:

```bash
glazewm command <command_name> [args...]
```

When using commands via the shell, you can optionally pass in an `id` parameter to specify which container to run the command on. If no `id` is provided, the command will run on the currently focused container. Container IDs will be returned from most commands, or can be queried using the `query` CLI argument.

```bash
glazewm command --id <container_id> <command_name> [args...]
```

When using a command in the config, you omit the `glazewm command` part and just use the command name and its arguments, e.g.:

```bash
general:
  startup_commands:
    - <command_name> [args...]
```

References to "the target" throughout this page will refer to the focused window unless overridden by the `id` parameter from a CLI command. A reference to "target window" states that the command must target a window specifically, or an error will be returned.

## Adjust Borders

```bash
adjust-borders --<direction> <length_value> [--<direction> <length_value>...]
```

Where `<direction>` can be:

- `top`
- `bottom`
- `left`
- `right`

> Also see [[LengthValues]]

Sets the "border" size of the specified edge(s) of the target window. The size of this border will be added to the window's size when tiling without affecting the overall tiling layout.

Given a scenario where there are two windows tiled side-by-side with an inner gap of `5px`, if you set the right border of the left window to be `10px` (`adjust-borders --right 10px` with the left window focused), it will grow to the right, overlapping the left edge of the right window by `5px` (`10px` minus the inner gap). The right window will remain unaffected.

## Close

```bash
close
```

Closes the target window.

## Focus

```bash
focus <focus_target>
```

Only one focus target can be specified at a time. Where `<focus_target>` can be:

### Focus Direction

```bash
focus --direction <direction>
```

Where `<direction>` can be:

- `left`
- `right`
- `up`
- `down`

Moves focus one window in the specified direction, relative to the target.

### Focus Container Id

```bash
focus --container-id <container_id>
```

Focuses the container with the specified ID.

### Focus Workspace In Direction

```bash
focus --workspace-in-direction <direction>
```

Where `<direction>` can be:

- `left`
- `right`
- `up`
- `down`

Focuses the workspace in the specified direction, relative to the target. Can also be thought of as focusing the monitor in the specified direction.

### Focus Workspace

```bash
focus --workspace <workspace_name>
```

Focus the workspace with the specified name. The workspace will be created on the monitor that the target is on if the workspace is not bound to a different monitor.

The workspace name is defined in the [workspace config](Config#Workspaces), and uses the `name` field (not the `display_name` field).

### Focus Monitor

```bash
focus --monitor <monitor_number>
```

Focuses the monitor with the specified number. The monitor number can be found in the OS's settings.

<!-- TODO: idk how mac handles this -->

### Focus Next active workspace

```bash
focus --next-active-workspace
```

Focuses the next active workspace. This cycles forward through the list of workspaces (as defined in the [workspace config](Config#Workspaces)), skipping workspaces that have not been created.

### Focus Previous active workspace

```bash
focus --prev-active-workspace
```

Focuses the previous active workspace. This cycles backward through the list of workspaces (as defined in the `workspaces` config)(as defined in the [workspace config](Config#Workspaces)), skipping workspaces that have not been created.

### Focus Next Workspace

```bash
focus --next-workspace
```

Focuses the next workspace in the list of workspaces (as defined in the [workspace config](Config#Workspaces)). This will create the workspace if it does not already exist.

### Focus Previous Workspace

```bash
focus --prev-workspace
```

Focuses the previous workspace in the list of workspaces (as defined in the [workspace config](Config#Workspaces)). This will create the workspace if it does not already exist.

### Focus Next active workspace on monitor

```bash
focus --next-active-workspace-on-monitor
```

Focuses the next active workspace on the current monitor. This cycles forward through the list of workspaces (as defined in the [workspace config](Config#Workspaces)), skipping workspaces that have not been created or are not on the current monitor.

### Focus Previous active workspace on monitor

```bash
focus --prev-active-workspace-on-monitor
```

Focuses the previous active workspace on the current monitor. This cycles backward through the list of workspaces (as defined in the [workspace config](Config#Workspaces)), skipping workspaces that have not been created or are not on the current monitor.

### Focus Recent Workspace

```bash
focus --recent-workspace
```

Focuses the most recently focused workspace that is not the current workspace.

## Ignore

```bash
ignore
```

Ignores the target window, removing it from the window management system. The window will not be tiled, moved, or affected by any other commands. It will also not affect any other windows. TLDR: The window will no longer exist to GlazeWM.

## Move

```bash
move <move_target>
```

Only one move target can be specified at a time. Where `<move_target>` can be:

### Move in Direction

```bash
move --direction <direction>
```

Where `<direction>` can be:

- `left`
- `right`
- `up`
- `down`

Moves the target window one place in the specified direction relative to the target. This can cause the window to move to a workspace on a different monitor if the window is moved off the edge of the current monitor.

### Move to Workspace In Direction

```bash
move --workspace-in-direction <direction>
```

Where `<direction>` can be:

- `left`
- `right`
- `up`
- `down`

Moves the target window to the workspace in the specified direction, relative to the target.

### Move to Workspace

```bash
move --workspace <workspace_name>
```

Moves the target window to the workspace with the specified name. The workspace will be created on the monitor that the target is on if the workspace is not bound to a different monitor.

The workspace name uses the `name` field (not the `display_name` field) in the [workspace config](Config#Workspaces).

### Move to Next active workspace

```bash
move --next-active-workspace
```

Moves the target window to the next active workspace. This cycles forward through the list of workspaces (as defined in the [workspace config](Config#Workspaces)), skipping workspaces that have not been created.

### Move to Previous active workspace

```bash
move --prev-active-workspace
```

Moves the target window to the previous active workspace. This cycles backward through the list of workspaces (as defined in the [workspace config](Config#Workspaces)), skipping workspaces that have not been created.

### Move to Next Workspace

```bash
move --next-workspace
```

Moves the target window to the next workspace in the list of workspaces (as defined in the [workspace config](Config#Workspaces)). This will create the workspace if it does not already exist.

### Move to Previous Workspace

```bash
move --prev-workspace
```

(as defined in the [workspace config](Config#Workspaces)). This will create the workspace if it does not already exist.

### Move to Next active workspace on monitor

```bash
move --next-active-workspace-on-monitor
```

Moves the target window to the next active workspace on the current monitor. This cycles forward through the list of workspaces (as defined in the [workspace config](Config#Workspaces)), skipping workspaces that have not been created or are not on the current monitor.

### Move to Previous active workspace on monitor

```bash
move --prev-active-workspace-on-monitor
```

Moves the target window to the previous active workspace on the current monitor. This cycles backward through the list of workspaces (as defined in the [workspace config](Config#Workspaces)), skipping workspaces that have not been created or are not on the current monitor.

### Move to Recent Workspace

```bash
move --recent-workspace
```

Moves the target window to the most recently focused workspace that is not the current workspace.

## Move Workspace

```bash
move-workspace --direction <direction>
```

Where `<direction>` can be:

- `left`
- `right`
- `up`
- `down`

Moves the target workspace to the monitor in the specified direction, relative to the target.

## Position

```bash
position <position_target>
```

Moves the target window to a location depending on the specified position target. Only one position target can be specified at a time.

The command has no effect if the target window is not floating.

Where `<position_target>` can be:

### Centered

```bash
position --centered
```

Centers the target window on the target's current screen.

### X-Y Position

```bash
position [--x <x_position>] [--y <y_position>]
```

Where `<x_position>` and `<y_position>` are absolute coordinates within screen space. In a multi-monitor setup, the monitors create a rectangular space where the top-left corner of the top-left most monitor is `0,0`.

In a scenario where there are two `1920x1080` monitors side-by-side, the left monitor's top-left corner is `0,0` and the right monitor's top-left corner is `1920,0`.

This command can be used to position a window at a location that is not on either monitor. A quick way to recover the window is to use the `position --centered` command.

## Resize

```bash
resize <[--width <length_value>] [--height <length_value>]>
```

> See [[LengthValues]]

Resizes the target window by the specified width and/or height delta. A positive value increases the size, while a negative value decreases the size. If the window is tiled, this will either grow or shrink neighboring windows to accommodate the size change.

To set the size absolutely, see [size](Commands#size).

At least one of `--width` or `--height` must be provided.

## Set Floating

```bash
set-floating [--shown-on-top=<bool>] [--centered=<bool>] [--x-pos <int>] [--y-pos <int>] [--width <length_value>] [--height <length_value>]
```

Sets the target window to be floating. Arguments can be given to override the default initial floating window properties.

> See [[LengthValues]]

- `--shown-on-top=<bool>`: Whether the window should be shown on top of other windows when it is set to floating. Defaults to the value given in the [config](Config#floating-show-on-top)
- `--centered=<bool>`: Whether the window should be centered on the current screen when it is set to floating. Each axis can be overridden by `x-pos` and `y-pos`. Defaults to the value given in the [config](Config#centered)
- `--x-pos <int>`: The x position of the window when it is set to floating. This overrides centering on the x axis if `--centered` is true. The position is in absolute screen coordinates.
- `--y-pos <int>`: The y position of the window when it is set to floating. This overrides centering on the y axis if `--centered` is true. The position is in absolute screen coordinates.
- `--width <length_value>`: The width of the window when it is set to floating.
- `--height <length_value>`: The height of the window when it is set to floating.

## Set Fullscreen

```bash
set-fullscreen [--shown-on-top=<bool>] [--maximized=<bool>]
```

Sets the target window to be fullscreen. Arguments can be given to override the default initial fullscreen window properties.

- `--shown-on-top=<bool>`: Whether the window should be shown on top of other windows when it is set to fullscreen. Defaults to the value given in the [config](Config#fullscreen-show-on-top)
- `--maximized=<bool>`: Whether the window should be maximized instead of being fullscreen'ed normally. Defaluts to the value given in the [config](Config#maximized).

## Set Minimized

```bash
set-minimized
```

Sets the target window to be minimized.

## Set Tiling

```bash
set-tiling
```

Sets the target window to be tiled.

## Set Titlebar Visibility

```bash
set-titlebar-visibility --visibility <visibility>
```

Where `<visibility>` can be:

- `shown`: Show the titlebar
- `hidden`: Hide the titlebar

Sets the titlebar visibility of the target window.

## Set Transparency

```bash
set-transparency <[--opacity <float>] [--opacity-delta <float>]>
```

Sets the transparency of the target window. One and only one of the two arguments must be provided.

- `--opacity <float>`: Sets the opacity of the target window to the specified value. The value must be between `0.0` (fully transparent) and `1.0` (fully opaque).
- `--opacity-delta <float>`: Adjusts the opacity of the target window by the specified delta. The delta can be positive (to increase opacity) or negative (to decrease opacity). The resulting opacity will be clamped between `0.0` and `1.0`.

## Shell Exec

```bash
shell-exec [--hide-window] <command> [args...]
```

Executes the specified shell command. The command is run asynchronously, so the window manager will not wait for it to finish before continuing. The spawned command will inherit the environment of the GlazeWM process, which will be the environment of the system at the time that GlazeWM was launched. To update the environment for spawned commands, restart GlazeWM.

`--hide-window` can be used to hide the terminal window that is created by the command. This is useful for commands that are run in the background and do not need a visible window, or when launching applications where a terminal window persists after the application has launched.

`command` and any trailing `args` are the command to run and its arguments. The command will be spawned with the user's default shell (usually `Powershell` on Windows).

## Size

```bash
size <[--width <length_value>] [-height <length_value>]>
```

Sets the size of the target window to the specified width and/or height. If the window is tiled, this will either grow or shrink neighboring windows to accommodate the size change. To set the size relative to the current size, see [resize](Commands#resize).

At least one of `--width` or `--height` must be provided.

## Toggle Floating

```bash
toggle-floating [--shown-on-top=<bool>] [--centered=<bool>]
```

If the target window is floating, it will be returned to its previous state (or tiling, if there is no previous state). If the target window is not floating, it will be set to floating.

Arguments can be given to override the default initial floating window properties when toggling to floating:

- `shown-on-top`: Whether the window should be shown on top of other windows when it is set to floating. Defaults to the value given in the [config](Config#floating-show-on-top)
- `centered`: Whether the window should be centered on the current screen when it is set to floating. Defaults to the value given in the [config](Config#centered)

## Toggle Fullscreen

```bash
toggle-fullscreen [--shown-on-top=<bool>] [--maximized=<bool>]
```

If the target window is fullscreen, it will be returned to its previous state (or tiling, if there is no previous state). If the target window is not fullscreen, it will be set to fullscreen.

Arguments can be given to override the default initial fullscreen window properties when toggling to fullscreen:

- `shown-on-top`: Whether the window should be shown on top of other windows when it is set to fullscreen. Defaults to the value given in the [config](Config#fullscreen-show-on-top)
- `maximized`: Whether the window should be maximized instead of being fullscreen'ed normally. Defaults to the value given in the [config](Config#maximized)

## Toggle Minimized

```bash
toggle-minimized
```

If the target window is minimized, it will be restored. If the target window is not minimized, it will be minimized.

## Toggle Tiling

```bash
toggle-tiling
```

If the target window is tiled, it will be returned to its previous state (or floating, if there is no previous state). If the target window is not tiling, it will be set to tiled.

## Toggle Tiling Direction

```bash
toggle-tiling-direction
```

Toggles the tiling direction between horizontal and vertical.

## Set Tiling Direction

```bash
set-tiling-direction --tiling-direction <direction>
```

Where `<direction>` can be:

- `horizontal`
- `vertical`

Sets the tiling direction.

## Wm Cycle Focus

```bash
wm-cycle-focus [--omit-floating] [--omit-fullscreen] [--omit-minimized] [--omit-tiling]
```

Cycles the current focus between floating, fullscreen, minimized, and tiling windows. By default, all window types are included in the cycle. Any of the `--omit-<window_type>` flags can be used to exclude a specific window type from the cycle.

## Wm Disable Binding Mode

```bash
wm-disable-binding-mode --name <binding_mode_name>
```

Disables the specified binding mode, if it is currently enabled.

`<binding_mode_name>` is the name of the binding mode to disable, as defined in the config under [binding modes](Config#binding-modes).

## Wm Enable Binding Mode

```bash
wm-enable-binding-mode --name <binding_mode_name>
```

Enables the specified binding mode, if it is not already enabled.

`<binding_mode_name>` is the name of the binding mode to enable, as defined in the config under [binding modes](Config#binding-modes).

## Wm Exit

```bash
wm-exit
```

Shuts down GlazeWM.

## Wm Redraw

```bash
wm-redraw
```

Redraws all windows. This can be useful if windows are not rendering correctly, or are not in the correct position.

## Wm Reload Config

```bash
wm-reload-config
```

Hot-reloads the GlazeWM config file. This will apply any changes made to the config file without needing to restart GlazeWM.

## Wm Toggle Pause

```bash
wm-toggle-pause
```

Toggles the paused state of GlazeWM. When paused, GlazeWM will not manage windows, meaning no tiling, moving, or resizing will occur. This can be useful for temporarily disabling window management without fully exiting GlazeWM. The only keybindings that will still work are those that control the paused state (e.g. the keybinding to toggle pause).
