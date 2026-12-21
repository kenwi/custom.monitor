# custom.monitor

Display panel for Omarchy that can offer resolutions the stock menu hides.

The built-in panel only lists modes that share the monitor's native aspect ratio, down to 1080p. On a 16:9 Dell U2515H that row is **1080p**, **1152p**, and **1440p**. **1920x1200** is 16:10, so it is dropped even though the display advertises `1920x1200@59.88Hz`. This plugin keeps those same-aspect modes and adds **1200p**.

A remote desktop client such as Gliff does not change the menu. It shows this same panel.

## Install

Clone this repository to:

```text
~/.config/omarchy/plugins/custom.monitor
```

In `~/.config/omarchy/shell.json`, set the display widget id to `custom.monitor` in place of `omarchy.monitor`. Then:

```bash
omarchy plugin enable custom.monitor
omarchy restart shell
```

A hot reload is not enough the first time. The running shell keeps drawing the built-in panel until it is restarted.

Optional extra modes live in `~/.config/omarchy/monitor-resolutions.json`:

```json
{
  "resolutions": ["1920x1200"]
}
```

A mode is shown only when the monitor advertises it (`hyprctl monitors all`). The panel watches this file. `1920x1200` is also the fallback if the file is missing or empty. The pill label is the height plus `p` (**1200p**).

Choosing a pill runs `omarchy-hyprland-monitor-resolution` and is stored with the panel's other monitor choices in `~/.local/state/omarchy/monitors/settings`. `~/.config/hypr/monitors.lua` is left alone. A panel choice wins for that monitor unless `omarchy_monitor_panel_settings = false` is set there.

## How the extra mode is applied

`Model.js` builds the stock same-aspect list, then merges modes from the JSON text. That text is parsed inside the function. A list stored on a QML property is no longer a real array, and `Array.isArray` would drop every extra mode. `Panel.qml` keeps the file as text and appends `1920x1200` if the merge missed it.

`omarchy.clonedFrom` stays `omarchy.monitor` so the shell still routes the built-in display calls to this copy.

## Revert

```bash
omarchy plugin remove custom.monitor --yes
rm -f ~/.config/omarchy/monitor-resolutions.json
omarchy restart shell
```

`plugin remove` unloads this copy, moves the folder aside under `~/.config/omarchy/plugins/.custom.monitor.bak.<timestamp>`, and restores the built-in Display widget. If a monitor was left at 1920x1200, open the menu and choose **1440p**, or:

```bash
omarchy hyprland monitor resolution --monitor DP-1 2560x1440
omarchy hyprland monitor resolution --monitor DP-3 2560x1440
```

Port names can change. `hyprctl monitors` shows the names in use.
