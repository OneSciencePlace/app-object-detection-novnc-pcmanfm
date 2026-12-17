# app-object-detection-novnc-pcmanfm

A small Linux desktop in a browser tab, set up for object detection: a
terminal with one command, `detect`, that finds objects in a photograph, and a
file browser to look at the results. It runs the same program, with the same
model, and writes the same results as the batch app
[app-object-detection](https://github.com/OneSciencePlace/app-object-detection):
a setting you work out here can be handed straight to a large batch run.

This repository builds the image
`ghcr.io/onescienceplace/app-object-detection-novnc-pcmanfm` and its Apptainer
copy, `ghcr.io/onescienceplace/app-object-detection-novnc-pcmanfm-sif`. It is
built the same way as [app-novnc](https://github.com/OneSciencePlace/app-novnc),
OSP's basic desktop, and is a complete example of a desktop app.

## Try it

You need Docker. In a terminal, from a folder with a JPEG photo or two in it:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -p 127.0.0.1:6080:6080 -e OSP_APP_BIND=0.0.0.0 \
  -v "$PWD:/home/ospuser" \
  ghcr.io/onescienceplace/app-object-detection-novnc-pcmanfm:latest
```

Among the first lines it prints is one like this:

```
[session] entry path: /?token=3f9c…
```

Open `http://localhost:6080` followed by that path, for example
`http://localhost:6080/?token=3f9c…`. Use `localhost`, not your computer's
address. A desktop appears, with a Files window and a terminal open on your
folder.

The token in that link is a password for this one session. The container made
it up because you did not give it one; anyone with the link can use the
desktop, so don't share it. A line saying `whoami will fail (harmless)` is just
that; [docs/local-testing.md](docs/local-testing.md#why---user) explains it.

On a Mac with Apple Silicon, add `--platform linux/amd64`. The image is built
for Intel and AMD processors; under emulation it may fail to start.

## Using it

In the terminal:

```bash
detect photo.jpg                    # find objects in photo.jpg
detect --open photo.jpg             # ...and show the result when it is done
detect photo.jpg --conf 0.4         # keep only detections with confidence 0.4 or more
detect --help
```

Each run writes `photo_detected.jpg`, with boxes drawn on it, and
`detections.json`, the list of what was found, into the current folder. In
the Files window the photo and its annotated copy sit side by side as
thumbnails; open one and the arrow keys flip between them at the same size.

- **The same options work in the batch app.** `detect` adds only the short
  form (`detect photo.jpg`) and `--open`, and passes everything else to the
  batch app's program unchanged, so a command you worked out here runs as it
  is in a batch job.
- **Desktop icons:** *Files*, *Terminal*, *Image Viewer*, *Text Editor*,
  *Object detection* (a terminal that shows what to type), and *Log out*. A
  short guide, `README-object-detection.txt`, is in the home folder.
- **Save your work in the working folder**, where the Files window and the
  terminal open. The home folder is private to the session and starts empty
  each time.
- **Nothing is downloaded.** The model is built into the image, so `detect`
  works on machines with no internet access.

## Ending a session

**Closing the tab does not end the session.** Open the same link again and
your windows are where you left them.

To end it: **End session** in the box at the bottom right of the page (which
also shows the time left), the *Log out* icon on the desktop, `end-session` in
a terminal, or Ctrl+Alt+Del from noVNC's side menu. Under Docker the container
then stops.

## On OSP

On OSP you start the app from the portal, which runs the container on a
cluster or cloud machine and gives you a private `https://` link to the
desktop. The Files window and the terminal open on the job's folder; upload
your photos there. Everything above applies the same way.

To set the app up in a portal yourself, follow
[docs/osp-app-setup.md](docs/osp-app-setup.md). How OSP runs the image is in
[docs/osp-portal.md](docs/osp-portal.md).

## Make your own desktop app from this one

Replace the detector with your program, rewrite `detect` for it, and change
the desktop icons: [docs/build-your-own.md](docs/build-your-own.md).

## Settings

Set these with `-e NAME=value` (Docker) or `--env NAME=value` (Apptainer). On
OSP, put them in the app form's **Parameters** -> **Environment variables**
box, as `NAME=value` ([docs/osp-app-setup.md](docs/osp-app-setup.md)).

| Variable | Default | What it does |
|---|---|---|
| `VNC_GEOMETRY` | `1920x1080` | the size of the desktop, in pixels |
| `OSP_SEED_DESKTOP` | `1` | `0` adds nothing to the home folder (no icons, menu or guide) |
| `APP_MODEL` | `/app/yolo11n.pt` | the model weights; the batch app reads the same variable |

The full list is in [docs/how-it-works.md](docs/how-it-works.md#variables).

## More documentation

| Document | For |
|---|---|
| [docs/build-your-own.md](docs/build-your-own.md) | making your own app from this one: your program, your packages, the command it runs |
| [docs/local-testing.md](docs/local-testing.md) | building the image and running it on your own computer, with Docker or Apptainer |
| [docs/osp-app-setup.md](docs/osp-app-setup.md) | setting the app up in an OSP portal, step by step |
| [docs/osp-portal.md](docs/osp-portal.md) | how OSP runs the image: the run options, the token, versions |
| [docs/how-it-works.md](docs/how-it-works.md) | the design: the desktop and its configuration, `detect`, supervision, the session bus, pinned versions |
| [OVERVIEW.md](OVERVIEW.md) | the short description shown to users |
| [app-novnc](https://github.com/OneSciencePlace/app-novnc) | the basic desktop this one is built like: the gate, the sockets, the display |
| [app-kit](https://github.com/OneSciencePlace/app-kit) | the shared session files (`web/README.md`) |
| [app-template](https://github.com/OneSciencePlace/app-template) | the skeleton of a new OSP app |

## Files

| File | What it is |
|---|---|
| `Dockerfile` | the image: Ubuntu, the VNC desktop, PCManFM and friends, the detector in `/opt/venv`, the weights at `/app/yolo11n.pt`, the user `ospuser`; the shared session files from `app-kit` |
| `entrypoint.sh` | starts Xvnc, the session bus, the desktop, websockify and the gate, and watches them |
| `run.py` | the detector: byte for byte the batch app's |
| `bin/detect` | the command users type |
| `bin/detect-shell` | what the *Object detection* icon opens: a terminal that has printed the help |
| `bin/end-session` | logs out |
| `requirements.txt` | Python packages, pinned in step with the batch app |
| `desktop/` | the desktop's configuration, launchers, wallpaper and guide |
| `.github/workflows/build-and-push.yml` | builds the image and its `.sif` on every commit to `main` and every release; the same file in every `app-*` repository |
| `docs/` | the documentation above |
