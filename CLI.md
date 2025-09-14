# GlazeWM CLI

GlazeWM can only have one instance running at a time. If another instance is started, it will show an error dialog and exit. All other commands expect an instance of GlazeWM to be running.

If the binary is run without any arguments, it will default to running the `start` command with no options.

The binary and all commands / sub commands can be run with the `--help` (`-h`) option to show a help message for the current command, including a list of available options and sub commands. Since the help message is available for every command, it will not be included in this documentation.

## How to read CLI templates

<details>
<summary>How to read CLI templates</summary>
A command template is used to show possible arguments, their formats, and which arguments are required vs optional.

Anything in `<angle_brackets>` is a placeholder for a value you need to provide. Do not include the angle brackets when using the command. The text inside the angle brackets describes what kind of value is expected.

Anything in `[square_brackets]` is optional. You can choose to include it or not. Otherwise, it is the same as a value in angle brackets.

If the text in either type of brackets ends with `...`, it means you can provide multiple values of that type. E.g. `<value...>` means you can provide one or more values and `[value...]` means you can provide zero or more values.

Items separated by a comma (`,`) means you can provide one of those options. E.g. `<-c, --config>` means you can provide either `-c` or `--config`.

Take care with capitalization, as commands and options are case sensitive.
`glazewm -V` will return the version of GlazeWM, but `glazewm -v` will show an error because `-v` is not a valid option for the root command.

</details>

## Version

```bash
glazewm <-V, --version>
```

Returns the current version of GlazeWM.

Sample output for v3.9.1:

```text
glazewm 3.9.1
```

## Start

```bash
glazewm start [<-c, --config> <config_path>] [<-v, --verbose>] [<-q, --quiet>]
```

