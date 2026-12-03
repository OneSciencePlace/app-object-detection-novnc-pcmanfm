# Building and testing app-object-detection-novnc-pcmanfm on your own computer

How to build the image from this repository and run it the way OSP does,
without GitHub or the registry. For the design, see
[how-it-works.md](how-it-works.md); for how OSP runs it, see
[osp-portal.md](osp-portal.md).

You need Docker, and Apptainer for the second half (Linux only; on a Mac or
Windows, use a Linux VM or a cluster login).

## Build

```bash
bash -n entrypoint.sh                  # a syntax check, before anything else
docker build -t app-object-detection-novnc-pcmanfm:dev .   # add --platform linux/amd64 on Apple Silicon
```

`web/` is not in this repository: the build copies the shared session files
from the kit image named on the first `FROM` line of the `Dockerfile`
(`ghcr.io/onescienceplace/app-kit`). Read the build log: a line starting
`[build] WARNING` means a session is likely to fail, or the image will fail
OSP's checks. If the `apt-get install` step fails on the image viewer, check
its package name first: it is `ristretto` on current Ubuntu, and was
`xfce4-ristretto` before 20.04.

## Run with Docker

```bash
export OSP_APP_TOKEN=$(openssl rand -hex 32)
docker run --rm --user "$(id -u):$(id -g)" \
  -p 127.0.0.1:6080:6080 -v "$PWD:/home/ospuser" \
  -e OSP_APP_PORT=6080 -e OSP_APP_BIND=0.0.0.0 -e OSP_APP_TOKEN \
  app-object-detection-novnc-pcmanfm:dev
```

Then open `http://localhost:6080/?token=` followed by the token.

- The image's working directory is `/home/ospuser`, so that is where to mount
  your folder.
- `-e OSP_APP_TOKEN` with no `=value` copies the token from your environment,
  so it never appears on a command line, where `ps` would show it to every user
  of the machine. Leave it out and the container makes its own token and
  prints the link.
- `-e OSP_APP_BIND=0.0.0.0` because Docker's `-p` cannot reach a container's
  loopback address. `-p 127.0.0.1:…` still publishes the port on your
  computer's loopback only.
- **Use `localhost`, not your computer's IP address.** The gate's cookie is
  marked `Secure`; browsers make an exception for `http://localhost` and drop
  the cookie on any other plain-`http` address, so every page would need
  `?token=` again.

### Why `--user`

The image runs as `ospuser` (uid 1000), so a bare `docker run` does not write
files owned by root. But uid 1000 is probably not *you*: on Linux, anything
the container writes into a mounted folder still comes out owned by uid 1000,
and if the folder is yours the container may not be able to write to it at
all. `--user "$(id -u):$(id -g)"` fixes both, and matches how Apptainer runs
it: as whoever starts it.

To reclaim files a previous run left behind:

```bash
sudo chown -R "$(id -u):$(id -g)" .
```

Your uid then has no entry in the container's `/etc/passwd`, so `whoami` fails
and `ls -l` shows numbers. Nothing breaks (only code that calls `getpwuid()`
notices), and Apptainer makes the entry itself, so this never happens on OSP.
If you want a name locally:

```bash
# 1. Let the entrypoint add one. /etc/passwd is group-writable in this image,
#    so running with group 0 is enough. You become `ospuser`
#    (OSP_APP_USER changes the name).
docker run --rm --user "$(id -u):0" ...

# 2. Or show the container your own identity, keeping your own gid.
docker run --rm --user "$(id -u):$(id -g)" \
  -v /etc/passwd:/etc/passwd:ro -v /etc/group:/etc/group:ro ...
```

### A home you keep

If you mount a home folder you reuse, or reuse a Docker container, the home
keeps the desktop configuration of the image version that first set it up, so
a later fix to that configuration does not reach it. The entrypoint says so on
start-up (`N file(s) seeded, M already yours`) and prints what to remove:

```bash
rm -rf ~/.config/pcmanfm ~/.config/gtk-3.0 ~/.fluxbox/menu ~/Desktop
```

## Run with Apptainer, as OSP does

Test the `.sif`, not just the Docker image: problems with a read-only file
system never show up under `docker run`. `apptainer build` from a saved image
needs neither root nor fakeroot.

```bash
docker save app-object-detection-novnc-pcmanfm:dev -o aodnp.tar
apptainer build aodnp.sif docker-archive://aodnp.tar

export OSP_APP_TOKEN=$(openssl rand -hex 32)
export APPTAINERENV_OSP_APP_TOKEN="$OSP_APP_TOKEN"   # SingularityCE: SINGULARITYENV_OSP_APP_TOKEN
mkdir -p tmp
apptainer run \
  --contain --pid --ipc --cleanenv --no-mount bind-paths,cwd \
  --pwd "$PWD" --bind "$PWD:$PWD" \
  --env OSP_APP_PORT=6080 --env TMPDIR="$PWD/tmp" \
  aodnp.sif
```

The flags on the `apptainer run` line are OSP's interactive run profile
([osp-portal.md](osp-portal.md)). Under Apptainer the image's user and working
directory don't apply: the desktop opens on the folder you ran it from, as
you. On a cluster node, forward the port first
(`ssh -L 6080:127.0.0.1:6080 <node>`).

To try a published image instead of your own build:

```bash
apptainer pull aodnp.sif oras://ghcr.io/onescienceplace/app-object-detection-novnc-pcmanfm-sif:latest
```

## What to check

Three things only the `.sif` tests:

- **The desktop configuration was put in the home**: the Desktop icons are
  there. If they are not, the entrypoint says why on stderr.
- **Thumbnails appear in the Files window.** If they don't, the session bus
  did not start; the entrypoint says so on stderr.
- **`detect` runs with no network.**

Then the end of the session:

| How the session ended | Exit status |
|---|---|
| logged out (*Log out*, `end-session`, Ctrl+Alt+Del) | `0` |
| Xvnc, fluxbox, websockify or the gate died or was killed | `1` |
| `docker stop`, `kill`, or a canceled job (SIGTERM) | `143` |
| Ctrl+C in the terminal that started it (SIGINT) | `130` |

Each time, nothing of the session should be left running:

```bash
ps -u "$USER" -o pid,comm | grep -E 'Xvnc|websockify|nginx|fluxbox|pcmanfm|dbus-daemon|xfce4-terminal' || echo "nothing left"
```

Isolation between two sessions of the same account (the real security test)
is checked by OSP staff, per system and per image: see
[osp-portal.md](osp-staff.md#validation).
