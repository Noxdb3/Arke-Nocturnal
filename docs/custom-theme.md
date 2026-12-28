# Custom themes and icons

Arke reads an optional `theme.toml` file from its roaming configuration folder:

- Windows: `%APPDATA%\Arke\theme.toml`
- Linux: `$XDG_CONFIG_HOME/arke/theme.toml`, or `~/.config/arke/theme.toml`
- Portable mode: `data/theme.toml` beside the program

The file is read in the background when the first window opens, so it does not hold up startup.
The built-in appearance is shown until loading completes. Changes to the file take effect the next
time Arke starts. Arke's Appearance settings still choose light, dark, or system mode; the matching
`[light]` or `[dark]` values below override that mode's built-in colors.

```toml
[light]
ground = "#f3f3f3"
surface = "#fbfbfb"
overlay = "#ffffff"
ink = "#1b1b1b"
signal = "#7c3aed"
on_signal = "#ffffff"
danger = "#c4314b"
danger_surface = "#fde7e9"
synced = "#107c10"
diff_unique = "#0a5aa4"
diff_changed = "#875000"
veil = "#141414"

[dark]
ground = "#101012"
surface = "#18191b"
overlay = "#222326"
ink = "#cdd0d5"
signal = "#a78bfa"
on_signal = "#1a0f0a"

[icons]
folder = "icons/folder.svg"

[icons.extensions]
rs = "icons/rust.svg"
zip = "icons/archive.png"
```

Colors are six-digit RGB hex values, with or without `#`. Every palette field is optional; omitted
colors and values keep their built-in defaults. In addition to the color fields shown above, each
palette accepts `frame_tint`, `a_muted`, `a_subtle`, `a_disabled`, `a_line`, `a_line_strong`,
`a_wash`, `a_wash_strong`, `a_signal_wash`, `a_selected`, `a_fill_disabled`, `kind_l`, and
`kind_c`. Opacity and tint values are fractions from `0.0` to `1.0`; `kind_l` is file-icon
lightness (`0.0` to `1.0`) and `kind_c` is chroma (`0.0` to `0.4`). Values are clamped to those
ranges.

The `[icons.extensions]` table maps lowercase file extensions (without a leading dot) to custom
icons. `[icons].folder` replaces Arke's generic
folder icon. Icon paths are relative to `theme.toml` unless absolute. SVG and PNG are supported.
Keep each icon under 2 MiB; PNG icons must be no larger than 4096 pixels on either side. Custom
extension icons take precedence over the system and built-in file icons. The folder mapping
replaces generic folders; folder-specific icons such as Windows known-folder and `desktop.ini`
icons remain in effect.

If the TOML cannot be parsed, Arke logs a warning and keeps its built-in theme and icons. An
unreadable, unsupported, or invalid PNG icon is skipped, leaving the corresponding built-in icon
in place. An SVG the renderer cannot use is logged when that icon is drawn.
