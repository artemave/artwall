# artwall

Rotate your [Sway](https://swaywm.org/) or [KDE Plasma](https://kde.org/plasma-desktop/)
wallpaper through random paintings from [Wikidata](https://www.wikidata.org/),
with a clickable caption and a gallery of the ones you star.



https://github.com/user-attachments/assets/f8058dfa-128b-43ee-8eeb-87317b60a216


## Install

Needs Python 3.11+, Sway or KDE Plasma 6 (Wayland), ImageMagick, PyGObject and
gtk-layer-shell:

```bash
sudo dnf install ImageMagick gtk-layer-shell python3-gobject       # Fedora
sudo apt install imagemagick gir1.2-gtklayershell-0.1 python3-gi   # Debian/Ubuntu
sudo pacman -S imagemagick gtk-layer-shell python-gobject          # Arch
```

Clone the repo and start `bin/artwall` with your session. Nothing to install.

**Sway** — in `~/.config/sway/config`:

```
exec_always /path/to/artwall/bin/artwall
```

then `swaymsg reload`.

**KDE Plasma** — `~/.config/autostart/artwall.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=artwall
Exec=/path/to/artwall/bin/artwall
```

To start it now (or reload later), open KRunner (Alt+Space) and run `/path/to/artwall/bin/artwall`.

## Features

- **Rotation** — a new painting at login, every 30 minutes (`min_interval`), and
  when a monitor is plugged in. Each display gets its own, shown whole on a
  background blended from its colours.
- **Caption** — artist, title and date in a corner of each display. Click it for
  the Wikipedia article; **↻** re-rolls that display; **★** stars the painting;
  the grid button opens the gallery.
- **Gallery** — every starred painting, archived locally in
  `~/.local/share/artwall/`. Unstarring moves a painting to the trash, where you
  can restore it or delete it for good.
- **Add your own** — paste a Wikipedia or Commons image link into the gallery to
  add any painting you come across.
- **Share** — every tile's 🔗 opens its Commons file page; copy that link into
  someone else's gallery to add the same painting.
- **Publishing** — `~/.local/share/artwall/public/` is a static copy of the
  gallery, ready to upload anywhere. If `~/.local/share/artwall` is a git repo, a
  **⇪ Sync** button commits and pushes it;
  [artwall-gallery-template](https://github.com/artemave/artwall-gallery-template)
  sets that up to deploy to GitHub Pages. **⇪ Sync** needs `git config --global
  user.email`/`user.name` set — without them the commit, and so the push, fails.
- **Photo frame** — the published copy includes `frame.html`, a full-screen
  slideshow: one painting at a time, whole, on black, changing every 5 minutes
  and picking up new stars as you sync them. Open it in the browser of an old
  tablet or phone on a stand (or a Raspberry Pi, or a smart TV) and tap the
  screen to go full screen and keep it awake. On an iPad, *Add to Home Screen*
  first so it opens without Safari's toolbars. Add `?minutes=10` to the address
  to change the pace, `?caption=off` to hide the caption.

Opt out of the gallery server or the published copy with `--no-serve-stars` /
`--no-publish-stars`.

## Commands

```bash
bin/artwall                 # run for the session (see Install)
bin/artwall --once          # set a new wallpaper and exit
bin/artwall --preview       # open a random painting without changing the wallpaper
bin/artwall --find monet    # look up Wikidata QIDs for the config
```

## Configuration

Every key in `~/.config/artwall/config.toml` is optional
(see [`config.example.toml`](config.example.toml)):

```toml
date_begin = 1850          # inception-year window (negative = BC)
date_end = 1900
movements = ["Q40415"]     # Impressionism
genres = ["Q191163"]       # landscape art
artists = ["Q296"]         # Claude Monet
collections = ["Q190804"]  # museums; [] for all ~400k paintings
language = "en"            # caption language
font_size = 11             # caption size; default is the desktop's UI font size
caption_corner = "bottom-right"
caption_pad_x = 24         # caption inset, in pixels
caption_pad_y = 64
min_interval = 1800        # seconds between paintings
owner = "Alex"             # gallery heading: "★ Alex starred 12 paintings"
public_url = "https://…"   # link to your published gallery
```

Values within a filter are OR'd, filters are AND'd. The default `collections` is
a set of museums with clean, frameless scans. Find QIDs with `--find`:

```console
$ bin/artwall --find impressionism
Q40415   Impressionism - 19th-century art movement
```

The first run after changing a filter queries the Wikidata Query Service, which
is often rate-limited — if it fails, try again in a minute.

## Development

```bash
make install-dev   # ruff, mypy, coverage, GTK stubs
make check         # lint + typecheck + tests (100% coverage gate)
```
