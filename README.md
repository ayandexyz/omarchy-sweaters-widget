# Sweaters bar widget

A bar widget for [Omarchy Sweaters](https://github.com/ayandexyz/omarchy-sweaters),
which knits a border around every window on Hyprland. 🧶

![Four overlapping windows edged with knitted sweaters, Slack's in front](preview.jpg)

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

- Omarchy 4.6 or later, with its Quickshell bar (checked on 4.6.3).
- The `omarchy-sweaters` program on your `PATH`, from
  [ayandexyz/omarchy-sweaters](https://github.com/ayandexyz/omarchy-sweaters).
- `timeout`, `head` and `sh`, which every Omarchy install has (coreutils).

## Installation

Two steps: the program that knits, then this widget to control it. Run them
from your home folder (or wherever you keep source checkouts).

1. Install the build tools and libraries, once. Omarchy is Arch-based; this is
   the only step that needs `sudo`, and `--needed` skips anything already there:

   ```sh
   sudo pacman -S --needed base-devel pkgconf wayland cairo libpng json-c
   ```

2. Install the program. It is built from source, for your user only and
   without root, at the exact commit this widget was checked against.
   `--no-widget` leaves the widget to step 3. One command, so a failed step
   stops the rest (`make check-deps` says what is missing, if anything):

   ```sh
   git clone https://github.com/ayandexyz/omarchy-sweaters && cd omarchy-sweaters && git checkout --detach 74115b05b5a0f147b6a9a4ea8b77ed58f9dc4e2c && make check-deps && scripts/install.sh --no-widget
   ```

   That puts the program in `~/.local/bin/omarchy-sweaters` and adds a systemd
   user service, `omarchy-sweaters.service`, so it runs now and with every
   session. Its settings live in `~/.config/omarchy-sweaters/`. Check it:

   ```sh
   omarchy-sweaters status     # "daemon: running" means every window is knitted
   ```

   If `omarchy-sweaters` is not found, `~/.local/bin` is not on your `PATH`;
   Omarchy puts it there by default, so open a new terminal.

3. Add the widget:

   ```sh
   omarchy plugin add https://github.com/ayandexyz/omarchy-sweaters-widget --enable
   ```

   A t-shirt icon appears on the right of the bar.

## Usage

- **Left click** the t-shirt: the options card.
- **Right click**: pause or resume, straight from the bar.
- The same settings from a terminal: `omarchy-sweaters width 14`,
  `omarchy-sweaters pattern` (lists them), `omarchy-sweaters pause`.

New installs knit Slack's sweater on every app at width 12; pick *By app* for
each app's own.

## Updating

`omarchy plugin update` keeps the widget current. The program is pinned, so
it changes only when you rerun step 2 with the commit this README names.
If the card still looks old after an update, `omarchy restart shell`.

## Removal

```sh
omarchy plugin remove io.github.ayandexyz.omarchy-sweaters
```

To remove the program too, from the `omarchy-sweaters` folder step 2 cloned:

```sh
cd ~/omarchy-sweaters
make uninstall          # or scripts/uninstall.sh --purge to drop your settings too
```

The folder itself can then be deleted. The packages from step 1 are shared
build tools and libraries; they stay unless you remove them yourself.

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