This command starts the GlazeWM instance. If an instance is already running, it will show an error dialog and exit. The config path can be specified with the [config option](#config-path), the `GLAZEWM_CONFIG_PATH` environment variable, or it will default to `~/.glzr/glazewm/config.yaml` (listed in decreasing order of priority).

#### Start Options

##### Config Path

```bash
glazewm start <-c, --config> <config_path>
```

Custom path to the configuration file. Overrides the default config path and the `GLAZEWM_CONFIG_PATH` environment variable.

##### Verbose

```bash
glazewm start <-v, --verbose>
```

Enables verbose logging. This will include debug logs in the log file and standard output. Should only be used by developers, or when diagnosing an issue.

##### Quiet

```bash
glazewm start <-q, --quiet>
```

Disables all logging. Should only be used when launching GlazeWM from a script or another program where no output is desired.

## Query

```bash
glazewm query <sub_command>
```

Retrieves information about the state of the current GlazeWM instance. This information will be returned in JSON format, usually with the following structure:

```json
{
  "clientMessage": "query <query_sub_command>",
  "data": {
    /* The data returned by the query sub command */
  },
  "error": null /* An error message, or null if no error occurred */,
  "success": true /* true if the query was successful, false otherwise */
}
```

### Query Subcommands

#### App Metadata

```bash
glazewm query app-metadata
```

Returns metadata about the current GlazeWM instance. As of v3.9.1, this command only returns the version, a sample output is shown below:

```json
{
  "clientMessage": "query app-metadata",
  "data": { "version": "3.9.1" },
  "error": null,
  "success": true
}
```

#### Binding modes

```bash
glazewm query binding-modes
```

Returns a list of the currently active binding modes. Samble outputs are shown below:

No active binding modes:

```json
{
  "clientMessage": "query binding-modes",
  "data": { "bindingModes": [] },
  "error": null,
  "success": true
}
```

<!-- TODO: Add an example with active binding modes after the bug with query is fixed -->

#### Focused

```bash
glazewm query focused
```

Returns information about the currently focused window, if any.

<details>

<summary>Sample output</summary>

```json
{
  "clientMessage": "query focused",
  "data": {
    "focused": {
      "type": "window",
      "id": "5755401f-a2fa-4fb7-86ce-d50d51be19eb",
      "parentId": "1d08c12b-b505-4aa2-b948-0d2ab9968118",
      "hasFocus": true,
      "tilingSize": 1.0,
      "width": 1273,
      "height": 1390,
      "x": 1283,
      "y": 45,
      "state": { "type": "tiling" },
      "prevState": null,
      "displayState": "shown",
      "borderDelta": {
        "left": { "amount": 0.0, "unit": "pixel" },
        "top": { "amount": 0.0, "unit": "pixel" },
        "right": { "amount": 0.0, "unit": "pixel" },
        "bottom": { "amount": 0.0, "unit": "pixel" }
      },
      "floatingPlacement": {
        "left": 876,
        "top": 493,
        "right": 1684,
        "bottom": 987
      },
      "handle": 198584,
      "title": "C:\\Program Files\\PowerShell\\7\\pwsh.EXE",
      "className": "org.wezfurlong.wezterm",
      "processName": "wezterm-gui",
      "activeDrag": null
    }
  },
  "error": null,
  "success": true
}
```

</details>

#### Tiling Direction

```bash
glazewm query tiling-direction
```

Returns information about the current tiling direction, and the state of closest parent direction container to the focused container.

<details>

<summary>Sample output</summary>

```json
{
  "clientMessage": "query tiling-direction",
  "data": {
    "tilingDirection": "vertical",
    "directionContainer": {
      "type": "split",
      "id": "1d08c12b-b505-4aa2-b948-0d2ab9968118",
      "parentId": "9379cc4d-1c23-4678-a0ce-f7cabfc04db7",
      "children": [
        {
          "type": "window",
          "id": "5755401f-a2fa-4fb7-86ce-d50d51be19eb",
          "parentId": "1d08c12b-b505-4aa2-b948-0d2ab9968118",
          "hasFocus": true,
          "tilingSize": 1.0,
          "width": 1273,
          "height": 1390,
          "x": 1283,
          "y": 45,
          "state": { "type": "tiling" },
          "prevState": null,
          "displayState": "shown",
          "borderDelta": {
            "left": { "amount": 0.0, "unit": "pixel" },
            "top": { "amount": 0.0, "unit": "pixel" },
            "right": { "amount": 0.0, "unit": "pixel" },
            "bottom": { "amount": 0.0, "unit": "pixel" }
          },
          "floatingPlacement": {
            "left": 876,
            "top": 493,
            "right": 1684,
            "bottom": 987
          },
          "handle": 198584,
          "title": "C:\\Program Files\\PowerShell\\7\\pwsh.EXE",
          "className": "org.wezfurlong.wezterm",
          "processName": "wezterm-gui",
          "activeDrag": null
        }
      ],
      "childFocusOrder": ["5755401f-a2fa-4fb7-86ce-d50d51be19eb"],
      "hasFocus": true,
      "tilingSize": 0.5,
      "width": 1273,
      "height": 1390,
      "x": 1283,
      "y": 45,
      "tilingDirection": "vertical"
    }
  },
  "error": null,
  "success": true
}
```

</details>

#### Monitors

```bash
glazewm query monitors
```

Returns information about all connected monitors.

<details>

<summary>Sample output</summary>

```json
{
  "clientMessage": "query monitors",
  "data": {
    "monitors": [
      {
        "type": "monitor",
        "id": "b8fff348-bbec-48aa-bb9b-81ad2fc93bb2",
        "parentId": "7ef505cc-9797-4419-8409-7e953b413e47",
        "children": [
          /* list of active workspaces on that monitor, it is extremely long as it contains all the state for the entire stack of containers on that monitor */
        ],
        "childFocusOrder": ["9379cc4d-1c23-4678-a0ce-f7cabfc04db7"],
        "hasFocus": true,
        "width": 2560,
        "height": 1440,
        "x": 0,
        "y": 0,
        "dpi": 96,
        "scaleFactor": 1.0,
        "handle": 65727,
        "deviceName": "\\\\.\\DISPLAY2\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000",
        "devicePath": "\\\\?\\DISPLAY#DEL41D9#5&4a51ff7&0&UID41222#{<uuid>}",
        "hardwareId": "DEL41D9",
        "workingRect": { "left": 0, "top": 0, "right": 2560, "bottom": 1440 }
      },
      {
        "type": "monitor",
        "id": "6b60f61d-6b35-4a57-988f-c9b3eea3b5c7",
        "parentId": "7ef505cc-9797-4419-8409-7e953b413e47",
        "children": [
          /* list of active workspaces on that monitor, it is extremely long as it contains all the state for the entire stack of containers on that monitor */
        ],
        "childFocusOrder": [
          "bf17e583-6a72-4b5a-bc13-315c7fc0e9d7",
          "9c115b0e-2be0-49ed-9abb-58f1634cd5ab",
          "675520ea-63c7-4f9c-9132-522ade3de4f8"
        ],
        "hasFocus": false,
        "width": 1920,
        "height": 1080,
        "x": 2560,
        "y": 0,
        "dpi": 96,
        "scaleFactor": 1.0,
        "handle": 131073,
        "deviceName": "\\\\.\\DISPLAY1\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000\u0000",
        "devicePath": "\\\\?\\DISPLAY#VSCBB31#5&4a51ff7&0&UID41216#{<uuid>}",
        "hardwareId": "VSCBB31",
        "workingRect": { "left": 2560, "top": 0, "right": 4480, "bottom": 1080 }
      }
    ]
  },
  "error": null,
  "success": true
}
```

</details>

#### Windows

```bash
glazewm query windows
```

Returns information about all managed windows.

<details>

<summary>Sample output</summary>

```json
{
  "clientMessage": "query windows",
  "data": {
    "windows": [
      {
        "type": "window",
        "id": "87851cf3-d7a9-4426-b41f-4ecf8df4be7f",
        "parentId": "9379cc4d-1c23-4678-a0ce-f7cabfc04db7",
        "hasFocus": false,
        "tilingSize": null,
        "width": 1028,
        "height": 782,
        "x": 766,
        "y": 349,
        "state": { "type": "minimized" },
        "prevState": { "type": "tiling" },
        "displayState": "shown",
        "borderDelta": {
          "left": { "amount": 0.0, "unit": "pixel" },
          "top": { "amount": 0.0, "unit": "pixel" },
          "right": { "amount": 0.0, "unit": "pixel" },
          "bottom": { "amount": 0.0, "unit": "pixel" }
        },
        "floatingPlacement": {
          "left": 766,
          "top": 349,
          "right": 1794,
          "bottom": 1131
        },
        "handle": 6489856,
        "title": "glazewm - File Explorer",
        "className": "CabinetWClass",
        "processName": "explorer",
        "activeDrag": null
      },
      {
        "type": "window",
        "id": "9a2d312c-5af4-4270-8bfc-5312e2f87c15",
        "parentId": "9c115b0e-2be0-49ed-9abb-58f1634cd5ab",
        "hasFocus": false,
        "tilingSize": 1.0,
        "width": 1920,
        "height": 1040,
        "x": 2560,
        "y": 40,
        "state": { "type": "tiling" },
        "prevState": null,
        "displayState": "hidden",
        "borderDelta": {
          "left": { "amount": 0.0, "unit": "pixel" },
          "top": { "amount": 0.0, "unit": "pixel" },
          "right": { "amount": 0.0, "unit": "pixel" },
          "bottom": { "amount": 0.0, "unit": "pixel" }
        },
        "floatingPlacement": {
          "left": 2884,
          "top": -65,
          "right": 4157,
          "bottom": 1186
        },
        "handle": 263364,
        "title": "config.yaml - Visual Studio Code",
        "className": "Chrome_WidgetWin_1",
        "processName": "Code",
        "activeDrag": null
      },
      {
        "type": "window",
        "id": "6a495d6a-0626-421e-9aad-cacf582148ac",
        "parentId": "3e43b1a7-f2b1-42ea-b25c-ae3a6d348af0",
        "hasFocus": false,
        "tilingSize": 1.0,
        "width": 1273,
        "height": 1390,
        "x": 5,
        "y": 45,
        "state": { "type": "tiling" },
        "prevState": {
          "type": "floating",
          "centered": true,
          "shownOnTop": false
        },
        "displayState": "shown",
        "borderDelta": {
          "left": { "amount": 0.0, "unit": "pixel" },
          "top": { "amount": 0.0, "unit": "pixel" },
          "right": { "amount": 0.0, "unit": "pixel" },
          "bottom": { "amount": 0.0, "unit": "pixel" }
        },
        "floatingPlacement": {
          "left": 876,
          "top": 493,
          "right": 1684,
          "bottom": 987
        },
        "handle": 459484,
        "title": "C:\\Program Files\\PowerShell\\7\\pwsh.EXE",
        "className": "org.wezfurlong.wezterm",
        "processName": "wezterm-gui",
        "activeDrag": null
      },
      {
        "type": "window",
        "id": "5755401f-a2fa-4fb7-86ce-d50d51be19eb",
        "parentId": "4cc1ea94-bf67-4f10-9974-5bd8d0b8dcfa",
        "hasFocus": true,
        "tilingSize": 1.0,
        "width": 1273,
        "height": 1390,
        "x": 1283,
        "y": 45,
        "state": { "type": "tiling" },
        "prevState": null,
        "displayState": "shown",
        "borderDelta": {
          "left": { "amount": 0.0, "unit": "pixel" },
          "top": { "amount": 0.0, "unit": "pixel" },
          "right": { "amount": 0.0, "unit": "pixel" },
          "bottom": { "amount": 0.0, "unit": "pixel" }
        },
        "floatingPlacement": {
          "left": 876,
          "top": 493,
          "right": 1684,
          "bottom": 987
        },
        "handle": 198584,
        "title": "C:\\Program Files\\PowerShell\\7\\pwsh.EXE",
        "className": "org.wezfurlong.wezterm",
        "processName": "wezterm-gui",
        "activeDrag": null
      }
    ]
  },
  "error": null,
  "success": true
}
```

</details>

#### Workspaces

```bash
glazewm query workspaces
```

Returns information about all active workspaces.

<details>

<summary>Sample output</summary>

```json
{
  "clientMessage": "query workspaces",
  "data": {
    "workspaces": [
      {
        "type": "workspace",
        "id": "9379cc4d-1c23-4678-a0ce-f7cabfc04db7",
        "name": "1",
        "displayName": null,
        "parentId": "b8fff348-bbec-48aa-bb9b-81ad2fc93bb2",
        "children": [
          {
            "type": "split",
            "id": "3e43b1a7-f2b1-42ea-b25c-ae3a6d348af0",
            "parentId": "9379cc4d-1c23-4678-a0ce-f7cabfc04db7",
            "children": [
              {
                "type": "window",
                "id": "6a495d6a-0626-421e-9aad-cacf582148ac",
                "parentId": "3e43b1a7-f2b1-42ea-b25c-ae3a6d348af0",
                "hasFocus": false,
                "tilingSize": 1.0,
                "width": 1273,
                "height": 1390,
                "x": 5,
                "y": 45,
                "state": { "type": "tiling" },
                "prevState": {
                  "type": "floating",
                  "centered": true,
                  "shownOnTop": false
                },
                "displayState": "shown",
                "borderDelta": {
                  "left": { "amount": 0.0, "unit": "pixel" },
                  "top": { "amount": 0.0, "unit": "pixel" },
                  "right": { "amount": 0.0, "unit": "pixel" },
                  "bottom": { "amount": 0.0, "unit": "pixel" }
                },
                "floatingPlacement": {
                  "left": 876,
                  "top": 493,
                  "right": 1684,
                  "bottom": 987
                },
                "handle": 459484,
                "title": "C:\\Program Files\\PowerShell\\7\\pwsh.EXE",
                "className": "org.wezfurlong.wezterm",
                "processName": "wezterm-gui",
                "activeDrag": null
              }
            ],
            "childFocusOrder": ["6a495d6a-0626-421e-9aad-cacf582148ac"],
            "hasFocus": false,
            "tilingSize": 0.5,
            "width": 1273,
            "height": 1390,
            "x": 5,
            "y": 45,
            "tilingDirection": "vertical"
          },
          {
            "type": "split",
            "id": "4cc1ea94-bf67-4f10-9974-5bd8d0b8dcfa",
            "parentId": "9379cc4d-1c23-4678-a0ce-f7cabfc04db7",
            "children": [
              {
                "type": "window",
                "id": "5755401f-a2fa-4fb7-86ce-d50d51be19eb",
                "parentId": "4cc1ea94-bf67-4f10-9974-5bd8d0b8dcfa",
                "hasFocus": true,
                "tilingSize": 1.0,
                "width": 1273,
                "height": 1390,
                "x": 1283,
                "y": 45,
                "state": { "type": "tiling" },
                "prevState": null,
                "displayState": "shown",
                "borderDelta": {
                  "left": { "amount": 0.0, "unit": "pixel" },
                  "top": { "amount": 0.0, "unit": "pixel" },
                  "right": { "amount": 0.0, "unit": "pixel" },
                  "bottom": { "amount": 0.0, "unit": "pixel" }
                },
                "floatingPlacement": {
                  "left": 876,
                  "top": 493,
                  "right": 1684,
                  "bottom": 987
                },
                "handle": 198584,
                "title": "C:\\Program Files\\PowerShell\\7\\pwsh.EXE",
                "className": "org.wezfurlong.wezterm",
                "processName": "wezterm-gui",
                "activeDrag": null
              }
            ],
            "childFocusOrder": ["5755401f-a2fa-4fb7-86ce-d50d51be19eb"],
            "hasFocus": true,
            "tilingSize": 0.5,
            "width": 1273,
            "height": 1390,
            "x": 1283,
            "y": 45,
            "tilingDirection": "vertical"
          },
          {
            "type": "window",
            "id": "87851cf3-d7a9-4426-b41f-4ecf8df4be7f",
            "parentId": "9379cc4d-1c23-4678-a0ce-f7cabfc04db7",
            "hasFocus": false,
            "tilingSize": null,
            "width": 1028,
            "height": 782,
            "x": 766,
            "y": 349,
            "state": { "type": "minimized" },
            "prevState": { "type": "tiling" },
            "displayState": "shown",
            "borderDelta": {
              "left": { "amount": 0.0, "unit": "pixel" },
              "top": { "amount": 0.0, "unit": "pixel" },
              "right": { "amount": 0.0, "unit": "pixel" },
              "bottom": { "amount": 0.0, "unit": "pixel" }
            },
            "floatingPlacement": {
              "left": 766,
              "top": 349,
              "right": 1794,
              "bottom": 1131
            },
            "handle": 6489856,
            "title": "glazewm - File Explorer",
            "className": "CabinetWClass",
            "processName": "explorer",
            "activeDrag": null
          }
        ],
        "childFocusOrder": [
          "4cc1ea94-bf67-4f10-9974-5bd8d0b8dcfa",
          "3e43b1a7-f2b1-42ea-b25c-ae3a6d348af0",
          "87851cf3-d7a9-4426-b41f-4ecf8df4be7f",
          "17593add-59f3-4d60-8ded-46069e40a15b"
        ],
        "hasFocus": true,
        "isDisplayed": true,
        "width": 2550,
        "height": 1390,
        "x": 5,
        "y": 45,
        "tilingDirection": "horizontal"
      },
      {
        "type": "workspace",
        "id": "9c115b0e-2be0-49ed-9abb-58f1634cd5ab",
        "name": "6",
        "displayName": null,
        "parentId": "6b60f61d-6b35-4a57-988f-c9b3eea3b5c7",
        "children": [
          {
            "type": "window",
            "id": "9a2d312c-5af4-4270-8bfc-5312e2f87c15",
            "parentId": "9c115b0e-2be0-49ed-9abb-58f1634cd5ab",
            "hasFocus": false,
            "tilingSize": 1.0,
            "width": 1920,
            "height": 1040,
            "x": 2560,
            "y": 40,
            "state": { "type": "tiling" },
            "prevState": null,
            "displayState": "shown",
            "borderDelta": {
              "left": { "amount": 0.0, "unit": "pixel" },
              "top": { "amount": 0.0, "unit": "pixel" },
              "right": { "amount": 0.0, "unit": "pixel" },
              "bottom": { "amount": 0.0, "unit": "pixel" }
            },
            "floatingPlacement": {
              "left": 2884,
              "top": -65,
              "right": 4157,
              "bottom": 1186
            },
            "handle": 263364,
            "title": "config.yaml - Visual Studio Code",
            "className": "Chrome_WidgetWin_1",
            "processName": "Code",
            "activeDrag": null
          }
        ],
        "childFocusOrder": ["9a2d312c-5af4-4270-8bfc-5312e2f87c15"],
        "hasFocus": false,
        "isDisplayed": true,
        "width": 1920,
        "height": 1040,
        "x": 2560,
        "y": 40,
        "tilingDirection": "horizontal"
      }
    ]
  },
  "error": null,
  "success": true
}
```

</details>

#### Paused

Returns whether or not the window manager is currently paused.

```bash
glazewm query paused
```

Sample output:

```json
{
  "clientMessage": "query paused",
  "data": false,
  "error": null,
  "success": true
}
```

## Command

```bash
glazewm command [--id <container_id>] <wm_command> [wm_command_args...]
```

Runs a WM command on the current GlazeWM instance. By default, commands will be run on the currently focused container (either the currently focused window, or an empty workspace).

### Command Options

#### Id

```bash
glazewm command --id <container_id> <wm_command> [wm_command_args...]
```

Overrides the default behavior of running the command on the currently focused container, and instead runs the command on the container with the specified ID. The container ID is returned through various query commands, or emitted events.

### Command Subcommands

<!-- TODO: This is probably still a little confusing -->

Note the difference between a CLI command and a WM command. The CLI commands are listed in this documentation and are the first none hyphenated argument passed to the `glazewm` binary (such as `command` in `glazewm command`.

The WM commands are listed on their own [page](Commands), and are what is used as the `<wm_command>` argument in the `glazewm command` CLI command. WM commands are also expected anywhere the configuration file accepts a command.

## Subscribe to events

```bash
glazewm sub <-e, --events> <events...>
```

Subscribes to one or more events emitted by the GlazeWM instance.

Possible `<events>` are:

- `all`
- `application_exiting`
- `binding_modes_changed`
- `focus_changed`
- `focused_container_moved`
- `monitor_added`
- `monitor_updated`
- `monitor_removed`
- `tiling_direction_changed`
- `user_config_changed`
- `window_managed`
- `window_unmanaged`
- `workspace_activated`
- `workspace_deactivated`
- `workspace_updated`
- `pause_changed`

Events will be printed to standard output as they occur in JSON format, with the following structure:

```json
{
  "data": {
    "eventType": "<event_type>"
    /* event data */
  },
  "error": null,
  "subscriptionId": "9ecb2cdc-8e08-4405-bb98-3d064ea7ad55",
  "success": true
}
```

The event data is flattened into the `data` object, so there is no `eventData` key. The `eventType` key is always present, and indicates which event was emitted. Which other keys within the `data` object depend on the event type.

## Unsubscribe from events

```bash
glazewm unsub --id <subscription_id>
```

Unsubscribes from an event subscription. The `<subscription_id>` is returned from every event emitted from a subscription.
