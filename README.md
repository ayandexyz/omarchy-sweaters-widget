# Sweaters bar widget

A bar widget for [Omarchy Sweaters](https://github.com/ayandexyz/omarchy-sweaters),
which knits a border around every window on Hyprland. 🧶

Left click opens the options: pause the sweaters, turn them off for the focused
app, knit the bar itself and the titlebars of floating windows, and pick the
width, pattern, colours and how unfocused windows look. Right click pauses or
resumes.

The pattern you pick applies everywhere: every window gets it, and so does the
bar when it is knitted.

This widget only controls the sweaters. The knitting is done by the
`omarchy-sweaters` program, which you install separately (see below). Without
it, the card says so and does nothing else.

## Requirements

- Omarchy with its Quickshell bar.
- The `omarchy-sweaters` program on your `PATH`, from
  [ayandexyz/omarchy-sweaters](https://github.com/ayandexyz/omarchy-sweaters).
- `timeout`, `head` and `sh`, which every Omarchy install has (coreutils).

## Installation

1. Install the program. It is built from source, for your user only and
   without root, at the exact commit this widget was checked against.
   `--no-widget` leaves the widget to step 2.

   It needs clang or gcc, make, pkg-config, wayland-scanner, and the cairo,
   libpng, json-c and wayland-client development files; `make check-deps`
   says if any is missing. One command, so a failed step stops the rest:

   ```sh
   git clone https://github.com/ayandexyz/omarchy-sweaters && cd omarchy-sweaters && git checkout --detach 334719e7b68df9e567ba18c74fd48e2359623866 && make check-deps && scripts/install.sh --no-widget
   ```

   That puts the program in `~/.local/bin/omarchy-sweaters` and adds a systemd
   user service, `omarchy-sweaters.service`, so it runs now and with every
   session. Its settings live in `~/.config/omarchy-sweaters/`.

2. Add the widget:

   ```sh
   omarchy plugin add https://github.com/ayandexyz/omarchy-sweaters-widget --enable
   ```

## Removal

```sh
omarchy plugin remove io.github.ayandexyz.omarchy-sweaters
```

To remove the program too, from its folder:

```sh
make uninstall          # or scripts/uninstall.sh --purge to drop your settings too
```

That stops and removes the service and the program, and gives the bar its own
background back if it was knitted.

## What it does on your machine

- **Reads** `~/.config/omarchy-sweaters/settings.conf` (at most 16 KiB),
  whenever it changes, to show the current settings.
- **Runs** `omarchy-sweaters status` when the card opens (output capped at
  4 KiB, three seconds at most), and `omarchy-sweaters` with a fixed word list
  (`pause`, `resume`, `toggle`, `app on|off`, `bar on|off`, `titlebar on|off`,
  `width N`, `pattern NAME`, `colours NAME`, `inactive NAME`) when you click.
- **Lists** every pattern with `omarchy-sweaters pattern` when you open *All
  patterns* (capped at 16 KiB, three seconds at most). A pattern picked there
  is the one value that comes from another program: its name must be one that
  list just printed and made only of letters, digits, `.`, `_` and `-`, and it
  is passed as its own argument with no shell reading it. Every other value
  comes from the widget's own word list.
- **Writes** nothing itself. The `omarchy-sweaters` commands save your choice
  to its settings file. *Knit this bar*, only when you turn it on, sets the
  Omarchy bar's background to none so the wool shows through
  (`omarchy bar background none`), and turning it off puts your old background
  back.
- No network access, no credentials, no privileges.

## License

GPL-3.0, like Omarchy Sweaters. See [LICENSE](LICENSE).
