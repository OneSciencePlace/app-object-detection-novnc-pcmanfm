# How app-object-detection-novnc-pcmanfm works

The design of the image, for people changing it or building a desktop app like
it. The VNC part (the gate, the sockets, the display) is app-novnc's, described
in its [docs/how-it-works.md](https://github.com/OneSciencePlace/app-novnc/blob/main/docs/how-it-works.md);
the shared session files are in
[app-template's `web/README.md`](https://github.com/OneSciencePlace/app-template/blob/main/web/README.md).

## Three apps, one pipeline

```
app-object-detection          app-object-detection-jupyter      this repository
run.py --image photo.jpg  ──▶  a notebook, cell by cell    ──▶  a desktop:
     one shot, batch                with a slider               detect + Files
              │                            │                          │
              └──── yolo11n.pt, <stem>_detected.jpg, detections.json ──┘
```

`run.py` is byte for byte the batch app's, with the same weights and pinned
packages, so the results are the same.

## The shape

```
browser ──▶ $OSP_APP_BIND:$OSP_APP_PORT     nginx gate: token → cookie, or 403
                       │
                       ▼
            $OSP_APP_SOCK_DIR/app.sock      websockify, and noVNC's web pages
                       │
                       ▼
            $OSP_APP_SOCK_DIR/vnc.sock      Xvnc, with fluxbox, PCManFM, ristretto…
```

The desktop is fluxbox plus PCManFM: one package for the background, the icons
and the file windows, and five ini files of configuration. An XFCE version,
`app-object-detection-novnc-xfce`, was dropped in November 2026: a full session
manager was more to configure and secure than it was worth (its session
manager listens on an abstract socket that cannot be turned off).

## `detect`

`bin/detect` adds exactly two things to `run.py`, the bare-filename form
(`detect photo.jpg` for `--image photo.jpg`) and `--open`, and passes
everything else to `run.py` untouched. So a command worked out here runs as it
is against the batch container:

```bash
apptainer run app-object-detection-sif.sif --image photo.jpg --conf 0.4
```

It names `/opt/venv/bin/python3` explicitly rather than trusting whatever
`PATH` a user's shell ends up with.

`--open` starts ristretto on the annotated image. Ristretto loads the whole
folder into its thumbnail strip, so the original is one arrow key away at the
same zoom: the comparison worth making, and the reason the viewer is ristretto
rather than the `feh` already in the image.

`bin/detect-shell` is what the *Object detection* icon opens: a terminal that
prints the help and lists the images in the folder before giving a prompt.

## The desktop

fluxbox is the window manager, as in app-novnc. On top of it:

- **PCManFM** does two jobs: `pcmanfm --desktop` draws the wallpaper, the
  Desktop icons and the right-click menu; a second one provides the file
  windows. The icon view has thumbnails on, so `photo.jpg` and
  `photo_detected.jpg` sit next to each other and the difference is visible
  before either is opened.
- **tumbler** makes those thumbnails. It is started through D-Bus, which is
  why `entrypoint.sh` starts a session bus ([below](#the-session-bus)).
  Without one you get generic file icons and no explanation.
- **ristretto** is the image viewer and **mousepad** the text editor, set for
  every image and text type in `/usr/share/applications/mimeapps.list`. An
  editor is not a luxury: with nothing claiming `text/plain`, double-clicking
  a `.txt`, or the `detections.json` the app just wrote, opens a "choose an
  application" dialog with nothing useful in it.
- **`quick_exec=1`** in `/etc/xdg/libfm/libfm.conf`. Without it,
  double-clicking a launcher on the desktop asks *This file is an
  executable… Open / Execute / Cancel* instead of starting the program. It is
  the only switch for this, so an executable script double-clicked in a file
  window also runs rather than asking, as on every other desktop. Making the
  launcher executable (the entrypoint does) is needed too.
- **xfce4-terminal**, started `--disable-server` so it does not depend on the
  session bus. `xterm` is installed as a fallback.
- **Papirus-Dark** icons and Adwaita GTK, with animations off: every frame of a
  fade is a full screen update sent down the websocket.

Six launchers are in `/usr/share/applications` and are copied onto the
Desktop: *Files*, *Terminal*, *Image Viewer*, *Text Editor*, *Object
detection* and *Log out*. fluxbox's own menu (a right-click on a title bar)
has the same entries, as a fallback if PCManFM's desktop fails to start.

## The session's processes

The session is several processes, so the entrypoint does not `exec` any of
them; it stays and watches them through the kit's `web/supervise.sh`, as
app-novnc does. Each runs in its own process group, so stopping it stops what
it started too.

| Process | Role | If it exits |
|---|---|---|
| Xvnc | critical | the session ends (`1`) |
| fluxbox | leader | a normal exit is a log-out (`0`); anything else `1` |
| websockify | critical | the session ends (`1`): without it the gate would answer 502 |
| the gate (nginx) | critical | the session ends (`1`) |
| the session bus, PCManFM's desktop, the terminal | helper | nothing; the desktop carries on without it |

SIGTERM (a canceled job, `docker stop`) ends it with `143`. Cleanup stops
everything in reverse order: the gate and websockify first, so nothing new
reaches a desktop that is going away; then the applications; the X server
last, because killing X first turns every application into a crash. Then it
removes the session directory.

Every process except the gate starts without `OSP_APP_TOKEN` in its
environment, so the desktop, its terminals, the session bus and whatever the
user runs never hold the token. Output reaches the job's stderr with a
`[name] ` prefix; fluxbox's own messages go to `fluxbox.log` in the session
directory.

**Logging out.** *Log out*, `end-session` and Ctrl+Alt+Del all make fluxbox,
the leader, quit. `end-session` reads the leader's pid from
`$OSP_APP_SOCK_DIR/leader.pid`. It asks for confirmation through zenity when
there is a display and takes `--force` when there is not; from a headless
`docker exec` it does not ask. Closing the browser tab only detaches: Xvnc
runs `-AlwaysShared`, so reopening the link returns to the same desktop.

## Where the desktop configuration lives, and why it is split

Two files are **system defaults built into the image**, not copied into the
home:

| File | Installed to | Holds |
|---|---|---|
| `desktop/mimeapps.list` | `/usr/share/applications/mimeapps.list` | which program opens which file type |
| `desktop/libfm.conf` | `/etc/xdg/libfm/libfm.conf` | `quick_exec`, thumbnails, `terminal=` |

Both are the standard (XDG) places for a system's defaults, so they apply with
`OSP_SEED_DESKTOP=0`, under any `$HOME`, and in a home carried over from an
older image. A user who changes either in the GUI gets their own copy under
`~/.config`, which is read afterwards and wins. Copying them into the home
instead would make the image's defaults a user's own settings, which would
then survive every later image update.

**`/etc/xdg/libfm/libfm.conf` is not a matter of style.** libfm loads its
configuration with `fm_config_load_from_file(cfg, NULL)`, which looks only for
`libfm/libfm.conf` in `XDG_CONFIG_DIRS` and then `XDG_CONFIG_HOME`. It never
reads `~/.config/pcmanfm/<profile>/libfm.conf`: that folder is for pcmanfm's
own `pcmanfm.conf`, and a `libfm.conf` beside it is silently ignored. This
image shipped one there at first, which is why `quick_exec`, the thumbnail
settings and `terminal=` all looked set and none took effect. The tell: the
desktop icons were right (that is `pcmanfm.conf`), while nothing libfm owned
worked.

Every `mimeapps.list` entry names this image's own launchers
(`osp-image-viewer.desktop`, not `org.xfce.ristretto.desktop`): XFCE renamed
ristretto's desktop file once already, and ours will not be renamed
underneath us.

## Why the rest of the configuration is copied in at start

There is no settings daemon in this image, so GTK, PCManFM and fluxbox each
read their configuration from `$HOME`. `/app` is inside the `.sif` and
read-only, and under Apptainer `$HOME` is not the image's, so the only moment
the configuration can be put in place is when the session starts.

`entrypoint.sh` copies `desktop/skel/` into the session home and **never
overwrites an existing file**: `~/.config/gtk-3.0/settings.ini`,
`~/.config/pcmanfm/default/pcmanfm.conf`, `~/.fluxbox/menu`,
`~/Desktop/osp-*.desktop` and `~/README-object-detection.txt`.
`OSP_SEED_DESKTOP=0` copies nothing. The two system defaults above are
deliberately not in that list, so that a fix to one reaches an existing home.

Under the run profile the home is private to the session, small (about 64 MB)
and empty at every start, so the copying runs every session and nothing saved
in `~` outlasts it. Where a home does last, it keeps the configuration of the
image version that first set it up ([local-testing.md](local-testing.md#a-home-you-keep)).

## Home and working directory

Under Docker they are the same: `USER ospuser`, `WORKDIR /home/ospuser`, and
that home is mode `1777` so whatever uid `--user` gives can write to it.

Under Apptainer they differ, on purpose. `$HOME` holds the desktop
configuration and, under the run profile, belongs to the session and is gone
at the end. The working directory (the job directory, or wherever
`apptainer run` was started) is where the images are and where results
belong. The entrypoint records it as `OSP_WORK_DIR`; the Files window, the
terminals and the Desktop launchers all open on it, and `run.py` reads and
writes relative paths.

## The session bus

`dbus-launch`'s default address, `unix:tmpdir=/tmp`, can give an *abstract*
socket, and D-Bus lets in any process of the same uid: on a shared account,
any other session on the node. The entrypoint runs `dbus-daemon --session` on
`$OSP_APP_SOCK_DIR/dbus.sock` instead, and exports that address even if the
bus fails to start, so nothing starts a bus of its own. GTK's accessibility
bridge, which would start a second bus, is off (`NO_AT_BRIDGE=1`).

## Also as in app-novnc

One TCP listener (the gate's), on loopback; Xvnc and websockify on Unix
sockets in the session directory, with no abstract X socket; no VNC password;
the session directory under the private `/tmp`, holding the gate's rendered
configuration, the X cookie, the sockets, `XDG_RUNTIME_DIR`, `leader.pid` and
the copying list; websockify's temporary files there too; display numbers
tried in turn when `/tmp` is shared; `/tmp/.X11-unix` made mode `1777`; the
page that connects by itself; `/healthz`; and a scratch directory that is
checked rather than trusted. Each is explained in app-novnc's
[docs/how-it-works.md](https://github.com/OneSciencePlace/app-novnc/blob/main/docs/how-it-works.md#design-notes).

Specific to this image:

- **Caches per session, under `$TMPDIR`.** `XDG_CACHE_HOME` (thumbnails),
  `MPLCONFIGDIR` and `YOLO_CONFIG_DIR` hold nothing secret and can grow, so
  they go under `$TMPDIR/<session directory name>/`, not the small private
  `/tmp`. The image's `/tmp/...` values are fallbacks, replaced at start while
  still in effect; a value the job sets is kept.
- **No setuid or setgid files.** The build strips them and warns if any
  remain: `/etc/passwd` is group-writable (for `--user "$(id -u):0"`), and
  under Docker without `no-new-privileges` that plus a setuid `su` is a way to
  root. An image with setuid files fails its validation, so it is not offered
  on shared-account systems.
- **A virtual environment rather than `--break-system-packages`.** Ubuntu
  marks its system Python as externally managed (PEP 668). `/opt/venv` keeps
  the detector's pinned packages apart from the desktop's Python bindings
  installed with apt, and comes first on `PATH`.

## Pinned versions

| What | Version | Where |
|---|---|---|
| Base image | `ubuntu:26.04` | `Dockerfile` |
| Ultralytics | `8.4.131` | `requirements.txt` |
| torch / torchvision | `2.13.0` / `0.28.0`, CPU-only | `Dockerfile` |
| Model weights | `yolo11n.pt` | built in |
| Apptainer | `1.5.2` | `APPTAINER_VERSION` in the workflow |
| Actions | checkout v6, buildx v4, login v4, metadata v6, build-push v7 | the workflow |

The base is `ubuntu:26.04`, as in app-novnc, because the VNC and desktop half
is the finicky half and is worth keeping identical to the app known to work.
So Python comes from Ubuntu rather than `python:3.14-slim`, and its minor
version may differ from the batch app's. The packages are pinned identically,
which is what decides the results.

The image is CPU-only: PyPI's default torch wheel is the CUDA build, which adds
roughly 2 GB that the `.sif` then carries to every compute node.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `OSP_APP_PORT` | `6080` | the one TCP port, the gate's |
| `OSP_APP_BIND` | `127.0.0.1` | the address the gate listens on; `0.0.0.0` only for a local `docker run -p`, or inside a Docker job's own network |
| `OSP_APP_TOKEN` | made up, and printed | the session's secret; from the environment only, never a command-line argument |
| `OSP_APP_TOKEN_NAME` | `token` | the URL parameter the token arrives in (`A-Z a-z 0-9 _`) |
| `OSP_APP_HEALTH_PATH` | `vnc.html` | what the gate's `/healthz` asks websockify for |
| `VNC_GEOMETRY` | `1920x1080` | the desktop's size |
| `VNC_DISPLAY` | not set | the X display number; not set, the entrypoint finds a free one |
| `APP_MODEL` | `/app/yolo11n.pt` | the built-in weights; `run.py` reads the same variable |
| `OSP_HOME` | `$HOME` | where the desktop configuration is copied |
| `OSP_SEED_DESKTOP` | `1` | `0` copies nothing into the home |
| `OSP_APP_USER` | `ospuser` | the user name added under `docker run --user <uid>:0` |

`OSP_APP_SOCK_DIR` is set by the kit's `session-env.sh`, and `OSP_WORK_DIR` by
the entrypoint; never by whoever starts the container.
