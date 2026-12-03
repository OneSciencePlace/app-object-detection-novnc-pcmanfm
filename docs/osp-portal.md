# How OSP runs app-object-detection-novnc-pcmanfm

For OSP staff. The session works like app-novnc's, so its
[docs/osp-portal.md](https://github.com/OneSciencePlace/app-novnc/blob/main/docs/osp-portal.md)
applies here unchanged: the path from the portal to the desktop, the run
profile, the token, readiness, and what a session's exit status means
(`0` logged out, `1` a critical service died, `143` canceled). This page has
what differs.

## In the app definition

Nothing beyond the interactive profile. The image needs no GPU and no extra
bind: the model is built in, and the desktop opens on the job directory.
Optional settings (`VNC_GEOMETRY`, `OSP_SEED_DESKTOP`) go in the app form's **Parameters** -> **Environment variables** box, as
`NAME=value`, never as `--env` in the container launch arguments; see
the [README](../README.md#settings).

## Images and versions

| Image | What it is | Pinned by |
|---|---|---|
| `ghcr.io/onescienceplace/app-object-detection-novnc-pcmanfm` | the Docker (OCI) image | Docker app definitions |
| `ghcr.io/onescienceplace/app-object-detection-novnc-pcmanfm-sif` | the Apptainer `.sif` | Apptainer app definitions, validation records |

The two have different digests. App definitions pin `<version>@sha256:<digest>`,
never `latest`. Versions are semver from `1.0.0`; a release is a git tag
`v<version>`. The shared session files come from the kit, pinned by tag and
digest on the `Dockerfile`'s first line: a new kit reaches this image only
when that line changes and the image is rebuilt.
