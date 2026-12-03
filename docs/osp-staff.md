# app-object-detection-novnc-pcmanfm: for OSP staff

What OSP staff test and validate before OSP offers this image, and when. The
procedures are in OSP's internal `osp-ops` repository
(`runbooks/validate-system.md`, with the scripts in `tools/`); this page has
what is particular to this image. How OSP runs the image is in
[osp-portal.md](osp-portal.md); how to set it up in the portal, in
[osp-app-setup.md](osp-app-setup.md).

## Validation

Before the portal offers an interactive image on a system, three validations
must pass: the system, the image (by digest) and the two together, through the
Satellite proxy. They are recorded in OSP's internal `osp-ops` repository
(`inventory/validations.yml`). Every rebuild, a release included, is a new
digest and is validated again.

## Testing before a release

No tests of its own beyond running it ([local-testing.md](local-testing.md)).
Part B runs from an `osp-ops` checkout, on the branch image (`sha-<short>`)
and again on the release:

```bash
bash tools/validate.sh app --kind desktop \
  --image ghcr.io/onescienceplace/app-object-detection-novnc-pcmanfm-sif:<tag> \
  --by "<your name>"
```

The order of a release, and what every repository runs: `osp-ops`,
`runbooks/validate-system.md`, "What to run, per repository".
