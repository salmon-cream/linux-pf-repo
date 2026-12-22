# linux-pf-repo

Custom Arch Linux pacman repository for `linux-pf` + `linux-pf-headers`, automatically built via GitHub Actions.

- **CPU optimization**: `KBUILD_X86_64_ISA_LEVEL=4` (x86-64-v4 / Zen 4)
- **Module trimming**: `localmodconfig` with `modprobed.db`
- **Schedule**: Checks AUR every 6 hours and rebuilds automatically on update

## `/etc/pacman.conf`

```ini
[linux-pf-custom]
SigLevel = Optional TrustAll
Server = https://github.com/salmon-cream/linux-pf-repo/releases/download/repo
```

## Updating `modprobed.db`

After plugging in new hardware or loading new kernel modules, run:

```bash
./sync-modprobed.sh
```

## Automation

`repo.yml` checks the AUR every 6 hours. When a new `linux-pf` version appears, it builds the customized kernel inside `archlinux:base-devel`, generates the `linux-pf-custom` pacman repository database, and uploads the latest package and DB files to the rolling `repo` GitHub Release.

The same workflow also uploads the package artifacts to an idempotent versioned GitHub Release with tags such as `linux-pf-v6.18.1-1.9`, so older builds remain available after the rolling repository moves forward. The local `pkgrel` suffix is the number of commits that changed the build or publishing inputs (`build.sh`, `modprobed.db`, `scripts/`, or `.github/workflows/`). A commit that changes those inputs and triggers a build therefore produces a new package version and versioned release, while retrying the same commit reuses the same version. Local builds require the full git history; a shallow clone fails fast instead of guessing the suffix.
