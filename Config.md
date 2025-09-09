<!-- Markdown Linter config to fix MD013 and MD012 disagreeing with the formatter -->
<!-- markdownlint-configure-file { "MD013": false, "MD012": false } -->

# GlazeWM Config

GlazeWM uses a [YAML](https://en.wikipedia.org/wiki/YAML) file for its configuration. The default location for this file is `~/.glzr/glazewm/config.yaml` (with the `~` symbol representing your home directory: `C:/Users/<Your username>/` on windows for example).

## Changing the config location

GlazeWM can be started with the `--config` argument to specify a different config file location. E.g.

```bash
glazewm start --config="<PATH_TO_CONFIG>"
```

Or the `GLAZEWM_CONFIG_PATH` environment variable can be set to the path of the config file. E.g. in PowerShell:

```bash
setx GLAZEWM_CONFIG_PATH "<PATH_TO_CONFIG>"
glazewm start
```

## General

General settings for GlazeWM.

```yaml
general:
  #...
```

### Cursor Jump

Controls whether the cursor should jump to follow focus, and if it should follow window or monitor focus.

If enabled, the cursor will jump to the center of the specified target when _focus changes due to a window manager action_ (e.g. moving focus in a direction, changing workspaces, etc.). **Alt-Tab and clicking on a window will not trigger a cursor jump.**

#### Trigger

- `window_focus` will jump the cursor to the center of the newly focused window.
- `monitor_focus` will jump the cursor to the center of the monitor containing the newly focused window if the newly focused window is on a different monitor to the last focused window.

```yaml
general:
  cursor_jump:
    enabled: true
    trigger: "window_focus"
```

### Focus follows cursor

Controls whether focus will be transferred to a window when the cursor moves over it.

This setting can make it difficult to interact with floating windows such as popups, as the window behind them may steal focus away from them.

```yaml
general:
  focus_follows_cursor: false
```

### Toggle workspace on refocus

Controls whether refocusing the currently focused workspace will toggle to the previously focused workspace. E.g. if you switch from workspace 1 to workspace 2, then attempt to focus workspace 2 again, it will instead return you to workspace 1.

```yaml
general:
  toggle_workspace_on_refocus: false
```

### Startup commands

Contains WM commands to run when GlazeWM starts up. These commands are formatted as a list of strings where each will be executed in order.

By default this is used to start `zebar` via `shell-exec`. E.g.

```yaml
general:
  startup_commands: ["shell-exec zebar"]
```

This can take any WM command, so you could switch to a specific workspace on startup, e.g.

```yaml
general:
  startup_commands: ["focus --workspace 3"]
```

The list of commands can also be formatted over multiple lines for readability, e.g.

```yaml
general:
  startup_commands:
    - "shell-exec zebar"
    - "focus --workspace 3"
```

### Shutdown commands

Contains WM commands to run when GlazeWM is shutting down. These commands are formatted as a list of strings where each will be executed in order.

By default this contains the command to stop `zebar` via `shell-exec`. E.g.

```yaml
general:
  shutdown_commands: ["shell-exec taskkill /IM zebar.exe /F"]
```

### Config reload commands

Contains WM commands to run when GlazeWM's config is reloaded. These commands are formatted as a list of strings where each will be executed in order.

By default this is empty.

```yaml
general:
  config_reload_commands: []
```

### Hide Method

The method used to hide windows when switching between workspaces. Values can be:

- `cloak`: Recommended, hides windows with no animation. This is the default and preferred method.
- `hide`: Hides windows with a brief animation. Legacy method for v3.5 and earlier.

```yaml
general:
  hide_method: "cloak"
```

### Show all in taskbar

Whether to show windows from all workspaces in the taskbar. If false, only windows from the current workspace will be shown.

```yaml
general:
  show_all_in_taskbar: false
```

## Gaps

Controls the spacing between and around tiling windows.

```yaml
gaps:
  #...
```

### Scale with DPI

Whether gaps should scale with the system DPI. If true, gaps will be scaled based on the monitors DPI, so that they appear the same size on screens with different DPIs. Should probably be left enabled unless you have a specific reason to disable it.

```yaml
gaps:
  scale_with_dpi: true
```

### Inner gap

Accepts a [length value](LengthValues.md) defining the size of the gap between adjacent tiling windows.

```yaml
gaps:
  inner_gap: "5px"
```

### Outer gap

Takes a rectangle of [length values](LengthValues.md) (`top`, `bottom`, `left` and `right`) defining the size of the gap between tiling windows and the edge of the screen.

If you are using a 3rd party panel or taskbar that does not reserve it's own space (as the windows taskbar does), you may want to increase a value to prevent tiling windows from overlapping it. The default `zebar` config has a height of `40px` at the top of the screen, so the example below uses a `top` gap of `45px` to leave a small margin in addition to the height of the bar.

```yaml
gaps:
  outer_gap:
    top: "45px"
    bottom: "5px"
    left: "5px"
    right: "5px"
```

### Single window outer gap

An outer gap applied when there is only a single tiling window on the workspace. E.g. this can be used to remove the outer gap when there is only one window. Again remember to reserve space for any 3rd party panels or taskbars you may be using.

```yaml
gaps:
  single_window_outer_gap:
    top: "40px"
    bottom: "0px"
    left: "0px"
    right: "0px"
```

## Window Effects

Visual effects applied to windows.

Contains a window effect config section for the `focused_window`, and `other_windows`.

```yaml
window_effects:
  focused_window:
    #...
  other_windows:
    #...
```

### Border

Whether and what border color to apply to the focused window. Colors should be in hex format: `#RRGGBB`.

```yaml
window_effects:
  focused_window: # or `other_windows`
    border:
      enabled: true
      color: "#FF0000"
```

YAML variables can also be used for colors, e.g.

```yaml
lavender: &lavender "#b4befe" # Catppuccin mocha lavender color

window_effects:
  focused_window: # or `other_windows`
    border:
      enabled: true
      color: *lavender
```

### Hide title bar

Whether to hide the title bar for windows. This can cause rendering issues with some applications, so it is disabled by default.

```yaml
window_effects:
  focused_window: # or `other_windows`
    hide_title_bar: false
```

### Corner style

**NOTE:** Exclusive to windows 11

Set the corner style for windows. `style` values can be:

- `default`
- `square`
- `rounded`
- `small_rounded`

```yaml
window_effects:
  focused_window: # or `other_windows`
    corner_style:
      enabled: true
      style: "square"
```

### Transparency

Sets the transparency level for windows. `opacity` accepts values between `0` (fully transparent) and `1` (fully opaque).

```yaml
window_effects:
  focused_window: # or `other_windows`
    transparency:
      enabled: false
      opacity: 1.0
```

## Window Behavior

Settings that affect how windows behave.

```yaml
window_behavior:
  #...
```

### Initial State

Whether newly created windows should be `tiling` or `floating` by default.

```yaml
window_behavior:
  initial_state: "tiling"
```

### State Defaults

Default settings to apply when a window enters a specific state. This applies for newly created windows and for windows that have changed state with commands such as `set-floating`.

```yaml
window_behavior:
  state_defaults:
    #...
```

#### Floating

##### Centered

Whether newly created floating windows should be centered on the screen.

```yaml
window_behavior:
  state_defaults:
    floating:
      centered: true
```

##### Show on top

Whether floating windows should be set as always on top. Can cause issues with stacked popups.

```yaml
window_behavior:
  state_defaults:
    floating:
      show_on_top: false
```

#### Fullscreen

##### Maximized

Whether to maximize the window if possible. If the window doesn't have a maximize button, then the window will be fullscreen'ed normally instead.

```yaml
window_behavior:
  state_defaults:
    fullscreen:
      maximized: false
```

##### Show on top

Whether fullscreen windows should be set as always on top

```yaml
window_behavior:
  state_defaults:
    fullscreen:
      show_on_top: false
```

## Workspaces

Contains a list of configurations for each workspace. All options except `name` are optional. Commands relating to workspaces refer to a workspace by its `name`.

```yaml
workspaces:
  - name: "1"
    #...
  - name: "2"
    #...
```

### Bind to monitor

Specifies which monitor the workspace should be bound to. This can be useful if you want to dedicate a workspace to a specific monitor. If a workspace is bound to a monitor, it will appear on that monitor when created.

```yaml
workspaces:
  - name: "1"
    bind_to_monitor: 0 # First monitor
  - name: "2"
    bind_to_monitor: 1 # Second monitor
```

### Display name

Sets a display name for the workspace. This will be used by programs such as `zebar` to display the workspace name.

```yaml
workspaces:
  - name: "1"
    display_name: "Web"
  - name: "2"
    display_name: "Code"
```

### Keep alive

If enabled, the workspace will persist even when it has no windows. This can be useful if you want to keep a workspace around for organizational purposes. Defaults to `false` if not specified.

```yaml
workspaces:
  - name: "1"
    keep_alive: true
```

## Window Rules

Allows for commands to be run automatically on certain events, such as when a window is created or focused. Contains a list of window rule configurations.

`commands` is a list of commands to run when the rule is triggered. Each command should be a string.

```yaml
window_rules:
  - commands: [""]
  #...
```

### Match

`match` specifies a list of match criteria for the window rule. If multiple criteria are specified, then any one of them matching will trigger the rule. This is useful for listing multiple applications that should trigger the same rule.

Each match criteria is a combination of:

- `window_process`: The window process name (usually the executable name, e.g. `notepad.exe` or `code.exe`, minus the `.exe` suffix. Task manager can be used to find the process name via the properties of the running process)
- `window_class`: The window class name
- `window_title`: The window title

These match criteria are optional, but at least one must be specified for the rule to be valid. If multiple of these criteria are specified, then all of them must match for the rule to be triggered.

A match criteria can be composed of a single key-value pair of a match type and a string to match against, e.g.

```yaml
window_rules:
  - commands: ["ignore"]
    match:
      - window_process: { equals: "zebar" } # Ignore Zebar

      # Ignores picture-in-picture windows for browsers. Both the window title regex and the window class regex need to match.
      - window_title: { regex: "[Pp]ictue.in.[Pp]icture" }
        window_class: { regex: "Chrome_WidgetWin_1|MozillaDialogClass" }
```

#### Match types

The available match types are:

- `equals`: Must exactly match
- `includes`: Must include the specified string
- `regex`: Must match the specified regular expression
- `not_equals`: Must not exactly match
- `not_regex`: Regular expression must not match

<!-- TODO: Check if not_equals and not_regex are actually snake_case -->

### On

`on` can be used to specify on which event(s) the rule should be triggered. If multiple events are specified, then the rule will be triggered on any of them. This defaults to `["managed", "title_changed"]`.

<!-- TODO: Check what case the events are actually in -->

Available events are:

- `focus`: When a window receives focus
- `manage`: When a window is initially managed by Glaze, usually just after it is created
- `title_change`: When a window's title changes

Example focuses workspace 2 whenever a window is focused for the first time.

```yaml
window_rules:
  - commands: ["focus --workspace 2"]
    on: ["focus"]
```

### Run once

Whether the rule should only be run once per window. If true, the rule will only be run the first time the window matches the criteria. This defaults to `true`.

Example moves the focused window left whenever a window is managed, or a window's title changes.

```yaml
window_rules:
  - commands: ["move --direction left"]
    run_once: false
```

## Binding modes

Binding modes allow for a different set of keybindings to be active temporarily. This can be useful for creating a set of keybindings that are only active when needed, such as for resizing windows.

Contains a list of binding mode configurations, where `name` is mandatory and used to refer to that binding mode.

```yaml
binding_modes:
  - name: "resize"
    #...
  - name: "move"
    #...
```

### Display name

Sets the display name for the binding mode. This will be used by programs such as `zebar` to display the binding mode name.

```yaml
binding_modes:
  - name: "resize"
    display_name: "Resize"
  - name: "move"
    display_name: "Move"
```

### Binding Mode Keybindings

Contains a list of keybinding configurations for the binding mode. For a full keybinding reference, see [Keybindings](#keybindings).

**NOTE**: The binding mode should contain at least one keybinding that exits the binding mode, otherwise you will get stuck in the binding mode.

```yaml
binding_modes:
  - name: "resize"
    keybindings:
      # Press enter/escape to return to default keybindings.
      - commands: ["wm-disable-binding-mode --name resize"]
        bindings: ["escape", "enter"]
      -  #...
```

## Keybindings

Contains a list of keybinding configurations for the default binding mode. Each keybinding configuration contains a list of `commands` to run any of the specified `bindings` are pressed.

`commands` is a list of strings containing the commands to run when the keybinding is activated. When the keybinding is activated, all commands in the list will be run in order, allowing for multiple commands to be run from a single keybinding (e.g. moving a window to a workspace, and then switching to that workspace). For a full command reference, see [Commands](Commands.md).

`bindings` is a list of strings containing the key combinations that will activate the keybinding. Each key combination is a string of keys separated by `+`. E.g. `ctrl+shift+t` for `Ctrl + Shift + T`.

Below is a preliminary list of supported keys. This list may not be exhaustive.

<details>
<summary>Keys list</summary>

| Key                   | Description                                                        |
| --------------------- | ------------------------------------------------------------------ |
| `a` - `z`             | Alphabetical letter keys                                           |
| `0` - `9`             | Number keys                                                        |
| `numpad0` - `numpad9` | Numerical keypad keys                                              |
| `f1` - `f24`          | Function keys                                                      |
| `shift`               | Either left or right SHIFT key                                     |
| `lshift`              | The left SHIFT key                                                 |
| `rshift`              | The right SHIFT key                                                |
| `control`             | Either left or right CTRL key                                      |
| `lctrl`               | The left CTRL key                                                  |
| `rctrl`               | The right CTRL key                                                 |
| `alt`                 | Either left or right ALT key                                       |
| `lalt`                | The left ALT key                                                   |
| `ralt`                | The right ALT key                                                  |
| `lwin`                | The left ⊞ Windows logo key                                        |
| `rwin`                | The right ⊞ Windows logo key                                       |
| `space`               | The spacebar key                                                   |
| `escape`              | The ESCAPE key                                                     |
| `back`                | The BACKSPACE key                                                  |
| `tab`                 | The TAB key                                                        |
| `enter`               | The ENTER key                                                      |
| `left`                | The ← arrow key                                                    |
| `right`               | The → arrow key                                                    |
| `up`                  | The ↑ arrow key                                                    |
| `down`                | The ↓ arrow key                                                    |
| `num_lock`            | The NUM LOCK key                                                   |
| `scroll_lock`         | The SCROLL LOCK key                                                |
| `caps_lock`           | The CAPS LOCK key                                                  |
| `page_up`             | The PAGE UP key                                                    |
| `page_down`           | The PAGE DOWN key                                                  |
| `insert`              | The INSERT key                                                     |
| `delete`              | The DELETE key                                                     |
| `end`                 | The END key                                                        |
| `home`                | The HOME key                                                       |
| `print_screen`        | The PRINT SCREEN key                                               |
| `multiply`            | The `*` key (only on numpad)                                       |
| `add`                 | The `+` key (only on numpad)                                       |
| `subtract`            | The `-` key (only on numpad)                                       |
| `decimal`             | The DEL key (only on numpad)                                       |
| `divide`              | The `/` key (only on numpad)                                       |
| `volume_up`           | The volume up key                                                  |
| `volume_down`         | The volume down key                                                |
| `volume_mute`         | The volume mute key                                                |
| `media_next_track`    | The media next track key                                           |
| `media_prev_track`    | The media prev track key                                           |
| `media_stop`          | The media stop key                                                 |
| `media_play_pause`    | The media play/pause key                                           |
| `oem_semicolon`       | The `;`/`:` key on a US standard keyboard (varies by keyboard)     |
| `oem_question`        | The `/`/`?` key on a US standard keyboard (varies by keyboard)     |
| `oem_tilde`           | The `` ` ``/`~` key on a US standard keyboard (varies by keyboard) |
| `oem_open_brackets`   | The `[`/`{` key on a US standard keyboard (varies by keyboard)     |
| `oem_pipe`            | The `\`/`\|` key on a US standard keyboard (varies by keyboard)    |
| `oem_close_brackets`  | The `]`/`}` key on a US standard keyboard (varies by keyboard)     |
| `oem_quotes`          | The `'`/`"` key on a US standard keyboard (varies by keyboard)     |
| `oem_plus`            | The `=`/`+` key on a US standard keyboard (varies by keyboard)     |
| `oem_comma`           | The `,`/`<` key on a US standard keyboard (varies by keyboard)     |
| `oem_minus`           | The `-`/`_` key on a US standard keyboard (varies by keyboard)     |
| `oem_period`          | The `.`/`>` key on a US standard keyboard (varies by keyboard)     |

</details>

If a key is not in the list above, it is likely still supported if you use its character in a keybinding (e.g. `alt+å` for the Norwegian Å character).

> German and US international keyboards treat the right-side alt key differently. For these keyboard layouts, use `ralt+ctrl` instead of `ralt` to bind the right-side alt key.

> While most OS-level shortcuts using the windows key (e.g. `win+d` and `win+<arrow-key>`) can be overridden by GlazeWM, some cannot (e.g. `win+l`) which makes remapping the windows key irritating, but still a possibility if you know which remaps to avoid.

```yaml
keybindings:
  - commands: ["focus --direction left"]
    bindings: ["alt+h", "alt+left"]
  - commands: ["focus --direction right"]
    bindings: ["alt+l", "alt+right"]
  - commands: ["focus --direction up"]
    bindings: ["alt+k", "alt+up"]
  - commands: ["focus --direction down"]
    bindings: ["alt+j", "alt+down"]
```

