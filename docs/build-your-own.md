# Making your own desktop app from app-object-detection-novnc-pcmanfm

This image is a light desktop (fluxbox and PCManFM) with one program on it,
the object detector, a command for it (`detect`), and desktop icons. Copy it to
make a desktop app around a program of your own, with a file browser, an image
viewer, a text editor and a terminal already set up. For a plain desktop with
nothing on it, start from [app-novnc](https://github.com/OneSciencePlace/app-novnc)
instead.

## 1. Copy the repository

```bash
git clone https://github.com/OneSciencePlace/app-object-detection-novnc-pcmanfm app-novnc-<software>
cd app-novnc-<software>
rm -rf .git && git init -b main
```

Name it `app-novnc-<software>`, with the program's own lowercase name (OSP's
naming conventions, in
[osp-conventions](https://github.com/OneSciencePlace/osp-conventions)).

## 2. Replace the program

The detector is three things in the `Dockerfile`, each easy to remove:

| What | Where |
|---|---|
| a Python environment, `/opt/venv`, with CPU-only torch and the packages in `requirements.txt` | the steps under "Python, for the detector" |
| the program, `run.py`, at `/app/run.py` | `COPY run.py /app/run.py` |
| the model weights, `/app/yolo11n.pt` | the download step |

Replace them with your program's installation.

- **System packages** go in the `apt-get install` line with the desktop's
  packages.
- **Python packages** go in `requirements.txt`, pinned (`name==version`), and
  are installed into `/opt/venv`, which comes first on `PATH`. Ubuntu's own
  Python is left to the desktop.
- **Install everything at build time**, data and models included, to fixed
  paths under `/app`. On a cluster the image is read-only and the machine is
  often offline.
- **Keep the setuid strip and its check after your installs.** An image with
  setuid programs fails OSP's validation.

## 3. The command users type

`bin/detect` is a small shell script around `run.py`: it accepts a bare file
name, adds `--open` (show the result in the image viewer), and passes every
other option through. Rewrite it for your program, or delete it, and do the
same for `bin/detect-shell` (the terminal the *Object detection* icon opens,
which prints the help first). The `Dockerfile` links `detect`,
`detect-shell` and `end-session` into `/usr/local/bin`, so they are on `PATH`;
link yours the same way. Programs and scripts should read and write relative to the working
directory, where the Files window and terminals open.

## 4. The desktop icons and menu

| What | File |
|---|---|
| the launchers (name, icon, command) | `desktop/applications/osp-*.desktop`, installed to `/usr/share/applications`, and the copies in `desktop/skel/Desktop/` that appear on the desktop |
| fluxbox's menu | `desktop/skel/.fluxbox/menu` |
| which program opens which file type | `desktop/mimeapps.list` |
| the guide placed in the home folder | `desktop/skel/README-object-detection.txt` |
| the wallpaper | `desktop/make-wallpaper.py`, run at build |

Rename `osp-detect.desktop` to your program, and point its `Exec=` line at it.
Keep *Log out* (`end-session`). Files in `desktop/skel/` are copied into the
session's home at every start and never overwrite a user's own; system-wide
defaults (`mimeapps.list`, `libfm.conf`) are built into the image instead.
Why the configuration is split this way: [how-it-works.md](how-it-works.md#where-the-desktop-configuration-lives-and-why-it-is-split).

## 5. A program that runs on the desktop by itself

To start a program when the session starts (a viewer that opens on the
working directory, say), add it to `entrypoint.sh` next to the Files window
and the terminal, through the supervisor:

```bash
osp_spawn helper myviewer myviewer -- env -u OSP_APP_TOKEN myviewer "$OSP_WORK_DIR"
```

The rules (roles, the foreground, the name in the third argument, no second
network port) are the same as in app-novnc's
[docs/build-your-own.md](https://github.com/OneSciencePlace/app-novnc/blob/main/docs/build-your-own.md#3-start-it-on-the-desktop).

## 6. Test it, publish it

1. Build and run it on your own computer: [local-testing.md](local-testing.md),
   with your image's name. Check that the icons appear, thumbnails show, and
   your program runs with no network.
2. Put it on GitHub under `OneSciencePlace`: every push to `main` builds and
   publishes `ghcr.io/onescienceplace/<repository>` and its `.sif`.
3. Release it with a git tag, `v1.0.0` for the first.
4. Rewrite `README.md` and `OVERVIEW.md` for your app.
5. Ask OSP staff to validate it before it is offered to other users
   ([osp-staff.md](osp-staff.md)).
