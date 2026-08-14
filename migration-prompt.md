# Omarchy 4.0 Migration Prompt

Run this after upgrading to Omarchy 4.0 (quickshell). Paste it into Claude Code to re-apply all personal customizations.

---

I just upgraded from Omarchy 3.x (Hyprland + Waybar) to Omarchy 4.0 (quickshell). I need you to re-apply all of my personal customizations to the new config structure. My backed-up configs from before the upgrade are in `~/OmarchyApps/configs/`. Read each file there and figure out how to port each customization to whatever config files Omarchy 4.0 uses now.

Here is a summary of every change I had made — use this as a checklist:

## Keybindings (`configs/hypr/bindings.conf`)

These were in `~/.config/hypr/bindings.conf`. Re-apply them in whatever keybinding system Omarchy 4.0 uses:

- Unbound `SUPER+SHIFT+RETURN` (default browser) and replaced with four Chrome profile shortcuts:
  - `SUPER+SHIFT+RETURN` → Chromium "Profile 1" (Personal Profit)
  - `SUPER+SHIFT+W` → Chromium "Default" (Work)
  - `SUPER+SHIFT+S` → Chromium "Profile 2" (School)
  - `SUPER+SHIFT+J` → Chromium "Profile 3" (JASA)
- `SUPER+SHIFT+CTRL+RETURN` → qutebrowser
- `SUPER+SHIFT+A` → Claude webapp (`https://claude.ai`)
- `SUPER+SHIFT+C` → Google Calendar webapp (`https://calendar.google.com`)
- `SUPER+SHIFT+Y` → Yahoo Mail webapp (`https://mail.yahoo.com/n/list/folders=1&listFilter=ALL_INBOX?.src=ym&reason=myc`)
- `SUPER+SHIFT+O` → Obsidian
- Unbound `SUPER+P` (pseudo-tiling) and replaced with power profile menu (`omarchy menu power`)
- Unbound `XF86TouchpadOff` / `XF86TouchpadOn` and replaced with `SUPER+SHIFT+T` → toggle touchpad (`omarchy-toggle-touchpad`)

## Look & Feel (`configs/hypr/looknfeel.conf`)

- `gaps_in = 8`, `gaps_out = 8 2 8 2`
- `layout = scrolling` (niri-like side-scrolling)
- `rounding = 8`
- `dim_inactive = true`, `dim_strength = 0.15`
- Custom animations (easeOutQuint, almostLinear, quick beziers — see backup for exact values)

## Input (`configs/hypr/input.conf`)

- `kb_layout = us`, `kb_options = compose:caps`
- `repeat_rate = 40`, `repeat_delay = 250`
- `numlock_by_default = true`
- Touchpad: `natural_scroll = true`, `clickfinger_behavior = false`, `scroll_factor = 0.4`
- Window rules for per-app scroll_touchpad multipliers (Alacritty/kitty/foot = 1.5, Ghostty = 0.2)

## Monitors (`configs/hypr/monitors.conf`)

- `eDP-2` at `1920x1080@360`, scale 1
- `HDMI-A-1` mirroring `eDP-2` at `1920x1080@60`
- `GDK_SCALE=2`
- Fallback `monitor=,preferred,auto,auto`

## Autostart (`configs/hypr/autostart.conf`)

- `exec-once = uwsm-app -- obsidian` (launch Obsidian on login)

## Hyprland main config (`configs/hypr/hyprland.conf`)

- Window rule: open Obsidian silently in `special:scratchpad` workspace

## Theme

- Theme set to `nagai-poolside`

## Alacritty (`configs/alacritty/alacritty.toml`)

- Font: JetBrainsMono Nerd Font, size 9 (Regular + Bold + Italic)
- Window padding: x=14, y=14
- Decorations: None
- `osc52 = "CopyPaste"`
- Custom keyboard bindings:
  - `Shift+Insert` → Paste
  - `Ctrl+Insert` → Copy
  - `Shift+Return` → sends CSI-u `\e[13;2u`
  - `Alt+Shift+Return` → sends CSI-u `\e[13;4u`

## Mako notifications (`configs/mako/config`)

- Colors: text `#E6F1F4`, border `#58AFD8`, background `#152B34`, progress `#45A1DF`
- `padding=10`, `border-size=2`
- `font=Liberation Sans 11`, `max-icon-size=32`, `outer-margin=20`

## Walker launcher (`configs/walker/config.toml`)

- `force_keyboard_focus = true`, `selection_wrap = true`
- `theme = "omarchy-default"`, `additional_theme_location` pointing to omarchy defaults
- `hide_action_hints = true`
- Provider prefixes: `/` → providerlist, `.` → files, `:` → symbols, `=` → calc, `@` → websearch, `$` → clipboard
- Default providers: `desktopapplications`, `websearch`
- `max_results = 256`

## Waybar (`configs/waybar/config.jsonc` + `style.css`)

These were heavily customized — read the backup files and re-apply. Key non-default things:
- Added `custom/voxtype` module (center bar)
- Chrome profile workspace shortcuts visible in workspaces module
- Tray uses a drawer/expander group
- Style: JetBrainsMono Nerd Font 12px, specific margin/padding values per module

---

Start by reading the Omarchy 4.0 config structure to understand what files exist and how they work, then apply each item above. Check `~/.local/share/omarchy/` for the new defaults. Where a concept (e.g. Hyprland keybinds) maps 1:1 to the new system, port it directly. Where it doesn't (e.g. Waybar → quickshell), find the equivalent and implement the same visual/functional result.
